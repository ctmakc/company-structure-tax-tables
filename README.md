# International company structures: tax and setup tables by business type

The right company form depends on the business model first: where the team sits, who the clients are and how money moves. These tables put the options for an IT agency, a SaaS product, a freelance consultant, a crypto project and a holding side by side, then add the jurisdiction facts that change the arithmetic: Cyprus moving to 15% in 2026, the 22/78 Estonian distribution tax, the UAE 9% and QFZP regime, Georgia, the Bahamas and the Marshall Islands, US LLC fees and CFC notification duties for owners.

**Website:** https://ctmakc.github.io/company-structure-tax-tables/ · [Русский](https://ctmakc.github.io/company-structure-tax-tables/ru/) · [Українська](https://ctmakc.github.io/company-structure-tax-tables/uk/)

## Contents

| # | Block | Format | Source (EN / RU / UK) |
|---|---|---|---|
| 01 | International Company for an IT Agency: Jurisdiction, Contracts and Tax | table | [EN](https://offshora.com/en/industries/it-agency-international-company/) · [RU](https://offshora.com/ru/industries/it-agency-international-company/) · [UK](https://offshora.com/uk/industries/it-agency-international-company/) |
| 02 | SaaS Company Jurisdiction: Stripe, VAT and Code Ownership | table | [EN](https://offshora.com/en/industries/saas-company-jurisdiction/) · [RU](https://offshora.com/ru/industries/saas-company-jurisdiction/) · [UK](https://offshora.com/uk/industries/saas-company-jurisdiction/) |
| 03 | A Company Abroad for Freelancers and Consultants: When It Pays Off | table | [EN](https://offshora.com/en/industries/consultants-freelancers-company/) · [RU](https://offshora.com/ru/industries/consultants-freelancers-company/) · [UK](https://offshora.com/uk/industries/consultants-freelancers-company/) |
| 04 | Jurisdiction for a Crypto and Web3 Company: Licensing, MiCA and DAC8 | table | [EN](https://offshora.com/en/industries/crypto-web3-company-structure/) · [RU](https://offshora.com/ru/industries/crypto-web3-company-structure/) · [UK](https://offshora.com/uk/industries/crypto-web3-company-structure/) |
| 05 | International Holding Company: Dividends, Taxes and Choice of Country | table | [EN](https://offshora.com/en/guides/international-holding-company/) · [RU](https://offshora.com/ru/guides/international-holding-company/) · [UK](https://offshora.com/uk/guides/international-holding-company/) |
| 06 | Offshore Company Cost: All Expenses Over 24 Months | table | [EN](https://offshora.com/en/guides/offshore-company-total-cost/) · [RU](https://offshora.com/ru/guides/offshore-company-total-cost/) · [UK](https://offshora.com/uk/guides/offshore-company-total-cost/) |
| 07 | Cyprus Company Registration in 2026: 15% Tax and 5% on Dividends | table | [EN](https://offshora.com/en/jurisdictions/cyprus-company-registration/) · [RU](https://offshora.com/ru/jurisdictions/cyprus-company-registration/) · [UK](https://offshora.com/uk/jurisdictions/cyprus-company-registration/) |
| 08 | How to Register a Company in the Bahamas: Taxes, Substance and Reporting | table | [EN](https://offshora.com/en/jurisdictions/bahamas-company-registration/) · [RU](https://offshora.com/ru/jurisdictions/bahamas-company-registration/) · [UK](https://offshora.com/uk/jurisdictions/bahamas-company-registration/) |
| 09 | Marshall Islands Company Formation: Tax, Reporting and Shipping | table | [EN](https://offshora.com/en/jurisdictions/marshall-islands-company/) · [RU](https://offshora.com/ru/jurisdictions/marshall-islands-company/) · [UK](https://offshora.com/uk/jurisdictions/marshall-islands-company/) |
| 10 | How to Form a US LLC as a Non-Resident: EIN, Form 5472 and Taxes | table | [EN](https://offshora.com/en/jurisdictions/us-llc-registration/) · [RU](https://offshora.com/ru/jurisdictions/us-llc-registration/) · [UK](https://offshora.com/uk/jurisdictions/us-llc-registration/) |
| 11 | Corporate tax rates | list | [EN](https://offshora.com/en/jurisdictions/uae-free-zone-company/) · [RU](https://offshora.com/ru/jurisdictions/uae-free-zone-company/) · [UK](https://offshora.com/uk/jurisdictions/uae-free-zone-company/) |
| 12 | Conditions for QFZP status | list | [EN](https://offshora.com/en/jurisdictions/uae-free-zone-company/) · [RU](https://offshora.com/ru/jurisdictions/uae-free-zone-company/) · [UK](https://offshora.com/uk/jurisdictions/uae-free-zone-company/) |
| 13 | How an OÜ's profit is taxed | list | [EN](https://offshora.com/en/jurisdictions/estonia-ou-registration/) · [RU](https://offshora.com/ru/jurisdictions/estonia-ou-registration/) · [UK](https://offshora.com/uk/jurisdictions/estonia-ou-registration/) |
| 14 | What e-Residency gives you and what it does not | list | [EN](https://offshora.com/en/jurisdictions/estonia-ou-registration/) · [RU](https://offshora.com/ru/jurisdictions/estonia-ou-registration/) · [UK](https://offshora.com/uk/jurisdictions/estonia-ou-registration/) |
| 15 | Profit tax | list | [EN](https://offshora.com/en/jurisdictions/georgia-company-registration/) · [RU](https://offshora.com/ru/jurisdictions/georgia-company-registration/) · [UK](https://offshora.com/uk/jurisdictions/georgia-company-registration/) |
| 16 | Small business status: 1% for individual entrepreneurs only | list | [EN](https://offshora.com/en/jurisdictions/georgia-company-registration/) · [RU](https://offshora.com/ru/jurisdictions/georgia-company-registration/) · [UK](https://offshora.com/uk/jurisdictions/georgia-company-registration/) |
| 17 | CFC Rules for a Foreign Company: What an Offshore Company Owner Needs to Know | table | [EN](https://offshora.com/en/guides/controlled-foreign-companies-cfc/) · [RU](https://offshora.com/ru/guides/controlled-foreign-companies-cfc/) · [UK](https://offshora.com/uk/guides/controlled-foreign-companies-cfc/) |

## Files

- `data/company-structure-tax-tables.json` — all blocks with titles, rows or items and source URLs in English, Russian and Ukrainian.
- `data/csv/<lang>/<block>.csv` — one CSV per block and language (`en`, `ru`, `uk`); every row carries its `source_url`.
- `docs/` — the GitHub Pages site (one page per language).

## Example

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/ctmakc/company-structure-tax-tables/main/data/company-structure-tax-tables.json"
data = json.load(urllib.request.urlopen(url))
for block in data["blocks"]:
    print(block["id"], block["title"]["en"])
```

## Русский

**Международная компания под тип бизнеса: таблицы налогов и требований.** Форма компании зависит прежде всего от модели бизнеса: где сидит команда, кто клиенты и как движутся деньги. В таблицах рядом стоят варианты для IT-агентства, SaaS-продукта, консультанта-фрилансера, криптопроекта и холдинга, а дальше идут факты по юрисдикциям, которые меняют расчёт: переход Кипра на 15% в 2026 году, эстонский налог 22/78 на распределение, 9% и режим QFZP в ОАЭ, Грузия, Багамы и Маршалловы острова, сборы LLC в США и уведомления о КИК для владельцев.

## Українська

**Міжнародна компанія під тип бізнесу: таблиці податків і вимог.** Форма компанії залежить насамперед від моделі бізнесу: де працює команда, хто клієнти і як рухаються гроші. У таблицях поруч стоять варіанти для IT-агенції, SaaS-продукту, консультанта-фрилансера, криптопроєкту та холдингу, а далі йдуть факти за юрисдикціями, що змінюють розрахунок: перехід Кіпру на 15% у 2026 році, естонський податок 22/78 на розподіл, 9% і режим QFZP в ОАЕ, Грузія, Багамські та Маршаллові острови, збори LLC у США та повідомлення про КІК для власників.

## Sources

Compiled from the free knowledge base of [Offshora](https://offshora.com/), a company formation and corporate services provider: [Company structures by industry on Offshora](https://offshora.com/en/industries/), [Jurisdiction reviews](https://offshora.com/en/jurisdictions/). Each block links to the page it was taken from; those pages cite the underlying laws and registries.

Rates, fees and deadlines change. Check them with the registry of the jurisdiction before acting. This is reference material and does not replace tax or legal advice.

## Licence

Data: [CC BY 4.0](LICENSE). Corrections are welcome through issues.
