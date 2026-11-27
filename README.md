# Digital House Tax Collection Prototype — Glassmorphism UI/UX

**Course:** Community Project / Societal Project (`1BCP308`)  
**Topic:** House Tax Collection Through Digital Media (Sl. No. 21)  
**Mapped SDGs:** SDG 9 (Industry, Innovation & Infrastructure), SDG 11 (Sustainable Cities & Communities), SDG 16 (Peace, Justice & Strong Institutions)  
**Mapped POs:** PO2, PO3, PO4, PO5, PO10, PO11  
**Technology Stack:** 100% Pure HTML5 & CSS3 (Zero JavaScript Required)

---

## 🌟 Executive Summary
**E-Tax Connect** is a civic tech prototype designed to eliminate long physical queues, manual paper register lookups, and corruption risks in local municipal and Gram Panchayat tax collections. Citizens can look up their property tax dues, review an itemized breakdown with early-bird rebate incentives, trigger an instant UPI BharatQR payment, download an official digital receipt, and submit 1-click usability feedback in **under 60 seconds**.

Built strictly using **pure HTML and CSS**, the entire interactive state machine (tab switching, screen progression, modal overlays, bilingual language toggle, feedback capture, and demo simulation) is powered by CSS `:checked` pseudo-classes and sibling combinators, ensuring high performance, zero external framework dependencies, and full accessibility.

---

## 🚀 How to Run
No build tools, Node.js, or server installation is needed:
1. Double-click or open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Alternatively, serve via any static web server:
   ```bash
   python -m http.server 8080
   ```
   and navigate to `http://localhost:8080`.

---

## 🖥️ Screen-by-Screen Architecture

### 1. Screen 1: Citizen Lookup & Quick Access (Landing View)
* **Top Navigation Bar:**
  * Civic emblem & official portal title: *"E-Tax Connect — Digital House Tax Portal"*.
  * Bilingual toggle (`English | ಕನ್ನಡ`) with real-time translation.
  * Direct *"Track Receipt"* access button.
  * Interactive project stepper indicator (1. Lookup → 2. Assessment → 3. UPI Payment → 4. E-Receipt).
* **Hero Section & Glass Card (`480px` max-width):**
  * Segmented radio tab toggle: `[ Property ID (PID) ]` and `[ Mobile Number ]`.
  * Frosted dark-glass input pre-filled with `PID-2026-8841`.
  * Glowing Emerald-Teal CTA: `Fetch Tax Details →` (advances to Screen 2).
* **Trust Badges:**
  * `🔒 256-Bit SSL Encrypted` | `⚡ Instant UPI Receipt` | `🏛️ Official Civic Database Sync`.

### 2. Screen 2: Property Summary & Tax Breakdown (Dashboard View)
* **Asymmetric 2-Column Glass Grid (60% / 40%):**
  * **Left Card (Property & Owner Profile):**
    * Status pill: `● Pending for FY 2026–27` (Amber glow).
    * Owner: **Smt. Rajeshwari S. Gowda**.
    * PID: **PID-2026-8841**.
    * Ward: **Ward No. 14 — Kuvempu Nagar**.
    * Area & Usage: **1,200 sq. ft. (RCC Structure)** | **Residential (Self-Occupied)**.
    * Compliance Banner: *🎉 5% Early Bird Incentive Applied (-₹ 120.00).*
  * **Right Card (Itemized Tax Demand Breakdown):**
    * Base Property Tax: `₹ 2,400.00`
    * Solid Waste Management Cess: `₹ 300.00` (SDG 11 Clean City)
    * Early Bird Rebate (5%): `- ₹ 120.00` (Mint savings badge)
    * Total Payable Box: Highlighted glowing inner glass showing **`₹ 2,580.00`**.
    * Primary CTA: `Proceed to Pay ₹ 2,580 →` (triggers Screen 3 Modal).

