# China Travel Open Data (CC BY 4.0 CSVs)

Structured, UTF-8 CSV reference tables for China inbound entry policies and urban metro payment acceptance, compiled from dated official notices published by China's Ministry of Foreign Affairs (MFA), National Immigration Administration (NIA), and municipal rail operators.

- **Canonical dataset pages & methodology:** [https://pandawander.com/data/](https://pandawander.com/data/)
- **Interactive zero-login eligibility checker:** [China Visa & 240-Hour Transit Checker](https://pandawander.com/tools/china-visa-checker/)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (credit PandaWander, link to the canonical dataset page, and indicate changes)

---

## Included CSV Files

| File | Rows | Canonical Page & Schema | Last Checked |
| --- | ---: | --- | --- |
| [`data/china-30-day-entry-exemption.csv`](data/china-30-day-entry-exemption.csv) | 50 | [China 30-Day Entry Exemption: Country List and Expiry Dates](https://pandawander.com/data/china-30-day-entry-exemption/) | 2026-12-03 (MFA 1 Dec 2026 extension notice) |
| [`data/china-240-hour-transit-countries.csv`](data/china-240-hour-transit-countries.csv) | 57 | [China 240-Hour Transit: 57 Eligible Countries and 65 Ports](https://pandawander.com/data/china-240-hour-transit-ports/) | 2026-10-31 |
| [`data/china-240-hour-transit-ports.csv`](data/china-240-hour-transit-ports.csv) | 65 | [China 240-Hour Transit: 57 Eligible Countries and 65 Ports](https://pandawander.com/data/china-240-hour-transit-ports/) | 2026-10-31 |
| [`data/china-metro-payments.csv`](data/china-metro-payments.csv) | 8 | [China Metro Payment by City: Contactless Cards, QR Codes and Tickets](https://pandawander.com/data/china-metro-payment-by-city/) | 2026-10-31 |

---

## Dataset Notes & Scope Boundaries

1. **30-Day Unilateral Entry Exemption (`china-30-day-entry-exemption.csv`)**
   - Covers the 50 countries in China's unilateral ordinary-passport entry exemption list per MFA's 1 December 2026 extension notice (`https://www.mfa.gov.cn/wjbzwfwpt/kzx/tzgg/202612/t20261201_12070696.html`) and the MFA Consular FAQ (`https://cs.mfa.gov.cn/lh/lhqz_149493/cjwd/`), checked `2026-12-03`.
   - Distinguishes the **49 countries extended through December 31, 2028 (24:00 Beijing time)** (covering the prior 48-country group and Russia) from **Brunei** (`No end date set`). Separate bilateral mutual-exemption agreements (e.g., Singapore, Malaysia, Thailand) remain outside this unilateral list.
2. **240-Hour Visa-Free Transit (`china-240-hour-transit-countries.csv` & `china-240-hour-transit-ports.csv`)**
   - Follows the NIA English policy notice (`https://en.nia.gov.cn/n147418/n147463/c183412/content.html`) and NIA Announcement No. 4 of 2026 (August 20, 2026).
   - Preserves NIA serial order (`sn` 1–65) across 24 provincial-level regions and explicitly records permitted stay-area boundaries (including the 6 partial-province regions: Shanxi, Heilongjiang, Jiangxi, Guangxi, Sichuan, and Yunnan).
3. **Metro Payment Acceptance by City (`china-metro-payments.csv`)**
   - Covers Beijing, Shanghai, Guangzhou, Chengdu, Hangzhou, Chongqing, Wuhan, and Nanjing.
   - Separates direct contactless foreign bank-card turnstile tap, Alipay/WeChat transport QR codes, and ticket-machine/service-counter options. Unverified capabilities remain marked explicitly rather than inferred.

---

## Citation

> PandaWander Editorial Team (2026). *China Entry Exemption, 240-Hour Transit Ports & City Metro Payments (Official-Source CSV Datasets)*. PandaWander. https://pandawander.com/data/

Questions or corrections: `hello@pandawander.com` (include the dataset URL and official source notice).

## Archival DOI (Zenodo)

- Latest archival snapshot (v2026.12): [10.5281/zenodo.24895589](https://doi.org/10.5281/zenodo.24895589) ([Zenodo record](https://zenodo.org/records/24895589))
- All-versions Concept DOI: [10.5281/zenodo.24612163](https://doi.org/10.5281/zenodo.24612163)
