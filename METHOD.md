# Method and sources

This page explains what AI Register records, how it suggests risk tiers and which open points it flags. Each rule is linked to the provision it is based on, so the logic can be checked.

**Legal status checked:** 4 December 2026, against the AI Act as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI, in force since 27 July 2026).

The tool helps organise evidence. It does not replace legal advice, and a suggested tier is always a suggestion to confirm.

## 1. What the register covers

| Part | What it records | Why | Source |
| --- | --- | --- | --- |
| AI systems | Purpose, vendor, department, owner, provider or deployer role, risk tier, personal data, status, last review | You can only manage and train for AI you know about. The AI Act's duties depend on the role and the risk tier. | AI Act Articles 3(3)–(4), 6, 26, 50 |
| People and training | Groups or people, the systems they use, last training and its topic | Evidence of the measures taken for staff and others using AI on your behalf | AI Act Article 4 |
| Literacy measures | Policies, e-learnings, workshops, help channels, with a pointer to the evidence | Article 4 asks for measures, adapted to technical knowledge, experience, education and the context of use | AI Act Article 4 |

**Article 4 after the Digital Omnibus:** providers and deployers must take measures to support the AI literacy of their staff and of other persons operating AI on their behalf. The duty to take measures remains; there is no requirement to certify a particular level for each person. That is why the register records measures and training dates, not test scores.

## 2. Risk tiers

| Tier in the tool | Meaning | Obligations start | Source |
| --- | --- | --- | --- |
| Prohibited | A practice banned under Article 5 | 2 February 2025 | AI Act Article 5 |
| High-risk · Annex I product | AI that is, or is a safety component of, a product needing third-party conformity assessment under Annex I legislation (for example medical devices, machinery, toys, lifts) | 2 August 2028 | AI Act Article 6(1), Annex I; Article 113 as amended |
| High-risk · Annex III | A use listed in Annex III (for example recruitment, credit scoring, access to essential services), unless an Article 6(3) exception applies | 2 December 2027 | AI Act Article 6(2)–(3), Annex III; Article 113 as amended |
| Transparency (Article 50) | Interacts directly with people, generates content others see, or recognises emotions or biometric categories | 2 August 2026 | AI Act Article 50 |
| Minimal risk | None of the above. Only AI literacy (Article 4) applies, plus any voluntary codes. | – | AI Act Article 4 |
| Not yet assessed | Placeholder until someone checks the system | – | – |

## 3. Tier wizard

The wizard asks four groups of questions and takes the **highest** tier that applies, in this order: prohibited, Annex I high-risk, Annex III high-risk, transparency, minimal.

| Question group | Options offered | Source |
| --- | --- | --- |
| 1. Prohibited practices | Social scoring; manipulative or deceptive techniques; emotion recognition at work or in education; untargeted scraping of facial images; biometric categorisation by sensitive traits | Article 5(1)(a), (c), (e), (f), (g) |
| 2. Regulated product | Is, or is a safety component of, a product that needs a notified body | Article 6(1), Annex I |
| 3. Annex III areas | Recruitment, promotion, termination or monitoring of workers; access to or grading in education; creditworthiness or life and health insurance pricing; access to public benefits or essential services; safety components of critical infrastructure; remote biometric identification or emotion recognition of customers | Annex III points 1, 2, 3, 4, 5 |
| 4. Transparency | Talks directly to people; generates text, images, audio or video others see; emotion recognition or biometric categorisation | Article 50(1)–(3) |

## 4. Catalogue of common tools

The catalogue offers 23 typical systems with a suggested tier and the reason. The suggestion assumes the usual way the tool is used. The same product can land in a different tier when it is used differently; for example, a general assistant used to rank job applicants becomes an Annex III use.

| Examples | Suggested tier | Reason |
| --- | --- | --- |
| Microsoft 365 Copilot, ChatGPT, Gemini, Claude, GitHub Copilot, DeepL, Grammarly, meeting recaps | Minimal | General internal productivity |
| Website chatbot, AI image generation, AI text for publications | Transparency | Talks to people or creates content others see (Article 50) |
| Applicant screening, employee performance analytics, credit scoring | High-risk · Annex III | Annex III points 4 and 5(b) |
| Fraud detection | Minimal | Expressly excluded from Annex III point 5(b) |
| Emotion analysis of employees | Prohibited | Article 5(1)(f) |
| AI in a medical device | High-risk · Annex I | Article 6(1); use the [MedTech AI Act Navigator](https://harishindl.github.io/medtech-ai-act-navigator/) for detail |
| In-house AI agent or bot | Not yet assessed | Depends entirely on what it is built to do |

## 5. Open points flagged

| Check | Rule | Basis |
| --- | --- | --- |
| Not yet assessed | Any active system without a tier | Good practice for an inventory |
| No owner | Any active system without an accountable owner | Good practice; supports Article 26 for deployers |
| Review overdue | Last review more than 12 months ago, or never | Good practice; annual review is a common audit expectation |
| High-risk without trained oversight | High-risk system with no "Human oversight" group trained in the last 12 months that lists it | Article 26(2): deployers assign oversight to people with the necessary competence, training and authority |
| Groups without recent training | No literacy measure in the last 12 months | Article 4 |
| Systems no group is trained for | A system no people group lists (except company-wide tools) | Article 4 |
| Prohibited practice flagged | Any system in the prohibited tier | Article 5 |

The 12-month intervals are a practical default chosen for this tool. The AI Act itself does not set a review interval.

## 6. Limitations

- Provider obligations for high-risk systems (Articles 8–17) are only pointed to, not tracked in detail.
- General-purpose AI model obligations (Articles 51–55) apply to model providers and are out of scope.
- Article 6(3) exceptions for Annex III uses are mentioned, not assessed.
- GDPR duties (records of processing, DPIA) and works-council rights under national law are related but out of scope.

## Privacy

All data stays in the browser's local storage. Nothing is sent to a server. Export to JSON or Excel to back up or share.

## Sources

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2026/1744 (Digital Omnibus on AI)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- [European Commission: AI literacy questions and answers](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers)
- [European Commission guidelines on prohibited AI practices (February 2025)](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act)

Found an error or a change in the law? Please [open an issue](https://github.com/harishindl/ai-register/issues).
