# 🧪 Track 3: Duplicate Sighting Log (Admin-Led Duplicate Interception & Comment Consolidation)

## 🎯 Objective & Strategic Goal
In real-world community reporting, neighbors rarely search an existing database before submitting a sighting—they spot a cat, tap `+`, and post immediately. To prevent board clutter and fragmented sighting histories without adding pre-submission search friction, this test validates an **admin-led moderation interception workflow**: catching duplicate standalone posts in the approval queue, rejecting redundant cards, and consolidating repeat sightings inside a single canonical card's comment thread.

---

## ⚖️ Honest Engineering Trade-Off & Scalability Analysis
> **Platform Constraint & Operational Trade-Off:**
> Padlet does not provide native AI image-matching or automated duplicate-post detection. Rather than forcing contributors to search the board before posting—which introduces friction and increases drop-off—this architecture intentionally shifts duplicate detection onto the **administrator's moderation queue**.
>
> * **Why This Works at Neighborhood Scale (Phase 2.5):** With a localized HDB estate footprint and a small, recognizable population of community cats, manual visual cross-checking by the board administrator takes seconds and guarantees 100% accuracy without sacrificing guest ease-of-use.
> * **Known Bottleneck & Future Migration Trigger:** Manual triage is **O(n) human-bound**—as active cat profiles and daily submissions scale across multiple blocks or precincts, visual cross-checking becomes an operational bottleneck. If daily post volume exceeds manageable moderation capacity, the architecture will require migrating from a no-code Padlet board to a structured database (e.g., Supabase/PostgreSQL) with automated block-level filtering, canonical cat ID tagging, or image-similarity alerts.

---

## 🛠️ Testing Methodology (How the Test Was Done)
1. **Test Phase A — Unfiltered Duplicate Submission (Real-World User Behavior):**
   * Opened the secret Padlet board in an unauthenticated mobile browser session (Apple iPhone 11 Pro Max, iOS Safari Private Browsing) and bypassed the search bar to simulate a neighbor immediately tapping `+` to submit a duplicate sighting of an existing cat (e.g., matching coat pattern and block location).
2. **Test Phase B — Administrator Visual Cross-Check & Interception:**
   * Switched to the logged-in **Board Administrator** view to audit incoming submissions in the `Awaiting approval` queue.
   * Visually cross-checked the pending post against existing canonical profiles in the column (coat markings, ear-tip status, and block number) to detect the duplicate before publication and triggered **`Reject`**.
3. **Test Phase C — Clean Board Verification & Comment Thread Consolidation:**
   * Verified that rejecting the duplicate preserved a single canonical card on the board, and confirmed that repeat sightings can be logged directly inside that canonical card's `Add comment` thread with zero login barriers.

---

## 📊 Verification Metrics & Logs (The Results)

### 📝 Test Phase A: Duplicate Submission & Moderation Interception
* **Test Hardware:** Apple iPhone 11 Pro Max (iOS Safari — Private Mode)
* **Unauthenticated Submission Friction:** **0% (Passed).** Contributors can submit sightings immediately without account creation or mandatory pre-search steps.
* **Duplicate Leakage to Live Board:** **0% (Passed).** Padlet's `Require approval` setting intercepted the duplicate post under **`Awaiting approval`**, preventing unverified duplicate cards from appearing publicly.

### 📝 Test Phase B: Administrator Triage & Duplicate Rejection
* **Detection Mechanism:** **Manual Visual Triage (Passed).** Administrator cross-referenced coat pattern, ear-tip indicator, and block location against the existing canonical card and executed **`Reject`**.
* **Queue Resolution:** Duplicate post cleanly purged from the board column with zero impact on the original canonical entry.

### 📝 Test Phase C: Canonical Card & Comment Timeline Consolidation
* **Guest Comment Accessibility:** **0% Login Barrier (Passed).** Follow-up sightings submitted via `Add comment` publish immediately beneath the canonical card under an auto-generated guest alias, maintaining a single chronological timeline per cat.

---

## 🏁 Data Governance Verdict
**PASSED (With Documented Scalability Boundary)** — Combining zero-friction guest submissions with mandatory admin queue interception successfully eliminates public duplicate clutter while preserving a single source of truth per cat for neighborhood-scale deployment.

---

## 📁 Appendix: Technical Evidence (Visual Assets)

### 📸 Appendix Item A: Admin-Led Duplicate Interception & Comment Consolidation (4 Screenshots)
<details>
<summary>🔍 Click to expand: Complete 4-Step Visual Verification Log (iPhone 11 Pro Max)</summary>

1. **Unfiltered Duplicate Submission:** Simulated neighbor submitting a duplicate sighting without searching first, intercepted under **Awaiting approval** *(Insert Screenshot 1)*

![TPA](./images/track-3-1-duplicate-pending.png)

2. **Admin Visual Cross-Check:** Board Administrator view comparing the pending duplicate side-by-side against the existing canonical cat card with **Reject / Approve** controls *(Insert Screenshot 2)*

![TPA](./images/track-3-2-admin-duplicate-triage.png)

3. **Clean Board Post-Rejection:** Board state after clicking **Reject**, confirming the duplicate card is removed and only one canonical cat profile remains *(Insert Screenshot 3)*

![TPA](./images/track-3-3-board-after-reject.png)

4. **Consolidated Comment Timeline:** Follow-up sighting logged inside the canonical card's **comments section** with zero login friction *(Insert Screenshot 4)*

![TPA](./images/track-3-4-comment-consolidated.png)

</details>
