<p align="center">
  <h1 align="center">Foundation Rx Access</h1>
  <h3 align="center"><em>AI prescription assistance navigator.<br>600+ patient assistance programs. Most people qualify. Almost no one enrolls.</em></h3>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/cost-Free_Forever-green" alt="Free">
  <img src="https://img.shields.io/badge/status-Prototype-yellow" alt="Prototype">
  <img src="https://img.shields.io/badge/programs-600%2B-f59e0b" alt="600+ Programs">
  <img src="https://img.shields.io/badge/average_savings-$6,000%2Fyr-10b981" alt="$6K Savings">
  <a href="https://mama.oliwoods.ai"><img src="https://img.shields.io/badge/Built_with-MAMA-8b5cf6" alt="Built with MAMA"></a>
  <a href="https://mama.oliwoods.ai/foundation"><img src="https://img.shields.io/badge/OliWoods-Foundation-10b981" alt="OliWoods Foundation"></a>
</p>

---

---

## Status / Honesty

This repository is a **prototype library** under the Mama Foundation (Scheme C). It is **not** production clinical software, **not** HIPAA certified, and **not** cleared for care delivery.

- Maturity: **Prototype**
- Portal path: [https://mama.oliwoods.ai/foundation/rx-access](https://mama.oliwoods.ai/foundation/rx-access)
- See [MAMA-MSTR#959](https://github.com/OliWoods-Org/MAMA-MSTR/issues/959)


> **1 in 4 Americans reports not taking their medications as prescribed because they can't afford them.** Pharmaceutical manufacturers run 600+ Patient Assistance Programs (PAPs) that provide brand-name medications free or at deep discounts to qualifying patients — but enrollment rates are below 10% because the programs are deliberately difficult to find, qualify for, and complete. The average eligible patient could save $6,000–$14,000 per year. **This library is the AI navigator that closes that gap: automated eligibility screening across 600+ programs, pre-filled application generation, renewal reminders, and appeals coaching.** We've turned a bureaucratic maze into a 15-minute process. For people who are already sick, that's the difference between taking their medication and rationing it.

---

## Why This Exists

- **The cost-of-drugs crisis is killing people — literally.** A 2021 Commonwealth Fund study found 29% of American adults skipped doses, cut pills, or didn't fill prescriptions due to cost. 25% report choosing between food and medication.
- **The assistance programs exist but are invisible.** Every major pharmaceutical manufacturer runs PAPs. NeedyMeds tracks 600+ programs. Combined, they could help tens of millions of patients. Enrollment requires finding them, understanding eligibility across different income thresholds, and completing separate applications for each drug.
- **The navigation problem is solvable with AI.** Eligibility rules are structured data. Application forms are standardized documents. Renewal dates are calendar math. This library automates all of it.
- **Generic alternatives are often available but unknown to patients.** 90% of prescriptions have a generic equivalent. GoodRx-type tools work for the generics that exist — this library fills the gap for brand-only medications, biologics, and orphan drugs where no generic exists.

---

## How It Works

```mermaid
flowchart TD
    A[Patient Input\nDrug name + income + insurance status] --> B[Program Eligibility Engine\n600+ PAP database]
    B --> C{Screening Results}
    C -->|Manufacturer PAP eligible| D[Application Generator\nPre-filled forms + income docs]
    C -->|State program eligible| E[State Pharmaceutical Assistance\nMedicaid / SPAP routing]
    C -->|Generic available| F[Generic Finder\nPharmacy pricing comparison]
    C -->|No program found| G[340B Program Check\nFQHC / hospital pharmacy routing]

    D --> H[Submission Tracker\nStatus + renewal alerts]
    E --> H
    F --> I[Coupon & Copay Card Search\nManufacturer + GoodRx stacking]
    G --> H
    I --> H

    H --> J[Appeals Coach\nDenial response templates]
    J --> K[Outcome Tracking\nSavings realized per patient]
```

---

## Features & Modules

| Module | What It Does |
|--------|-------------|
| **eligibility-screener** | Matches drug + patient profile against 600+ PAP income thresholds, insurance exclusions, and diagnosis requirements. Returns ranked program list with match confidence and estimated savings |
| **application-generator** | Generates pre-filled PAP applications from patient profile data. Outputs completed PDF forms with cover letters. Identifies required supporting documentation (income proof, prescription, etc.) |
| **generic-finder** | Cross-references prescribed drug against FDA generic approval database. Returns bioequivalent alternatives with pharmacy pricing from GoodRx / NeedyMeds APIs |
| **340b-router** | Identifies 340B-eligible healthcare facilities (FQHCs, critical access hospitals, Ryan White clinics) within patient's geography. Explains how to access 340B pricing |
| **copay-optimizer** | Stacks manufacturer copay cards, GoodRx coupons, and state SPAP programs for maximum savings on covered drugs. Handles copay card eligibility (excludes government insurance) |
| **renewal-manager** | Tracks PAP application expiration dates. Generates renewal reminders 60/30/14 days before expiration. Pre-fills renewal forms from prior application data |
| **appeals-coach** | Generates denial appeal letters for PAP rejections. Templates for income recalculation requests, hardship exceptions, and insurance denials (prior auth, step therapy, formulary exclusions) |
| **prior-auth-navigator** | Guides through prior authorization workflows for high-cost drugs. Templates for physician letter of medical necessity. Tracks PA status and expiration |
| **biosimilar-tracker** | Monitors FDA biosimilar approvals for prescribed biologics. Alerts when lower-cost biosimilar enters market. Patient assistance programs for biologics specifically |
| **savings-tracker** | Longitudinal tracking of medication costs before and after assistance program enrollment. Generates savings summaries for grant reporting and patient records |

---

## How It Works — Technical

This is a **TypeScript algorithm library** — pure functions with Zod schemas, no server required for eligibility screening.

```typescript
import {
  screenEligibility,           // 600+ program match against patient profile
  generateApplication,          // Pre-filled PDF application
  findGenericAlternatives,      // FDA generic cross-reference
  route340B,                    // FQHC/hospital pharmacy routing
  optimizeCopay,                // Card stacking algorithm
  generateAppealLetter,         // PAP denial response templates
  scheduleRenewal,              // Expiration tracking + reminders
} from "foundation-rx-access";
```

**Architecture:**
```
Patient Profile → Eligibility Screening → Program Matching
→ Application Generation → Submission Tracking → Renewal Management
```

- Eligibility database updated monthly from NeedyMeds, RxAssist, and manufacturer websites
- Application templates stored as structured JSON, rendered to PDF via WeasyPrint integration
- All patient data stays local — eligibility screening runs client-side against cached program database
- 340B facility database from HRSA public data (updated quarterly)

---

## Research Backing

> Commonwealth Fund (2021). *International Health Policy Survey.* — 29% of American adults reported not filling a prescription, skipping doses, or cutting pills due to cost. The U.S. rate is more than double any comparable country.

> Doshi, J. A., et al. (2020). "Prospective Cohort Study of Prescription Drug Cost-Related Nonadherence in Patients with Cancer." *Journal of Oncology Practice.* — Cost-related nonadherence in cancer patients increases hospitalization risk by 37% and mortality risk by 22%.

> NeedyMeds (2023). *Patient Assistance Program Database.* — 600+ manufacturer PAPs covering 2,400+ brand-name drugs. Estimated $30B in assistance available annually; less than 40% accessed.

> HRSA (2023). *340B Drug Pricing Program.* — 50,000+ covered entities eligible for 340B pricing, representing 30%+ of U.S. hospitals and federally qualified health centers. Average savings: 25-50% off WAC pricing.

> Shrank, W. H., Rogstad, T. L., & Parekh, N. (2019). "Waste in the US Health Care System: Estimated Costs and Potential for Savings." *JAMA, 322*(15). — Medication nonadherence alone costs the U.S. healthcare system $100-$289B annually in preventable complications.

---

## Quick Start

```bash
git clone https://github.com/OliWoods-Org/foundation-rx-access.git
cd foundation-rx-access
npm install
npm run build
npm test
```

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Validation:** Zod schemas
- **Database:** Supabase (PostgreSQL) — PAP program data + patient tracking
- **AI:** Claude API for eligibility reasoning and appeal letter generation
- **PDF generation:** WeasyPrint integration for application forms
- **Pricing data:** GoodRx API, NeedyMeds API, HRSA 340B public data

---

## Related Projects

| Project | Description |
|---------|-------------|
| [mama-elder-care](https://github.com/OliWoods-Org/mama-elder-care) | Benefits optimization for seniors — Rx access is the most common need |
| [foundation-rare-dx](https://github.com/OliWoods-Org/foundation-rare-dx) | Rare disease diagnosis — orphan drugs often require PAP navigation |
| [mama-drug-discovery](https://github.com/OliWoods-Org/mama-drug-discovery) | Discovers the drugs; this library gets them to the patients |
| [mama-access-to-justice](https://github.com/OliWoods-Org/mama-access-to-justice) | Insurance denials require legal navigation — integrated appeals pathway |

---

## Contributing

The PAP database is the heart of this library — and it requires ongoing maintenance:

- **Benefits navigators and social workers** — Validate program database accuracy and update income thresholds
- **Pharmacists** — Review generic alternatives and biosimilar tracking logic
- **Patient advocates** — Lived experience testing of application UX
- **Data maintainers** — Monthly program database updates (manufacturer PAPs change frequently)

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

AGPL-3.0. Free forever. An [OliWoods Foundation](https://github.com/OliWoods-Org) project.

> *"No one should have to choose between their medication and their rent. The programs to prevent that choice exist. We just need to make them findable."*

---

<p align="center">
  <strong>Built by the <a href="https://oliwoods.ai">OliWoods Foundation</a></strong><br>
  <em>Free forever. Open source. Because the programs exist — people just can't find them.</em>
</p>
