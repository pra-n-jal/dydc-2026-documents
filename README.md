# DELHI YOUTH DIPLOMATIC CONCLAVE (DYDC 2026)

**Format:** 2-Day In-Person Multilateral Conclave, New Delhi (300–500 Delegates Across 6 Committees)

![DYDC Official Crest](build/dydc_logo.jpg)

---

## Official Publication Suite

### Primary Publications

| Publication | Pages | Audience & Contents |
| :--- | :-: | :--- |
| [**DYDC_2026_DoE_Proposal.pdf**](DYDC_2026_DoE_Proposal.pdf) | **4** | **Directorate of Education Strategic Proposal (Venue-Free):** Dedicated executive pitch for DoE leadership. 30% affirmative government school quota, 100% fee waiver, ₹0 cost to DoE, Deshbhakti & EMC curriculum synergy, 2-tier zonal bootcamps, bilingual committee access, child safeguarding, and 4 concrete administrative asks. Companion Markdown: [DYDC_2026_DoE_Proposal.md](DYDC_2026_DoE_Proposal.md). |
| [**DYDC_2026_Conclave_Brochure.pdf**](DYDC_2026_Conclave_Brochure.pdf) | **4** | **Conclave Prospectus & CM SHRI Partnership Blueprint:** Full MUN introduction, Six Calibrated Assemblies table, 30% affirmative government school quota (100% fee waiver, ₹0 cost to DoE), DoE institutional credibility endorsement, reciprocal CM SHRI Student Leadership Venture showcase, POCSO safety protocols, and operational rollout. |
| [**DYDC_2026_Conference_Handbook.pdf**](DYDC_2026_Conference_Handbook.pdf) | **12** | **Master Rules & Prep Manual:** Table of Contents, Secretariat Welcome Letter, 2-Day Schedule & Chamber Directory, Delegate 101, Glossary, Position Paper Rubric (20 pts), Rules of Procedure & Desk Cheat Sheet, Draft Resolution & Crisis Templates, Adjudication Rubric & Tally Sheet, Code of Conduct & Helplines. |
| [**DYDC_2026_Committee_Themes_and_Guides.pdf**](DYDC_2026_Committee_Themes_and_Guides.pdf) | **14** | **Theme Compendium & Seat Rosters:** Capacity Matrix, 8-Part Chair Template, and dedicated 2-page Study Guides + official Country/Portfolio Matrices for **DISEC**, **UNHRC**, **UNSC**, **AIPPM**, **CCC (1991 Reforms)**, and **JCC**. |

### Standalone Committee Handouts (`committee_guides/`)

- [DISEC_Background_Guide.pdf](committee_guides/DISEC_Background_Guide.pdf) *(3 pp. — Autonomous Weapon Systems & AI, 60 Nations)*
- [UNHRC_Background_Guide.pdf](committee_guides/UNHRC_Background_Guide.pdf) *(3 pp. — Human Rights & Civilian Infrastructure in Conflict, 47 States)*
- [UNSC_Background_Guide.pdf](committee_guides/UNSC_Background_Guide.pdf) *(3 pp. — Maritime Security & Chokepoints, 15 Members + 5 Observers)*
- [AIPPM_Background_Guide.pdf](committee_guides/AIPPM_Background_Guide.pdf) *(3 pp. — National Education Policy, Skills & Youth Employment, 50 Portfolios)*
- [CCC_1991_Background_Guide.pdf](committee_guides/CCC_1991_Background_Guide.pdf) *(3 pp. — 1991 Indian Economic Crisis Cabinet, 22 Portfolios)*
- [JCC_Background_Guide.pdf](committee_guides/JCC_Background_Guide.pdf) *(3 pp. — Dual-Cabinet Geopolitical Crisis Simulation, 2×15 Cabinets)*

---

## Directory Structure & Rebuilding

- `build/` — Publication engine ([brochure_engine_v2.py](build/brochure_engine_v2.py)), committee briefs ([dydc_committees_data.py](build/dydc_committees_data.py)), crest ([dydc_logo.jpg](build/dydc_logo.jpg)), and cover banner ([dydc_banner_crimson.png](build/dydc_banner_crimson.png)).
- `source_docs/` — Original draft Markdown files (`01`–`09`).
- `committee_guides/` — Individual per-committee PDF handouts.

To rebuild all 9 PDFs cleanly without leaving temporary files behind:

```powershell
python build\brochure_engine_v2.py
```
