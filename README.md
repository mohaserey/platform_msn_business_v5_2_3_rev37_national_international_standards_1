# platform_msn_business_v5_2_3_rev37_national_international_standards_1
# Platform MSN Business V5.2.3 (Rev37)

**ក្រុមហ៊ុន មហាសិរីណេតវើក (អឹមអេសអិន) ឯ.ក — MAHASEREY NETWORK (MSN) CO., LTD.**  
*National & International Standards • ISO 9001 & ISO/IEC 27001*

A single-file web interface built with HTML, Tailwind CSS, and Google Fonts for **Mahaserey Network (MSN) Co., Ltd.**, featuring a 4-language switcher (`km`, `en`, `ko`, `zh`), live share valuation and 65% founder intellectual capital parity indicators, a shareable invite modal, a corporate governance pledge form, a 5-tier organizational chart, and navigation across 7 core modules.

## Features Overview

- **Multi-Language Controls (`km`, `en`, `ko`, `zh`)**: UI controls for Khmer (`ខ្មែរ`), English (`EN`), Korean (`한국어`), and Chinese (`中文`).
- **Share Valuation & 65% Intellectual Capital Parity Card**:
  - Displays **2,000,000 total shares** (initial baseline of **$20.00/share** / **$40,000,000.00** total valuation).
  - Tracks **65% Founder Intellectual Capital** (`1,300,000` shares) alongside cash investments and economic activity adjustments, with controls for a **$50,000,000** investment simulation (`KIM CHANG GILL`), custom investment entries, and reset.
- **Official Invite & Social Share Modal**:
  - Includes a referrer selector, a direct registration link input with copy actions, a promotional post template, and social share buttons (**Telegram**, **WhatsApp**, **Messenger**, and **Facebook Post**).
- **Corporate Governance Charter & Pledge Form**:
  - Outlines vision/mission, management policy, corporate articles/share capital, and internal rules/automated warning policies, paired with a **បាទ (Yes - Male) / ចា៎ស (Yes - Female)** commitment form.
- **5-Tier Organizational Structure & Print View**:
  - Visualizes Tier 1 through Tier 5 leadership and departments, with print/PDF styling (`@media print`).
- **7-Module Tab Navigation**:
  1. Governance & Official Org Chart
  2. 5-Segment Participation & 4 Stakeholders
  3. MSN Marketplace
  4. KPIs & Promotion Evaluation
  5. Registration & MSN-Coins System (`+100` / `+10` Coins)
  6. Board of Directors & Automated Warnings
  7. SOP & Job Descriptions (20 Roles, 4 Languages)

## Repository Structure
.
├── index.html   # Main HTML markup, styling, and UI controls
└── README.md    # Project documentation

## Running Locally

No build step is required. Open `index.html` directly in a browser or serve the directory with a local static server:

```bash
git clone <your-repository-url>.git
cd <your-repository-folder>
npx serve .
# or
python3 -m http.server 8080

## Official Contacts

- **Official MSN Hotline:** `0883 683 999` / `0883 689 689`
- **General Director Hotline:** `096 352 6656`
- **Headquarters:** Phnom Penh, Kingdom of Cambodia


## Implementation Notes

- This file currently provides the HTML/CSS structure, layout, modals, and print styles. Client-side JavaScript functions (such as `setGlobalLanguage`, `switchTab`, `simulateKimChangGillInvestment`, `submitGovernancePledge`, and share modal helpers) and full panels for Tabs 2–7 should be added or connected before production use.
- Connect secure backend services and persistent storage before handling real user registrations, financial figures, or coin balances.
