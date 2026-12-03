# Visa rules from official sources — open dataset

> **Snapshot as of 3 December 2026.** Rules change — the always-current version of every rule is on **[canigo.world](https://canigo.world)**.

Entry rules for ordinary-passport tourists, **every row backed by an official government source**: a ministry of foreign affairs, an immigration service, an official gazette or an official e-visa / ETA portal. No visa aggregators, no "visa services", no scraped third-party tables — if there is no official page for a rule, it is not in this dataset.

Maintained by **[CanIGo](https://canigo.world)** — a visa and travel guide for travellers from Russia, Kazakhstan, Uzbekistan, Kyrgyzstan, Belarus and their neighbours. The live, human-readable version of every row (with conditions, health and safety notes, flights and seasons) is linked in the `canigo_page` column.

## Files

| File | Rows | What |
|---|---|---|
| [`data/visa-rules-official.csv`](data/visa-rules-official.csv) | 840 | Passport → destination: regime, maximum stay, the official source and its URL, the date we last checked it |
| [`data/digital-nomad-visas.json`](data/digital-nomad-visas.json) | 26 | Digital-nomad / remote-work visa programmes, each verified on the programme's official page |

### `visa-rules-official.csv`

| Column | Meaning |
|---|---|
| `passport_iso`, `passport` | Passport (ISO 3166-1 alpha-2, English name) |
| `destination_iso`, `destination` | Destination country |
| `regime` | `VISA_FREE`, `ETA` (electronic travel authorisation that is not a visa), `E_VISA`, `VISA_ON_ARRIVAL`, `VISA_REQUIRED`, `NO_ADMISSION` |
| `max_stay_days` | Maximum stay per entry, when the official source states it |
| `official_source`, `official_source_url` | The government page or act the row is taken from |
| `last_checked` | When that page was last checked (YYYY-MM-DD) |
| `canigo_page` | The same rule on canigo.world, with context |

Coverage is deepest for the passports of Russia, Kazakhstan, Belarus, Ukraine, Uzbekistan, Kyrgyzstan, Tajikistan, Turkmenistan, Azerbaijan, Armenia, Moldova and Georgia; rules that a destination publishes for all nationalities at once (e.g. the UK ETA list, Georgia's visa-free list) appear for every passport they name.

## How it is built

1. **Official sources only.** Each rule comes from a parser over one official page or legal act, or from a manual check against the official page. The URL in the row is that page.
2. **Watched.** The official pages behind the rules are re-read regularly by our parsers and a page watchdog; when the part of a page that holds a rule changes, the rule is re-checked.
3. **Newest rule wins.** When two official sources disagree, the more recent one is used; older agreements count only if nothing newer replaced them.

Rules change. Always confirm with the official source (or the embassy) before you travel — that is exactly why every row carries its URL and check date.

## Disclaimer

The data is provided **as is, without any warranty**, for information only. It is not legal or immigration advice. Entry decisions are made by border authorities; always check the official source or the embassy before travelling.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely, including commercially, with attribution: **"Data: CanIGo (canigo.world)"** with a link to https://canigo.world.

---

## По-русски

> **Снимок на 3 декабря 2026 года.** Правила меняются — актуальная версия каждого правила на **[canigo.world](https://canigo.world)**.

Открытый набор данных о визовом режиме, где **каждая строка подтверждена официальным государственным источником**: МИД, миграционной службой, официальным правовым порталом или государственным порталом e-visa / ETA. Без визовых агрегаторов и сторонних таблиц: если официальной страницы нет — правила в наборе нет.

Ведёт **[CanIGo](https://canigo.world)** — справочник по визам и путешествиям для граждан России, Казахстана, Узбекистана, Кыргызстана, Беларуси и соседних стран. Полная версия каждого правила (условия, безопасность, здоровье, перелёты, сезоны) — по ссылке в колонке `canigo_page`.

Данные предоставляются «как есть», без гарантий, и не являются юридической или миграционной консультацией; решение о въезде принимает пограничная служба. Перед поездкой всегда сверяйтесь с официальным источником — поэтому в каждой строке есть ссылка и дата проверки. Лицензия CC BY 4.0, с указанием «Данные: CanIGo (canigo.world)».
