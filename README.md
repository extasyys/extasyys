# Aurelijus

**Cybersecurity student in Kaunas, Lithuania.** I’m looking for an internship in security operations, IT infrastructure or cloud security.

## [Proxmox security homelab](https://github.com/extasyys/homelab-security-lab)

I run my home firewall and a mix of Linux and Windows workloads on a Lenovo mini PC with **8 VMs and 4 LXC containers**. I use OPNsense for routing, Cloudflare Tunnel for web access, and Uptime Kuma and Beszel for monitoring.

When a storage pool filled up, I **recovered three paused VMs without rebooting them**. I moved two live system disks to a second SSD and verified the writes inside the guests.

[Incident report](https://github.com/extasyys/homelab-security-lab/blob/main/docs/storage-recovery.md) · [Network diagram](https://github.com/extasyys/homelab-security-lab/blob/main/docs/network-topology.md) · [Security roadmap](https://github.com/extasyys/homelab-security-lab/blob/main/docs/security-roadmap.md)

## [Strata inference on a 10 GB RTX 3080](https://github.com/extasyys/strata-rtx3080)

I used Windows ETW and CUDA traces to investigate stalls while running Qwen4 35B. I patched Strata’s C++ reader to serve small embedding reads from a second SSD, verify checksums and retry on the original drive if a read failed.

[![Matched decode improved 10.3% from 160.84 to 177.45 tok/s. Experimental peak of 234.26 tok/s reached the token cap during reasoning. The released patch peaked at 221.18 tok/s on a completed answer.](assets/strata-results.svg)](https://github.com/extasyys/strata-rtx3080/blob/main/PERFORMANCE.md)

The storage patch raised pooled decode throughput **10.3%** across six matched A/B pairs. It generated more tokens in roughly the same total time. I dropped the kernel fusion experiment that reached **234.26 tok/s** because it slowed down in a follow-up test.

[C++ patch](https://github.com/extasyys/strata-rtx3080/blob/main/release.patch) · [Peak and sustained results](https://github.com/extasyys/strata-rtx3080/blob/main/PERFORMANCE.md) · [Verify the benchmarks](https://github.com/extasyys/strata-rtx3080/blob/main/VERIFY.md)
