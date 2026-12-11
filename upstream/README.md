# Sending the WireGuard change upstream

> **Patch 1/2 sent** on 2026-10-03 on its own, as
> [`[PATCH net] wireguard: peer: free packets left on the per-peer queues on removal`](https://lore.kernel.org/netdev/20261003201625.4572-1-apasichnik9@gmail.com/)
> ([patchwork](https://patchwork.kernel.org/project/netdevbpf/patch/20261003201625.4572-1-apasichnik9@gmail.com/)), against `net` (`6dc989ea4`): selftests passed there with
> 1 and 4 vCPUs, and `W=1` and sparse report nothing new. Wait for review;
> any v2 goes out no sooner than 24 hours later, as a new thread linking to
> the first.
>
> The exact patch as mailed is in [`sent/`](sent/).
>
> **Patch 2/2 sent** on 2026-10-24 as
> [`[RFC PATCH net-next] wireguard: run crypto in the peers' NAPI polls on single-CPU systems`](https://lore.kernel.org/netdev/20261023212117.3135-1-apasichnik9@gmail.com/),
> on its own, based on patch 1. Tested on `net-next` `d8674294a`; still applies
> to `734bef548` (2026-10-22). A ping for patch 1 went to its thread the same day.
>
> **Reply with a netns.sh test** sent on 2026-11-10 to Jason's question in the
> patch 1 thread (Message-ID `20261110180034.76136-1-apasichnik9@gmail.com`):
> [`sent/2026-11-10-reply-netns-test.eml`](sent/2026-11-10-reply-netns-test.eml),
> diff [`netns-peer-remove.diff`](netns-peer-remove.diff), runs in
> [`netns-test-report.md`](netns-test-report.md). It corrects the commit
> message numbers: the old reproducer only loaded the first removal.
>
> **v2 sent** on 2026-11-26 as a new thread,
> `[PATCH net v2 0/2] wireguard: free queued packets on peer removal, and test it`
> (Message-ID `20261126094722.73025-1-apasichnik9@gmail.com`), on `net`
> `e50972666`: patch 1 is the same fix with the corrected commit message,
> patch 2 adds the removal loop to `netns.sh`. The series as mailed is in
> [`v2/`](v2/). Selftests there: both patches pass with 4 and 1 vCPUs; with
> patch 2 alone, 1 vCPU fails with 4 leaked peers in 10 removals.
>
> **v3 sent** on 2026-11-27 as a new thread,
> `[PATCH net v3 0/2] wireguard: free receive queue packets on peer removal, and test it`
> (Message-ID `20261127102243.49405-1-apasichnik9@gmail.com`), on `net`
> `e9e45fcb6`. The Sashiko review bot found that the `tx_queue` purge of v2
> could race with a `transmit_packet_work` queued during the second flush, so
> patch 1 now purges `rx_queue` only; patch 2 uses `CONFIG_LOG_BUF_SHIFT=21`.
> The series and the three replies sent to the v2 thread are in [`v3/`](v3/).
> Selftests there: both patches pass with 4 and 1 vCPUs and in a 200-removal
> run with 1 vCPU; with patch 2 alone, 1 vCPU fails with a leaked peer.
>
> **v4 sent** on 2026-12-11 as a new thread,
> `[PATCH net v4 0/3] wireguard: two fixes for peer removal, and a selftest`
> (Message-ID `20261211091914.20358-1-apasichnik9@gmail.com`), on mainline
> `b3b75d4f18c4`. The Sashiko review of v3 showed that `wg_packet_tx_worker()`
> can still run after the final `wg_peer_put()`, so v4 adds patch 2,
> `flush_work(&peer->transmit_packet_work)`; this window was not reproduced.
> Patch 1 drops the wrong claim about `tx_queue` and says how the bug was
> found; patch 3 notes `NR_CPUS=1` above the loop. The series and the reply
> sent to the v3 thread are in [`v4/`](v4/). Selftests: all three patches pass
> with 4 and 1 vCPUs, in a 200-removal run with 1 vCPU and with
> `DEBUG_KERNEL=yes` on 1 and 4 vCPUs; with patch 3 alone, 1 vCPU fails with
> 4 leaked peers.
>
> The kernel no longer accepts an `Assisted-by:` tag (checkpatch reports it as an
> error). Disclose AI help as a paragraph in the changelog instead, as
> `Documentation/process/generated-content.rst` asks.

Two patches, generated on Linux 6.18.54. Patch 1 is a fix for `net`;
patch 2 is an RFC for `net-next`; both apply to those trees unchanged:

| Patch | What | Board equivalent |
|---|---|---|
| [`0001`](0001-wireguard-peer-free-packets-left-on-the-per-peer-que.patch) | Fix: packets left on the per-peer queues when a peer is removed keep the peer alive. Present since WireGuard was merged; applies on its own. | part of [`0008`](../patches/0008-wireguard-napi-crypt-up.patch) |
| [`0002`](0002-wireguard-run-crypto-in-the-peers-NAPI-polls-on-sing.patch) | With one possible CPU, crypto runs in budgeted per-peer NAPI polls instead of the crypt workqueue. | [`0008`](../patches/0008-wireguard-napi-crypt-up.patch) |

The cover letter is [`0000-cover-letter.patch`](0000-cover-letter.patch).

## Why not the first version

The first version ([`../patches/0005`](../patches/0005-wireguard-inline-crypto-up.patch),
with the budget in [`0007`](../patches/0007-wireguard-inline-tx-budget.patch))
encrypted inline in `ndo_start_xmit` with bottom halves off. It was fast, but a
review found problems that would block it:

- A routing loop through the device recursed into encryption on every level.
  Each level costs about 1.2 KB of stack, and the 8 KiB MIPS stack has no guard
  page; WireGuard has no loop guard of its own.
- Bottom-half-off work was bounded only by packet count, and the transmit
  worker drained its whole queue with bottom halves off.
- It was selected with `!CONFIG_SMP`, which misses SMP kernels on one CPU.

In patch 2 encryption runs only by whoever owns the TX NAPI: its poll, or a
sending task for one budget. A nested transmit finds the NAPI owned and just
queues. Transmit works in turns of 16 packets; receive keeps the default NAPI
weight, because 16 cost 11% of TCP receive throughput on the board (GRO
flushed more often). A static key selects the mode when
`num_possible_cpus() == 1`.

## Before sending

1. Check that the cover letter's "Tested:" paragraph matches what was run.
2. Apply to a current `net-next`:
   ```sh
   git clone https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git
   cd net-next && git am -3 ../000[12]-*.patch
   ```
3. Run the WireGuard selftests twice: once with several CPUs (workqueue path)
   and once with one (NAPI path). One CPU is enough; no `CONFIG_SMP=n` build is
   needed:
   ```sh
   make -C tools/testing/selftests/wireguard/qemu -j"$(nproc)"
   make -C tools/testing/selftests/wireguard/qemu -j"$(nproc)" NR_CPUS=1
   ```
4. Disclose the AI help in a changelog paragraph (no `Assisted-by:` tag; see
   `Documentation/process/generated-content.rst`). Read every line, then sign
   off yourself; a tool must not add a `Signed-off-by`:
   `git commit --amend --no-edit -s`.
5. Run `scripts/checkpatch.pl --strict` on the result. On 6.18.54 with a
   mainline `checkpatch.pl`, the only findings are the missing `Signed-off-by`
   and the `Fixes:` id, which it cannot resolve without a git tree. The id is
   `e7096c131e51`, the commit that added WireGuard.

## Sending

`net-next` is closed during the merge window; check
<https://patchwork.hopto.org/net-next.html> first.

Patch 1 stands on its own: a reproduced bug in WireGuard as merged, with a
`Fixes:` tag. It is the least contested part and can go first, alone, as
`[PATCH net]` with the reproducer described in its commit message; patch 2
then follows as the RFC.

```sh
git format-patch -2 --subject-prefix="RFC PATCH net-next" --cover-letter -o out/
# copy the text of 0000-cover-letter.patch into out/0000-cover-letter.patch
./scripts/get_maintainer.pl out/000[12]-*.patch
git send-email --to=wireguard@lists.zx2c4.com --to=netdev@vger.kernel.org \
  --cc="Jason A. Donenfeld <Jason@zx2c4.com>" out/*.patch
```
