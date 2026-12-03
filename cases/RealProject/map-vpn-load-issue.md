# Incidental Finding — Environment-Dependent Map Load Issue

**Project:** [Product under NDA] — Incidental Finding
**Date Completed:** December 2026
**Tools Used:** Mobile App Build or PC (WEB APP) / VPN / Manual Observation

---

## 📝 Project Context & Overview
This case was not part of a planned test session - I came across the issue incidentally while using the app with a VPN enabled. The map screen loaded only partially. I decided to isolate the variable (VPN on/off) and document the finding using a standard bug report structure. Product details are withheld due to NDA — the focus is on the observation and the testing approach.

---

## 🛠 My Approach & Deliverables

### 1. Noticing the Behavior
While using the app with the VPN enabled, I opened the map screen. The map rendered only partially — some tiles were missing, and no automatic retry occurred.

### 2. Isolating the Variable
I disabled the VPN and reloaded the map. This time the map loaded fully. I then relaunched the app several times without VPN to check whether the issue persisted.

### 3. Documenting the Finding
I recorded the behavior using the company's internal bug report template:
- **Reproducibility:** 1/1 with VPN, 0/3 after disabling
- **Workaround:** disable VPN
- **Severity / Priority:** Medium / Medium
- **Hypothesis:** blocked or timed-out tile requests, or missing retry handling on the client

### 4. Verifying the Result
After the VPN was disabled, the issue did not reproduce across subsequent launches. The finding was logged internally with screenshots and environment details.

---

## 📸 Proof of Work

*(Redacted screenshots — product name, logs, and endpoints masked to comply with NDA)*

**1. Partial Map Load (VPN ON):**
![Partial map load](./images/map-vpn-on-redacted.png)

**2. Full Map Load (VPN OFF):**
![Full map load](./images/map-vpn-off-redacted.png)

> Note: Screenshots are redacted versions of internal artifacts. No confidential data (product name, endpoints, logs) is disclosed.

---

## 💡 Conclusion
This incidental finding showed that the issue is environment-dependent and intermittent: it correlates with VPN usage but does not persist after the VPN is disabled. The key takeaway is that noticing a problem during regular use and then isolating the variable is a valuable QA habit — rather than only reporting "the map doesn't load," I narrowed it down to a specific condition and documented honest reproducibility. This approach helps developers triage faster and turns an accidental observation into a structured, actionable bug report.
