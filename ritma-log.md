# Ritma weekly log

## 2026-12-11 (first run)
- Created `ritma.json` from the seed (20 entries) and `README.md`.
- Added: none. Removed: none.
- Checks NOT completed: the run's network policy blocked `www.youtube.com` and `apis.justwatch.com` (HTTP 403 from the proxy), so no entry could be verified for India availability. Per the keep-on-failure rule, all 20 entries were kept unchanged.
- Shadaa (2019): could not confirm Prime FLATRATE in IN via JustWatch, so the JioHotstar entry was NOT switched to the Prime link (`amzn1.dv.gti.4eb5de21-4c87-4ca3-d42e-f045a852a51f`). Still pending.
- No new films added, since they could not be verified.
- Fix: allow `www.youtube.com` and `apis.justwatch.com` in the environment's network settings.

## 2026-12-20
- Added: none. Removed: none. `ritma.json` unchanged (20 entries).
- Checks NOT completed: `www.youtube.com` and `apis.justwatch.com` are still blocked by the environment's network policy (HTTP 403 from the proxy), so no India availability checks or new-film searches could run. All entries kept per the keep-on-failure rule.
- Shadaa (2019): still not switched to Prime; JustWatch unreachable.
- Fix still needed: allow `www.youtube.com` and `apis.justwatch.com` in the environment's network settings.
