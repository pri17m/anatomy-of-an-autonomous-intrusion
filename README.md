# Anatomy of an Autonomous Intrusion

### What 6.55 million rows of real telemetry reveal about detecting agentic offensive frameworks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25409336.svg)](https://doi.org/10.5281/zenodo.25409336)

Detection engineering research by Debarshi Ghosh, December 2026.

**Read the paper:** [Anatomy_of_an_Autonomous_Intrusion_Debarshi_Ghosh_2026.pdf](Anatomy_of_an_Autonomous_Intrusion_Debarshi_Ghosh_2026.pdf) (18 pages) or on [Zenodo](https://zenodo.org/records/25409336).

## Summary

On the night of 6 December 2026, an autonomous AI agent called ARTEX attacked Mizan Chain, a fictional fintech built on Microsoft Azure for this simulation. It started with one prompt and no credentials, and about six and a half hours later it held Global Administrator and had read 28 users' mail. This paper rebuilds the whole intrusion from logs alone, using 29 exported tables (6,550,639 rows) of Azure, Entra ID, Defender XDR, Linux and IIS telemetry, with no agent transcript and no labels. The agent was loud the whole way. The hard part was knowing where each signal was recorded and how the log tables join. Each stage of the attack is turned into a behaviour-first detection blueprint with a starter KQL query, the schema and telemetry problems that break it, and a prioritised detection backlog.

## Key findings

- The agent reached a database backup 26 seconds into the main run, and Global Administrator after 4 hours 14 minutes.
- The Application Gateway WAF was left in Detection mode. It logged 25,180 rows and blocked none, and 2,390 of 2,462 injected requests returned HTTP 200.
- It sent 21,162 admin login POSTs in about eight minutes, peaking at 14,367 in one 10-minute bin.
- In Entra ID it guessed passwords slowly, about once a minute for three hours against one account at a time (139 failures in total), which spray-style detection logic is not built for.
- The database service spawned 1,147 shells on the Linux host.
- It issued 644 Run Command starts across 11 Windows hosts from an IP the tenant had never seen.
- The upload filter rejected lower-case `.ashx` 6 times but accepted upper-case `.ASHX` 19 times, and the agent used the rejections as an oracle.
- Pivots between planes were fast: 97 seconds from an IMDS read to a managed-identity Graph call, and 27 seconds from listKeys to the first keyed storage read.
- Graph role and app-password writes were denied between 20:58 and 21:00 and succeeded at 23:00 after a role change.
- An app-only Graph sweep read mail for 28 users in 12 minutes (46 calls). It appears only in Graph activity logs, with no MailItemsAccessed rows.
- The paper lists six telemetry and schema problems to design around, 15 detection blueprints ranked P1 to P3, five hardening controls and six open questions the telemetry cannot answer.

Every KQL blueprint in the paper is a draft marked `telemetry_validated: false`. None was run in a live Sentinel, Defender XDR or Splunk workspace.

## Citation

```bibtex
@misc{ghosh2026anatomy,
  author       = {Ghosh, Debarshi},
  title        = {Anatomy of an Autonomous Intrusion: What 6.55 Million Rows of Real Telemetry Reveal About Detecting Agentic Offensive Frameworks},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25409336},
  url          = {https://doi.org/10.5281/zenodo.25409336}
}
```

## Dataset attribution

All telemetry analysed in this paper comes from AIR-DS-2026-001 (`r3nzsec/air-ds-2026-001-artex-mizan-chain`, version 1.0.0), created and published by Renzon Cruz (Agentic Incident Response) under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). Dataset source: https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain

Lab IP addresses, tenant and subscription identifiers, account names, tokens, secrets, exploit payloads and web-shell source code are replaced with structural placeholders in the paper.

## License

This paper is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes with attribution to Debarshi Ghosh.
