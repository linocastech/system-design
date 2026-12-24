# Diagram style

Tool: **[Excalidraw](https://excalidraw.com)** — keep the `.excalidraw` source next to the exported `diagram.svg` in each design folder. Optional: the AWS architecture icons library from [libraries.excalidraw.com](https://libraries.excalidraw.com).

![Example](./example.svg)

## Colours (pastel, by layer)

| Layer | Fill | Stroke |
|---|---|---|
| Compute (EKS, Lambda, ALB, services) | `#B5D4F4` | `#185FA5` |
| Data (RDS, S3, DynamoDB, Kafka) | `#C0DD97` | `#3B6D11` |
| Security (WAF, IAM, KMS, policy engines) | `#CECBF6` | `#534AB7` |
| CI/CD (pipelines, registries, GitOps) | `#FAC775` | `#854F0B` |
| External (users, third parties, other teams) | `#EAEAEA` | `#5E5E5E` |

![Legend](./legend.svg)

## Rules

1. Flow goes **left → right**; async or out-of-band paths go below.
2. **Numbered solid arrows** for the main request flow — the numbers match the steps in section 3 of the design.
3. **Dashed arrows** for deploys, async jobs and replication.
4. **Max ~15 boxes.** If it needs more, split into a high-level diagram and one zoom-in.
5. Group with a light frame for boundaries (account, VPC, cluster, region) and label the frame.
6. Legend in a corner of every diagram.
7. Export as **SVG**, white background, text readable on a phone.
8. No internal names, IPs, account IDs or anything from an employer or client.

## Recording test (before the first video)

Goal: 2 minutes explaining `example.svg` in English, from memory. Not published.

| Item | Pass when |
|---|---|
| Setup | OBS: screen with the diagram + small webcam in a corner |
| Audio | Peaks between −12 and −6 dB, no echo, no background noise |
| Screen | 1080p, 30 fps, diagram text readable on a phone |
| Content | Problem → flow 1 to 5 → one trade-off, in ~2 min, no script |
| Safety | Personal laptop, only the diagram open, notifications off, nothing from work on screen |

Then: watch it once on the phone, note 3 things to fix, record again only if audio or screen failed.
