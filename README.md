# anagami.accountants

Изходното съдържание на [anagami.accountants](https://anagami.accountants) — международният англоезичен сайт на **Anagami Accountants**. Представя услугите за регистрация и управление на фирми, счетоводство, данъци, международни юрисдикции, стратегически финансов надзор и споделени сервизни центрове (SSC), с отделни страници за счетоводители, физически лица, бизнеси, данъчни и бизнес консултанти и VC фондове, както и блог „Insights“.

> Сайтът е изграден върху **WordPress**. Репото съдържа собствената ни разработка и съдържание: страниците, шаблоните, child темата, собствените плъгини и code snippets. Не съдържа WordPress core, `wp-config.php`, база данни, медийни файлове и платени или външни плъгини и теми.

## Как работи сайтът

- **WordPress + Elementor Pro** (тема Hello Elementor) с Jeg Elementor Kit.
- Страниците и шаблоните (хедър, футър, архив, loop item) са експортирани като **Elementor JSON** (`content/*/*.json`).
- SEO с Rank Math, hCaptcha за формите, чат с Crisp, бисквитки с Kukie.

## Съдържание

| Вид | Брой |
|---|---|
| Страници | 17 |
| Статии | 16 |
| Elementor шаблони | 13 |

## Страници

| Страница | Език | Публикувана | Файл |
|---|---|---|---|
| Anagami Accountants | — | 2025-05-19 | `content/page/2-home.json` |
| Incorporation Management | — | 2025-05-21 | `content/page/24-incorporation-management.json` |
| Accounting management | — | 2025-05-21 | `content/page/26-accounting-management.json` |
| Tax management | — | 2025-05-21 | `content/page/28-tax-management.json` |
| International jurisdictions | — | 2025-05-21 | `content/page/30-international-jurisdictions.json` |
| Strategic Finance Oversight | — | 2025-05-21 | `content/page/32-strategic-finance-oversight.json` |
| Shared Service Centres (SSC) | — | 2025-05-21 | `content/page/34-shared-service-centres-ssc.json` |
| Contact Us | — | 2025-05-21 | `content/page/105-contact-us.json` |
| About Us | — | 2025-05-22 | `content/page/332-about-us.json` |
| Coming Soon | — | 2025-06-24 | `content/page/982-coming-soon.json` |
| Insights | — | 2025-07-21 | `content/page/1166-insights.json` |
| Accountants | — | 2025-07-21 | `content/page/1203-accountants.json` |
| Individuals | — | 2025-11-24 | `content/page/1501-individuals.json` |
| Businesses | — | 2025-11-24 | `content/page/1517-businesses.json` |
| Tax Consultants | — | 2025-11-24 | `content/page/1526-tax-consultants.json` |
| Business Consultants | — | 2025-11-24 | `content/page/1538-business-consultants.json` |
| VCs (Venture Capital Firms) | — | 2025-11-24 | `content/page/1550-vcs-venture-capital-firms.json` |

## Статии

| Година | Брой статии |
|---|---|
| 2025 | 5 |
| 2026 | 11 |

<details><summary>Всички статии</summary>

| Статия | Език | Публикувана |
|---|---|---|
| 7 Tax Traps Growing Companies | — | 2025-05-23 |
| The Future Is Digital Accounting | — | 2025-05-23 |
| Opening a company in Europe | — | 2025-05-23 |
| Accounting Without Borders | — | 2025-05-23 |
| VAT registration in EU | — | 2025-05-23 |
| Doing Business in the EU: Tax, Setup & Reality | — | 2026-05-04 |
| Why Compliance Is Becoming the Biggest Cost in Global Business | — | 2026-05-05 |
| When You Need Strategic Accounting Oversight | — | 2026-05-06 |
| What It Really Takes to Run a Company in Multiple Countries | — | 2026-05-07 |
| The International Expansion Trap: Why Growth Breaks Companies | — | 2026-05-08 |
| Shared Service Centre in Bulgaria as a Growth Strategy | — | 2026-05-09 |
| Remote Team Across 5 Countries = 5 Tax Risks | — | 2026-05-10 |
| Permanent Establishment Risk: When You Accidentally Create a Tax Presence | — | 2026-05-11 |
| How to Structure a Crypto Business in the EU | — | 2026-05-12 |
| Doing Business in the EU: Tax, Setup & Reality | — | 2026-05-13 |
| Best Countries in Europe for International Companies (2026 Edition) | — | 2026-05-14 |

</details>

## Структура

```
content/elementor_library/
content/page/
content/post/
meta.json        ID, тип, език, дати и ревизии на всеки елемент
```

Всеки файл в `content/` е **текущата** версия на съответната страница или шаблон, експортирана от WordPress. Датите в таблиците са реалните дати на публикуване; пълната поредица от ревизии е в `meta.json`.
