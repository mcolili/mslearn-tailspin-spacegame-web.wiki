## 1 — Problem & Opportunity

**Title:**  
**Course Updates Are Valuable — But Current Notification Patterns Can Be Noisy**

**Objective:** Establish business pain and why this matters now.

**Content blocks:**
- **Current challenge**
  - Users need to know when course content is updated.
  - If notifications are too frequent, users ignore them.
  - If notifications are delayed or unclear, engagement drops.
- **Scale reality**
  - Large audience per course (up to 10k users).
  - Many courses and recurring updates.
- **Opportunity**
  - Turn update notifications into a retention and re-engagement driver.

**Visual suggestion:**
- Left side: “Too many alerts” icon cluster.
- Right side: “Missed updates” icon.
- Bottom: arrow to “Smart notifications = better engagement”.

**Speaker notes (short):**
> We’re not solving whether to notify — we’re solving how to notify in a way that scales and stays useful.

---

## 2 — Proposed Solution (Business View)

**Title:**  
**Smart Course Update Notifications (Published-Only, In-App, Login-Time)**

**Objective:** Explain the model in simple terms.

**Core message:**
- On **publish**, system records a **course update event** (once).
- On **next login**, system checks relevant updates for that user.
- User receives **one combined in-app notification per course**.

**Simple flow (on slide):**

```mermaid
flowchart TD
    A["Course is PUBLISHED"] --> B["Record one Course Update Event (not per user)"]
    B --> C["User logs in"]
    C --> D{"Check"}
    D --> D1["1) Which courses user can access now"]
    D --> D2["2) Which published updates are new for this user"]
    D --> D3["3) Whether user had access when update was published"]
    D1 --> E["Create or refresh ONE in-app notification per course"]
    D2 --> E
    D3 --> E
    E --> F["Example: Mathematics P5 has 3 new updates"]
```

**Why this model:**
- Reduces spam
- Keeps messages relevant
- Scales efficiently

**Speaker notes:**
> We separate “content update happened” from “when the user should see it,” which gives us better relevance and performance.

---

## 3 — User Experience Wireframe

**Title:**  
**What the User Sees**

**Objective:** Make it tangible for non-technical audience.

**Sections on slide:**
- **Header bell badge** (e.g., 🔔 3)
- **Dropdown preview** (latest unread course updates)
- **Full notifications page** (read/unread + “View Course” action)

**Example copy on cards:**
- “Mathematics P5 — 3 new published updates”
- “Science Lower Sec — 1 new published update”

**Key UX principles (small bullets):**
- One item per course (not per edit)
- Clear unread state
- Direct navigation to updated course

**Speaker notes:**
> This is familiar behavior for users, but with smarter grouping so they see signal, not noise.

---

## 4 — Business Impact & Differentiators

**Title:**  
**Why This Wins (for Schools and Platform Growth)**

**Objective:** Translate architecture choice into commercial value.

**Impact areas:**
- **Adoption:** More users return to course content after updates.
- **Satisfaction:** Less notification fatigue, clearer value.
- **Scalability:** Avoids heavy per-user notification fan-out at publish time.
- **Trust & relevance:** Notifications reflect accessible, published content only.

**Differentiators to highlight:**
- Published-only logic (no draft noise)
- Combined updates per course
- Uses existing in-app notification capability (faster rollout path)

**Optional KPI panel (targets):**
- Notification click-through rate
- % users visiting updated course within 48h
- Unread-to-read conversion
- Reduction in duplicate notifications

**Speaker notes:**
> This is not just a feature — it is an engagement mechanism that’s practical at enterprise scale.

---

## 5 — Rollout Plan, Risks & Sales Enablement

**Title:**  
**Implementation Plan and Go-to-Market Readiness**

**Objective:** Show control, readiness, and next steps.

**Rollout phases:**
1. **Phase 1 (MVP)**  
   - In-app course-update notifications  
   - Combined per course  
   - Next-login generation
2. **Phase 2 (Optimization)**  
   - Better message text templates  
   - Notification filters/reporting
3. **Phase 3 (Expansion)**  
   - Optional digest/email strategy (if needed later)

**Key dependencies/risk management:**
- Define “published update” trigger clearly
- Ensure access timing logic is accurate
- Track metrics from day one

**Sales enablement deliverables:**
- Demo script + screenshots
- One-page feature brief
- FAQ: “Why users get/not get specific updates”

**Call to action (end of slide):**
- Approve MVP scope
- Align pilot schools
- Start with measurable success criteria

**Speaker notes:**
> We can position this as a high-value improvement with low user retraining and clear measurable outcomes.

