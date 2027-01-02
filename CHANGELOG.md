# Changelog

## 0.4.1 - 2027-01-02

- README only: reading a scan now costs one call, and when to build your own parser instead.

## 0.4.0 - 2026-12-28

- `Registrum.start_accounts_list(numbers)` and `Registrum.accounts_list(list_id)`: accounts figures
  for up to 1,000 companies in one go, scanned accounts included.

## 0.3.0 - 2026-12-28

- `Registrum.financials(number, scanned=True)` reads the figures from accounts filed as a scan.
  Calls without it send the same request as before.

## 0.2.0 - 2026-10-15

First release on PyPI. Same code as the unpublished 0.1.0. The `companies-house` name
once belonged to a different, since-deleted project (previsedigital/companies_house, versions
0.1.0-0.1.2, 2018), and PyPI never allows a deleted filename to be reused, so this line
starts at 0.2.0.

## 0.1.0 / 0.1.1 - never published

- `CompaniesHouse`: company, search, officers, psc, filing_history, charges, and `iter_*` paging helpers.
- Rate-limit handling: pre-emptive wait on low `X-Ratelimit-Remain`, bounded 429 retries honouring `Retry-After` / `X-Ratelimit-Reset`, bounded retry of 502/503/504.
- `Registrum`: company, search, financials, psc_chain, bundle, and `start_trial(email)`.
- Exceptions: `NotFound`, `AuthError`, `TrialUnverified`, `RateLimited`, `APIError`.
