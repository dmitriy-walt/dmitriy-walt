# Map Load Issue under VPN (Incidental Finding & Isolation) - Commercial Project (Anonymized)

> ⚠️ **NDA Notice:** Project name, URLs, screenshots and sensitive data are
> anonymized. Testing approach and artifacts reflect my actual contribution.

## Project Info
- **Project type:** Map-based mobile & web application
- **My role:** Manual QA (incidental finding during regular use)
- **Period:** December 2026
- **Tools:** Mobile/desktop app build, VPN, manual observation, internal bug tracker

## Task / Context
While using the app with a VPN enabled, I noticed that the map screen loaded
only partially - some tiles were missing. This was not a planned test session;
the issue was noticed incidentally. I decided to isolate the variable
(VPN on/off) and document the finding according to the internal bug report
template.

## Test Cases & Results

### TC-01: Verifying map tile loading with VPN enabled vs disabled
| Field | Value |
|-------|-------|
| **Steps** | 1. Enable VPN. 2. Open the app and go to the map screen. 3. Wait for tiles to load. 4. Disable VPN and reload the map. 5. Relaunch the app several times without VPN. |
| **Expected** | The map loads fully regardless of network conditions; failed tile requests are retried or handled gracefully. |
| **Actual** | **With VPN (Country USA):** map rendered only partially, tiles missing, no automatic retry. **Without VPN:** map loaded fully. **After subsequent launches (no VPN):** issue did not reproduce. |
| **Result** | ❌ **Failed** (environment-dependent behavior) |
| **Comments** | 1. Issue correlates with VPN usage. 2. No stable reproduction after VPN disabled - documented as intermittent. |
| **Attachments** | ![Partial map load](./images/map-vpn-on-redacted.png) ![Full map load](./images/map-vpn-off-redacted.png) |

## Summary of Results
| Test Case | Result |
|-----------|--------|
| TC-01 | ❌ Failed (environment-dependent, intermittent) |

**Not passed:** 1 of 1 — due to the found defect (BUG-007).

## Defect Log

### BUG-007: Map tiles load partially when VPN is enabled
| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **Priority** | Medium |
| **Status** | Reported |
| **Environment** | [Device / OS / app build - redacted] with VPN enabled |

**Steps to reproduce:**
1. Enable VPN.
2. Open the app and navigate to the map screen.
3. Wait for tiles to load.

**Expected:** The map loads completely; tile requests that fail are retried or a fallback/error state is shown.
**Actual:** The map renders only partially - some tiles are missing. No automatic retry occurs.

**Comments:**
1. **Reproducibility:** 1/1 with VPN enabled, 0/3 after disabling VPN.
2. **Workaround:** disable VPN.
3. **Hypothesis:** tile requests are blocked or time out through the VPN, and the client lacks retry/timeout handling.
4. Screenshots are redacted to comply with NDA.

**Attachments:**
![Partial map load](./images/map-vpn-on-redacted.png)
![Full map load](./images/map-vpn-off-redacted.png)

## Conclusion
This incidental finding was a good lesson in **variable isolation and honest reproducibility reporting**.

I noticed the issue during regular use, not in a planned test session. Instead of stopping at "the map doesn't load," I isolated the condition (VPN on/off), confirmed the difference in behavior, and documented the result with honest reproducibility (1/1 with VPN, 0/3 without). I also proposed a workaround and a hypothesis for the root cause.

This illustrates that QA is not only about executing planned test cases - noticing a problem in everyday use and turning it into a structured, actionable bug report is just as valuable. An intermittent, environment-dependent bug is still a valid finding when the conditions and reproducibility are documented clearly.
