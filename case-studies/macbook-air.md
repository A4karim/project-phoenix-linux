# Case study 001 — MacBook Air revival

## Hardware observed
- Intel Core 2 Duo L9400
- NVIDIA GeForce 320M using nouveau
- Approximately 4 GB RAM (3.6 GiB visible)
- Apple TS256C SSD
- Linux Mint XFCE

## Observations
| Metric | Before | After |
|---|---:|---:|
| Boot time | 48.133 s | 31.765 s |

Reduction: approximately 34%. Multiple changes were made; individual causal effects have not been established. SSD SMART and short self-test passed at the time of inspection; this does not guarantee future reliability.

## Changes documented
- XFCE top panel and Plank dock
- Review of optional startup applications
- ZRAM using zram-tools
- Firefox hardware acceleration disabled experimentally; revert if performance worsens
- Smartphone Bluetooth keyboard/mouse
- Citrix Workspace Linux client tested successfully by the owner; exact version and compatibility still need documentation. Prefer a supported stable release for production.

## Next steps
Confirm exact model and OS version, capture privacy-safe screenshots, document commands and rollback instructions, and review security implications before publication.

No patient information or credentials belong in this repository.
