# Visa rules with official sources — open dataset (preview)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24784769.svg)](https://doi.org/10.5281/zenodo.24784769)

> **Snapshot as of 3 December 2026 — preview release.** This is a research compilation published for informational and research purposes; it makes no claim to accuracy, completeness or currency. Rules change often. The data is provided **as is, without any warranty**, for information only; it is not legal or immigration advice, and entry decisions are made by border authorities. Always check the official source or the embassy before travelling. The always-current version of every rule is on **[canigo.world](https://canigo.world)**.

A compilation of entry rules for ordinary-passport tourists, collected from official government sources: legal acts, immigration services and official e-visa / ETA portals. Each row links to the specific page or act the rule was taken from, together with the date it was last checked, so every row can be verified at its source.

Compiled by **[CanIGo](https://canigo.world)** — a visa and travel guide for travellers from Russia, Kazakhstan, Uzbekistan, Kyrgyzstan, Belarus and neighbouring countries. Each row also links to the matching page on canigo.world (`canigo_page`), with conditions and travel context.

## File

[`data/visa-rules-official.csv`](data/visa-rules-official.csv) — 726 passport → destination rules.

| Column | Meaning |
|---|---|
| `passport_iso`, `passport` | Passport (ISO 3166-1 alpha-2 code, English name) |
| `destination_iso`, `destination` | Destination (ISO 3166-1 alpha-2 code, English name) |
| `regime` | `VISA_FREE`, `ETA` (electronic travel authorisation that is not a visa), `E_VISA`, `VISA_ON_ARRIVAL`, `VISA_REQUIRED`, `NO_ADMISSION` |
| `max_stay_days` | Maximum stay per entry, where the source states it |
| `official_source`, `official_source_url` | The legal act or page the rule was taken from |
| `last_checked` | Date the source was last checked (YYYY-MM-DD) |
| `canigo_page` | The same rule on canigo.world |

Only rows whose source link points to a specific page or legal act are included. Rows that could only be traced to the general front page of an authority's website are left out of this release.

Country names follow ISO 3166-1. Coverage is deepest for the passports of Russia, Kazakhstan, Belarus, Ukraine, Uzbekistan, Kyrgyzstan, Tajikistan, Turkmenistan, Azerbaijan, Armenia, Moldova and Georgia. Rules that a destination publishes for many nationalities at once (e.g. the UK ETA list, Georgia's visa-free list, the EU visa regulation) appear for every passport they name.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: **"Data: CanIGo (canigo.world)"** with a link to https://canigo.world.

---

## По-русски

> **Снимок на 3 декабря 2026 года, предварительная версия.** Это исследовательская подборка, опубликованная в информационных и исследовательских целях; она не претендует на точность, полноту и актуальность. Правила часто меняются. Данные предоставляются «как есть», без гарантий, только для информации; это не юридическая и не миграционная консультация, решение о въезде принимает пограничная служба. Перед поездкой сверяйтесь с официальным источником или посольством. Актуальная версия каждого правила — на **[canigo.world](https://canigo.world)**.

Подборка правил въезда для туристов с обычным паспортом, собранная по официальным государственным источникам: правовым актам, сайтам миграционных служб и официальным порталам e-visa / ETA. В каждой строке — ссылка на конкретную страницу или акт и дата последней проверки. Составитель — **[CanIGo](https://canigo.world)**. Лицензия CC BY 4.0, с указанием «Данные: CanIGo (canigo.world)».
