# SPF, DKIM, and DMARC on the 10,000 most popular domains

Totals from a DNS survey of 10,000 domains, measured on December 22, 2026. The full report, with every table, is at [iply.dev/guides/email-authentication-survey](https://iply.dev/guides/email-authentication-survey).

Of 7,255 domains with a mail server:

| Record | Domains | Share |
| --- | ---: | ---: |
| SPF | 6,779 | 93.4% |
| DMARC | 6,108 | 84.2% |
| SPF and DMARC | 5,999 | 82.7% |
| DMARC with quarantine or reject | 4,589 | 63.3% |
| Neither SPF nor DMARC | 367 | 5.1% |
| TLS reporting (TLS-RPT) | 354 | 4.9% |
| MTA-STS | 305 | 4.2% |

2.7% of 6,736 SPF records need more than the 10 DNS lookups that RFC 7208 allows. The median record needs 4.

DMARC policies of the same 7,255 domains:

| Policy | Domains | Share |
| --- | ---: | ---: |
| p=reject | 2,656 | 36.6% |
| p=quarantine | 1,933 | 26.6% |
| p=none | 1,503 | 20.7% |
| Several records or no valid policy | 16 | 0.2% |
| No DMARC record | 1,147 | 15.8% |

By rank in the Tranco list:

| Rank | Domains with mail | SPF | DMARC | Quarantine or reject |
| --- | ---: | ---: | ---: | ---: |
| 1 to 1,000 | 695 | 93.8% | 89.1% | 75.7% |
| 1,001 to 5,000 | 2,795 | 93.2% | 84.6% | 65.7% |
| 5,001 to 10,000 | 3,765 | 93.6% | 83.0% | 59.2% |

## The file

[`email-authentication-survey-2026.csv`](email-authentication-survey-2026.csv) holds every table of the report. It has totals only, no single domains.

| Column | Meaning |
| --- | --- |
| `table` | The table, such as `dmarc-policy` or `spf-lookups` |
| `measure` | What was counted |
| `domains` | Number of domains |
| `base` | Number of domains in the group |
| `base_description` | What the group is |
| `share_percent` | `domains` as a share of `base` |

## Method

- **Domains:** the first 10,000 of [Tranco list 79Z6X](https://tranco-list.eu/list/79Z6X).
- **Queries:** nine for each domain on December 22, 2026, to Cloudflare 1.1.1.1 and Google 8.8.8.8.
- **Analysis:** the parsers behind the [SPF](https://iply.dev/tools/dns/spf), [DKIM](https://iply.dev/tools/dns/dkim), and [DMARC](https://iply.dev/tools/dns/dmarc) checkers of iply.dev.
- **Domains with a mail server:** domains with an MX record that names a host.
- **DKIM:** 103 common selector names on a random sample of 404 domains with mail from the top 100,000. DNS cannot list selectors, so the real share is higher.

## Limits

- Popular domains are not typical. Smaller domains probably publish fewer of these records.
- For at most 30 domains per record type the resolver returned an error. They count as domains without the record.
- In 443 SPF records a part could not be followed, mostly because it depends on the message. Their lookup count is a minimum.

## Reuse

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Name the source, for example:

> iply.dev, "SPF and DMARC adoption: 10,000 domains measured", December 2026, based on Tranco list 79Z6X. https://iply.dev/guides/email-authentication-survey
