# netns.sh peer-removal loop: test report

Date: 2026-11-10. Host: linux-dev (Ryzen 5 3600, 12 threads, KVM), reached at 192.168.50.140.

Tree: `~/src/net-next` on linux-dev, shallow clone of
`https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git`,
HEAD `66974df65a0b792c47da07f7ec73bf12ddd6dde0`
("net: wwan: iosm: drop redundant skb->data check in MUX DL decode", 2026-11-10).

Inputs copied from the Mac to `/tmp` on linux-dev:

- `netns-peer-remove.diff` (the proposed selftest loop)
- `sent/2026-10-03-PATCH-net-wireguard-peer-free-packets.patch` (the fix)

Both pass `git apply --check` on that HEAD.

Runner: `~/src/run-wg.sh NAME [make args]` = `make -C tools/testing/selftests/wireguard/qemu -j12 <args>`
with every output line prefixed by host wall-clock time; logs in `~/src/wg-logs/NAME.log`.

Note: at the start of the work linux-dev had an uptime of 1 minute and no tmux server
(`tmux ls`: "no server running"), so the `btc` miner session was not running. Nothing was started or touched.

## Verdict

The diff as proposed (v1) applies and the whole suite still passes, but it does not test what it says:
only the **first** of its 20 iterations removes the peer under load. A corrected diff (v3) is in
`netns-peer-remove.diff`; with it the unpatched kernel fails on 1 vCPU in every run made here
and the patched kernel passes.

## Review of the proposed diff (v1)

State at the insertion point (before "# Test using IPv4 that roaming works"): MTU back to `$orig_mtu`,
iptables flushed, the two /32 routes deleted, endpoints 127.0.0.1:2 / 127.0.0.1:1, peer `$pub2` on ns1 has
psk + `192.168.241.2/32,fd00::2/128`, no keepalive. The re-add line restores exactly that. Fine.

- `set -e`: nothing in the loop can abort the script by accident; `kill ... || true; wait ... || true` is right.
- pids: `n1 ... &` goes through `maybe_exec` -> `exec`, so `$!` is the iperf3 pid and `waitiperf` matches it.
  `pids` is `local` inside `tests()`, so the global `pids`/`i` used here clash with nothing.
- No "Terminated" job noise from bash; only `iperf3: interrupt - the server has terminated` from the killed server.
- Later tests: the roaming test sets the endpoint again and pings from ns1, which starts a fresh handshake;
  everything after the loop passed in every run.

**Bug: iterations 2..20 carry no traffic.** After `remove` + re-add, ns1 has a new peer without a session,
while ns2 still holds the old keypair and keeps using it. ns2's iperf3 control SYN is encrypted with the
stale key and dropped by ns1; the SYN retransmit comes 1 s later, by which time the loop has already removed
the peer again. ns2 only starts a new handshake after 15 s without a reply (KEEPALIVE_TIMEOUT + REKEY_TIMEOUT).
Run `a` log: `Accepted connection` appears once in the loop, most loop peers are created and destroyed
without ever getting a keypair.

`repro-peer-leak.sh` has the same structure, so the earlier figure "about once per 430 removals" counts
mostly idle removals (roughly one in ~15 iterations had a flood). The real rate per removal under load is far higher (below).

**Fix:** one line after the re-add, `n1 ping -c 1 -W 1 192.168.241.2`, so ns1 initiates a handshake and both
sides have a session before the next flood starts. With it every iteration shows `Accepted connection`.

**Consequence of the fix: the kernel log overflows.** netns.sh sets `message_cost` to 0, and every packet
that is still queued when the peer's allowed IPs go away logs
`wg0: Packet has unallowed src IP (192.168.241.2) from peer N`: 0..960 lines per removal, mean ~217
(200-iteration run). The selftest kernel has `CONFIG_LOG_BUF_SHIFT=18` (256 KB, roughly 2000-2900 such lines),
and the check at the end of netns.sh reads `/dev/kmsg`. With 20 loaded iterations the oldest lines are gone and
the check reports false `merely destroyed` errors and misses real leaks (run `a2`: 5 peers leaked per the
console log, the check saw 1 and printed 5 bogus `merely destroyed`).
Rate limiting cannot be switched back on for the loop, because "Keypair N created/destroyed" are
`net_dbg_ratelimited` too and would be dropped.