### 3. Screen 3: Unified Digital Payment Modal (Overlay View)
* **Frosted Modal Overlay:**
  * Dims Screen 2 with a `14px` backdrop blur overlay.
  * Header: Amount **₹ 2,580.00** + Session Timer **⏱ 04:59**.
  * Method Switcher: `[ Scan UPI QR ]` | `[ Enter UPI ID ]` | `[ Net Banking ]`.
  * Active BharatQR UPI container with vector QR graphic, payee information, and supported app badges (GPay, PhonePe, Paytm, BHIM).
  * **Presentation Simulation Button:** `⚡ Simulate Payment Success (Demo Flow) →` for instant live evaluations.

### 4. Screen 4: Instant Digital Receipt & Feedback Capture (Confirmation View)
* **Success Presentation Card:**
  * Animated pulsing emerald ring with glowing checkmark icon.
  * Official E-Receipt preview:
    * Receipt No: `RCT-992041` | Date: `27-Nov-2026, 08:15 PM`.
    * Unique transaction hash: `SHA256: 8a7f9c2d1b4e60a3f890e29cb74102ff94a`.
    * High-density digital verification QR stamp.
  * Action Buttons:
    * `⬇ Download PDF Receipt` (supports native print styling via `@media print`).
    * `💬 Send via WhatsApp` (toggles instant confirmation toast).
  * **1-Click Usability Feedback Strip:**
    * 3 interactive sentiment buttons: `😊 Very Easy (< 1 min)` | `😐 Okay` | `😟 Difficult`.
    * Selectable feedback logs data to project impact indicators (98.6% convenience score).
  * `↺ Restart Prototype Demo` button to loop back to Screen 1.

---

## 🎨 Glassmorphism Visual Design System

| Element | Specification | CSS Value |
| :--- | :--- | :--- |
| **Canvas Background** | Slate-Navy Mesh Gradient + Radial Orbs | `#0A0F1D` to `#1E293B` |
| **Ambient Glow Orbs** | Civic Teal & Royal Indigo blur spheres | `#0D9488` (`blur(80px)`), `#4F46E5` (`blur(80px)`) |
| **Primary Glass** | Translucent white card fill | `rgba(255, 255, 255, 0.08)` to `0.12` |
| **Elevated Glass** | Modals & highlighted boxes | `rgba(255, 255, 255, 0.16)` |
| **Backdrop Filter** | Frosted surface diffusion | `backdrop-filter: blur(22px)` |
| **Glass Borders** | 1px specular highlight border | `1px solid rgba(255, 255, 255, 0.16)` |
| **Action CTA** | Vibrant Emerald-Teal gradient | `linear-gradient(135deg, #10B981, #059669)` |
| **Status Badges** | Pending / Rebate applied | Gold `#FCD34D` & Mint `#6EE7B7` |
| **Typography** | Clean geometric sans-serif | `Plus Jakarta Sans`, `Noto Sans Kannada` |

---

## 📐 VTU Curriculum & Evaluation Mapping

### 1. Course Outcomes (COs)
* **CO2 (Problem Analysis):** Diagnoses systemic delays in municipal tax counters (queues exceeding 1–2 hours) and replaces manual paper search with indexed PID/Mobile search.
* **CO3 (Solution Design):** Crafts an intuitive, citizen-centric UI/UX suitable for rural and urban taxpayers with minimal digital literacy.
* **CO4 (Conduct & Sustainability):** Implements 100% paperless receipts, saving paper and eliminating administrative printing expenditure.
* **CO5 (Modern Tools):** Uses modern CSS specifications (flexbox, grid, glassmorphism, responsive media queries, CSS variables).

### 2. Sustainable Development Goals (SDGs)
* **SDG 9: Industry, Innovation & Infrastructure:** Establishes resilient local Digital Public Infrastructure (DPI) leveraging UPI.
* **SDG 11: Sustainable Cities & Communities:** Incentivizes timely civic tax collection and transparently bills Solid Waste Management cess for cleaner neighborhoods.
* **SDG 16: Peace, Justice & Strong Institutions:** Transparent digital record generation eliminates cash leakage and informal graft.

---

## 📁 Repository Structure
```
house-tax-123/
│
├── index.html        # Complete semantic HTML5 structure for all 4 screens & modals
├── style.css         # Glassmorphism design system, layout, animations & state machine
└── README.md         # Comprehensive project documentation & VTU mapping
```
