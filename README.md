# System Design

24 infrastructure and platform designs I'm writing in 2026–2027 — CI/CD, Kubernetes, AWS, security, data and AI platforms. Each one is a short design doc with a diagram, the trade-offs, failure modes, cost and a 10–15 min video where I explain it from memory.

By [Nicolas G. Teixeira](https://nicolasteixeira.dev) · DevSecOps / Platform Engineer

## How each design is structured

Every folder follows [`TEMPLATE.md`](./TEMPLATE.md):

0. TL;DR + diagram
1. Requirements
2. Estimates
3. Design
4. Trade-offs & decisions
5. Failure modes & security
6. Patterns used (12-pattern checklist)
7. Cost
8. 10× scale
— What I'd do differently · References

Diagrams follow [`_diagram-style`](./_diagram-style/).

## Index

| # | Design | Published | Video |
|---|---|---|---|
| 01 | Secure CI/CD for 200 services | — | — |
| 02 | AWS multi-account landing zone | — | — |
| 03 | Multi-region active-active Kubernetes | — | — |
| 04 | Secrets in CI/CD and Kubernetes | — | — |
| 05 | Central observability | — | — |
| 06 | Disaster recovery with RTO/RPO tiers | — | — |
| 07 | Tenant isolation in B2B SaaS | — | — |
| 08 | Hub-and-spoke network with controlled egress | — | — |
| 09 | IAM at scale | — | — |
| 10 | Event streaming with Kafka (MSK) | — | — |
| 11 | Internal platform with golden paths | — | — |
| 12 | Policy as code for 50 teams | — | — |
| 13 | Supply chain ready for the EU CRA | — | — |
| 14 | Progressive delivery with automatic rollback | — | — |
| 15 | Zero-downtime database migrations | — | — |
| 16 | Self-service ephemeral environments (PRs and AI agents) | — | — |
| 17 | Terraform platform at scale | — | — |
| 18 | FinOps | — | — |
| 19 | Multi-tenant LLM gateway | — | — |
| 20 | RAG platform for runbooks | — | — |
| 21 | Sandbox for AI agents and MCP | — | — |
| 22 | Global edge: CDN, WAF, DDoS | — | — |
| 23 | Security findings pipeline (5,000 repos) | — | — |
| 24 | Zero-trust access | — | — |

## Publishing checklist

For each design, in this order:

- [ ] Folder `NN-short-name/` with `README.md` (from the template), `diagram.excalidraw`, `diagram.svg` and `sources.md`
- [ ] All 8 sections filled, cost with region and pricing date, 12 patterns checked
- [ ] Nothing internal from any employer or client — generic examples only, no secrets
- [ ] Video (10–15 min, English) on YouTube, link added to the design and to this index
- [ ] Page on the site
- [ ] LinkedIn post: hook → what was delivered → links

If the week is tight: publish the text without the video and record it the next week. The text never slips.

## License

Text and diagrams: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