So the corrected diff also raises `CONFIG_LOG_BUF_SHIFT` to 20 (1 MB) in `qemu/kernel.config` and
uses 10 iterations (10 x 1024 lines worst case still fits; largest 10-iteration window seen: ~3800 lines, ~340-400 KB).

## Corrected diff (v3), `netns-peer-remove.diff`

Changes against the proposed one:

1. `+ n1 ping -c 1 -W 1 192.168.241.2` after the re-add (re-establish the session; without it only iteration 1 is loaded).
2. Loop count 20 -> 10 (per-iteration hit rate is high enough, and it keeps the log bounded).
3. New hunk: `tools/testing/selftests/wireguard/qemu/kernel.config`, `CONFIG_LOG_BUF_SHIFT=18` -> `20`.

Generated with `git diff`, checked with `git apply --check --cached` against HEAD 66974df65a0b and `bash -O extglob -n`.

Alternative without touching kernel.config: same loop with `i < 2`. Run `b4` (patched, 1 vCPU, stock 256 KB buffer)
passed with no false errors. Worst case 2 x ~1024 lines is close to the buffer limit, and the chance of
catching the bug drops to roughly 45-65 % per run. Not tested on the unpatched kernel.

## Runs

All x86_64 KVM, `make -C tools/testing/selftests/wireguard/qemu -j12 [NR_CPUS=1]`. "Loaded" = iterations with
`Accepted connection` in the loop. Leaks are taken from the console log (objects with "created" and no "destroyed",
`~/src/leaks.sh LOG`), and compared with what netns.sh itself printed.

| Run (log name) | Kernel | vCPUs | Loop | LOG_BUF | Result | Loaded | Leaks |
|---|---|---|---|---|---|---|---|
| a-unpatched-cpu1 | net-next | 1 | v1 x20 | 18 | PASS | 1/20 | 0 |
| a2-unpatched-cpu1-v2 | net-next | 1 | v1+ping x20 | 18 | FAIL | 20/20 | 5 peers (4,10,12,13,19); check saw only Peer 19 + 5 false `merely destroyed` (log overflow) |
| a3-unpatched-cpu1-v2-200-logbuf22 | net-next | 1 | v1+ping x200 | 22 | FAIL | 200/200 | 79 peers + 79 keypairs (still overflowed 4 MB: 3 false `merely destroyed`) |
| a4-unpatched-cpu1-v3 | net-next | 1 | v3 (x10) | 20 | FAIL | 10/10 | 3 peers (7,8,11) + 3 keypairs, all reported by the check, no false errors |
| a5-unpatched-cpu4-v3 | net-next | 2 (see note) | v3 | 20 | FAIL | 10/10 | Peer 6 + Keypair 10 |
| a6-unpatched-cpu4real-v3 | net-next | 4 | v3 | 20 | PASS | 10/10 | 0 |
| b1-patched-cpu4-v3 | net-next + fix | 4 | v3 | 20 | PASS | 10/10 | 0 |
| b2-patched-cpu1-v3 | net-next + fix | 1 | v3 | 20 | PASS | 10/10 | 0 |
| b3-patched-cpu1-v3-200-logbuf23 | net-next + fix | 1 | v3 x200 | 23 | PASS | 200/200 | 0 (no WARN/BUG/Call Trace) |
| b4-patched-cpu1-2iter-stocklogbuf | net-next + fix | 1 | v3 x2 | 18 | PASS | 2/2 | 0 |

Leak messages as printed by netns.sh (run a4):

```
Error: wg0: Peer 11: merely created
Error: wg0: Keypair 12: merely created
Error: wg0: Peer 8: merely created
Error: wg0: Keypair 14: merely created
Error: wg0: Peer 7: merely created
Error: wg0: Keypair 20: merely created
```

