# ⚓ Ocean Ready App – Project Documentation

**Version:** 1.0 (Phase 1)

## 1. Vision & Goals

**Ocean Ready** is the ultimate digital assistant for aspiring long-distance sailors and adventurers preparing for major voyages — especially an Atlantic crossing.  
The app combines a project-specific checklist with detailed budget tracking to provide a complete, stress-free overview of progress and financial planning.

**Target Audience:**  
Bluewater sailors, cruisers, and boat owners planning long-term or complex projects (e.g. ARC participants, circumnavigators).

---

## 2. Core Features

### 2.1. Dynamic Checklist (To Do / To Buy)

The main project-tracking feature of the app.

**Default Template:**  
Users start with a pre-loaded _“Across the Atlantic”_ checklist containing hundreds of standard tasks and recommendations.

**Category Examples:**

- **Safety:** Flares, EPIRB, Life raft (service), ISAF compliance
- **Electronics/Navigation:** Satellite communication, AIS transponder, VHF (service), charts (paper/digital)
- **Boat Structure:** Rig inspection, engine maintenance, hull survey, spare parts
- **Provisioning & Logistics:** Supplies, water management, customs & paperwork

**Customization:**

- Add, edit, or delete custom tasks/items
- Filter by _Status_ and _Category_

**Status Tracking:**  
Each item has clear, visual status indicators:

- 🕓 **To Do / To Buy**
- 🔄 **In Progress / Ordered**
- ✅ **Done / Purchased** _(Triggers cost entry prompt, see 2.2 A)_

---

### 2.2. Financial Overview & Budget

A key feature that connects tasks to real expenses.

#### A. Purchases / One-Time Costs

When an item is marked as **Purchased**, the user enters:

- Price
- Currency _(auto-converted to base currency)_
- Date
- Optional upload: **Receipt/Invoice** _(stored in Documentation)_

**Dashboard Summary:**

- Total spent
- Breakdown by category

#### B. Subscriptions & Monthly Costs

For recurring expenses related to the voyage (e.g. satellite services, insurance).

**Fields:**

- Service name
- Monthly cost
- Start date
- Billing cycle _(monthly/yearly)_

**Summary:**  
Shows total monthly expenses from all active subscriptions.

#### C. Income _(optional)_

Add income sources (e.g. salary, dividends)  
→ For a full overview of project cash flow.

---

### 2.3. Resource Library & Documentation

**External Resources:**  
Save links to apps, websites, contacts, or external documents.

**Document Storage (required):**  
A protected section for important digital copies, e.g.:

- Passport copies
- Visas
- Boat documentation
- Insurance policies

**Security:**  
Must require extra authentication (PIN/Biometric) at each access.

---

## 3. User Interface (UI) & User Experience (UX)

**Design Philosophy:**  
Clean, minimalist, and easy to read — even in bright sunlight.  
Focused on quick and stress-free use onboard.

### 3.1. Navigation Structure (Tab Bar)

The app uses a **bottom tab bar** with the following sections:

1. ✅ Checklist (Main view)
2. 💰 Budget (Financial overview)
3. 📁 Resources (Documents & Links)
4. 🌍 Explore (Inspiration & Templates)
5. ⚙️ Profile / Settings

### 3.2. Screen-Specific Requirements

- **Checklist View:**

  - Filters for _Status_ and _Category_
  - Color coding:
    - Green = Done
    - Gray = Pending

- **Budget View:**

  - Visual charts (pie/bar) for category spending

- **Explore View:**
  - “Add to My List” button for quick import

**Offline-First:**  
The app must remain fully functional without internet access.

---

## 4. Technical Specification (Phase 1)

| Component         | Specification                              |
| ----------------- | ------------------------------------------ |
| **Platforms**     | iOS & Android (Single Codebase)            |
| **Main Stack**    | React Native                               |
| **Database**      | SQLite (or similar offline-first solution) |
| **Cloud Backend** | TBD (Recommended: Firebase / AWS Amplify)  |
| **Base Currency** | User-selectable (e.g. SEK, EUR, USD)       |

---

## 5. Future Improvements (Phase 2)

Planned or optional features for later development:

- 💱 **Currency & Exchange Rates:** Real-time API integration
- 👥 **Sharing & Collaboration:** Multi-user projects
- 🧭 **Project Phases:** Divide projects into time or location-based stages
- 🌐 **Community Contributions:** Users can suggest checklist items and improvements
- 🔔 **Reminders:** Smart notifications for renewals or critical tasks

---

© 2025 Ocean Ready Project