Note on a5: the qemu Makefile does not regenerate the kernel `.config` when `NR_CPUS` changes, so after the
`NR_CPUS=1` builds (x86 clamps CONFIG_NR_CPUS to 2) the default run booted `-smp 4` with a 2-CPU kernel
("Brought up 1 node, 2 CPUs"). For a6/b1 the `.config` in `qemu/build/x86_64/kernel/` was deleted first, giving real 4 CPUs.
So the leak also shows with 2 CPUs; one 10-iteration run with 4 CPUs did not hit it (single sample).

Leak rate per loaded removal, unpatched, 1 vCPU: 5/20, 79/200, 3/10 -> about 25-40 %. Patched: 0/212.

## Timing

Host timestamps on the console lines around the loop:

- v1, 20 iterations: 18:54:00 -> 18:54:21, **21 s** (~1.05 s/iteration; essentially the `sleep 1`).
- v1+ping, 20 loaded iterations: 26 s (~1.3 s/iteration; includes console output of the "unallowed src IP" lines).
- v3, 10 iterations: 13 s (a4), 12 s (b2).
- 200 loaded iterations: ~250 s.

Whole `make` with a warm build: ~110-130 s at 1 vCPU with the v3 loop.

## Draft reply claims

| Claim | Measured |
|---|---|
| "drops into netns.sh as is" | Applies and the suite passes, but as written only 1 of 20 iterations is under load. Needs the ping line; with the ping it needs the bigger log buffer (or 2 iterations). |
| "run with NR_CPUS=1" | Right: 1 vCPU is where it reproduces reliably. Also seen once with 2 CPUs; not seen in one 4-CPU run. Mind the stale `.config` when switching NR_CPUS in an existing build dir. |
| leak shows as "Error: wg0: Peer N: merely created" | Yes, together with a "Keypair M: merely created" line for the same peer (earlier CSV also has runs with only a Keypair line). |
| "20 iterations ≈ half a minute" | 21 s for the original loop; v3 (10 iterations) adds 12-13 s. |
| "catches the bug only a few percent of runs (1-(1-1/430)^20)"; "reliable needs hundreds" | True only for the unfixed loop, because 19 of 20 removals were idle. With the ping, 25-40 % of removals leak on 1 vCPU: 10 iterations catch it in ~94-99 % of runs (3 of 3 unpatched 1-vCPU runs here failed), hundreds are not needed. The 1/430 figure itself is an artifact of the old reproducer. |

Related: the sent patch's commit message says "Over 2140 removals the unpatched kernel leaked ... 5 times". The counts are
what was measured, but most of those removals were not under load, so the bug is much easier to hit than that sentence suggests.

## State left on linux-dev

- `~/src/net-next`: uncommitted working tree = HEAD + fix patch (`drivers/net/wireguard/peer.c`) + v3 diff
  (netns.sh, qemu/kernel.config). The build dir was last built for run b4 (2 iterations, LOG_BUF 18).
- `~/src/run-wg.sh`, `~/src/leaks.sh`, logs in `~/src/wg-logs/`, inputs and intermediate diffs in `/tmp/netns-peer-remove*.diff`.
- No commits, no mail, tmux untouched (no tmux server was running at any point).

## 2 iterations, stock log buffer (no kernel.config change)

Unpatched net-next 66974df65a0b, NR_CPUS=1 (`-smp 1`), loop `i < 2` with the ping,
`CONFIG_LOG_BUF_SHIFT=18` (kernel .config regenerated). Six runs, ~100 s each:

| Run | Result | Leaked |
|---|---|---|
| c1 | PASS | — |
| c2 | PASS | — |
| c3 | PASS | — |
| c4 | FAIL | Peer 3, Keypair 6 |
| c5 | FAIL | Peer 1, Keypair 3 |
| c6 | PASS | — |

2/6 caught, no false "merely destroyed". Tree on linux-dev restored afterwards to
HEAD + fix + final 10-iteration diff (LOG_BUF_SHIFT=20).
