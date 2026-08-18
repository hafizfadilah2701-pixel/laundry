# Laundry Website Plan

## Overview

Build a modern, single-page laundry business website named **"CleanWave Laundry"** using a single `index.html` file with inline CSS and vanilla JavaScript. No frameworks or external dependencies except Google Fonts and emoji/unicode icons. The design uses a blue/white color palette with a minimalist, professional layout. All sections are reachable via smooth-scroll navigation.

**Scope:** Modify `index.html` only.  
**Non-goals:** Backend, forms that submit data, CMS, multi-page routing.

---

## Sub-Tasks

---

### Sub-Task 1 — Base Structure & Navbar

**Intent**  
Set up the full HTML skeleton, include Google Fonts, define CSS variables (colors, spacing, typography), and build a sticky top navbar with logo and navigation links that smooth-scroll to each section.

**Expected Outcomes**
- `index.html` has valid HTML5 boilerplate with `<head>` meta, viewport, Google Fonts link
- CSS custom properties defined: primary blue, white, accent, font families
- Sticky navbar visible with logo "CleanWave Laundry" and menu links: Layanan, Keunggulan, Pemesanan, Kontak
- Clicking a nav link smoothly scrolls to the target section
- Navbar collapses to a hamburger menu on mobile

**Todo List**
1. Write HTML5 boilerplate in `index.html`
2. Add `<link>` for Google Fonts (e.g. Poppins)
3. Add `<style>` block with CSS reset, custom properties, base typography
4. Build `<nav>` element with logo text and `<ul>` nav links
5. Add CSS for sticky navbar, hover states, and responsive hamburger toggle
6. Add minimal JS for hamburger menu toggle

**Relevant Context**
- File: `index.html` (currently empty)
- No existing code to preserve

**Status:** `[ ] pending`

---

### Sub-Task 2 — Hero Section

**Intent**  
Create a full-width hero banner that immediately communicates the brand, tagline, and a call-to-action button to prompt visitors to order.

**Expected Outcomes**
- Hero section fills the viewport height with a blue gradient background
- Displays headline, subheadline/tagline, and a "Pesan Sekarang" CTA button
- CTA button scrolls to the Kontak section
- Fully responsive

**Todo List**
1. Add `<section id="hero">` with headline, subheadline, and CTA `<a>` button
2. Style hero with gradient background, centered flex layout, white text
3. Style CTA button with hover animation

**Relevant Context**
- File: `index.html`
- Follows navbar in DOM order

**Status:** `[ ] pending`

---

### Sub-Task 3 — Layanan & Harga Section

**Intent**  
Display available laundry service types and their prices in a visually clear card grid so customers can quickly understand what's offered and at what cost.

**Expected Outcomes**
- Section titled "Layanan & Harga" with 4 service cards
- Each card shows: service name, price, and a short description
- Services: Cuci Kiloan (Rp 7.000/kg), Cuci Satuan (varies), Express (Rp 12.000/kg, 6 jam), Dry Clean (Rp 25.000/item)
- Card grid is responsive (2 columns on tablet, 1 on mobile)

**Todo List**
1. Add `<section id="layanan">` with section heading
2. Create 4 service `<div class="card">` elements with icon, title, price, description
3. Style card grid using CSS Grid/Flexbox with hover lift effect

**Relevant Context**
- File: `index.html`
- Follows hero section

**Status:** `[ ] pending`

---

### Sub-Task 4 — Keunggulan Section

**Intent**  
Highlight the competitive advantages of CleanWave Laundry to build trust and differentiate from competitors.

**Expected Outcomes**
- Section titled "Mengapa Pilih Kami?" with 6 feature items
- Each item has an emoji/unicode icon, title, and short description
- Features: Bersih & Higienis, Antar-Jemput Gratis, Cepat & Tepat Waktu, Harga Terjangkau, Peralatan Modern, Ramah Lingkungan
- Displayed in a 3-column grid (responsive)

**Todo List**
1. Add `<section id="keunggulan">` with heading
2. Create 6 feature `<div>` items with icon span, title, and description
3. Style with alternating or uniform card style, light blue background for the section

**Relevant Context**
- File: `index.html`
- Follows layanan section

**Status:** `[ ] pending`

---

### Sub-Task 5 — Cara Pemesanan Section

**Intent**  
Explain the ordering process step-by-step so customers know exactly what to expect and feel confident placing an order.

**Expected Outcomes**
- Section titled "Cara Pemesanan" with 4 numbered steps
- Steps: 1. Hubungi Kami → 2. Penjemputan → 3. Proses Pencucian → 4. Pengantaran
- Each step has a number badge, title, and description
- Displayed as a horizontal flow on desktop, vertical on mobile

**Todo List**
1. Add `<section id="pemesanan">` with heading
2. Create 4 step `<div>` elements with number badge, title, description
3. Style with connector line between steps on desktop

**Relevant Context**
- File: `index.html`
- Follows keunggulan section

**Status:** `[ ] pending`

---

### Sub-Task 6 — Kontak Section & Footer

**Intent**  
Provide all necessary contact information so customers can easily reach the business. Footer closes the page with copyright.

**Expected Outcomes**
- Section titled "Hubungi Kami" showing: alamat, nomor WhatsApp (with wa.me link), jam operasional
- WhatsApp button styled with green color
- Footer with copyright text "© 2024 CleanWave Laundry. All rights reserved."

**Todo List**
1. Add `<section id="kontak">` with contact info items (icon + text)
2. Add WhatsApp CTA button linking to `https://wa.me/6281234567890`
3. Add `<footer>` with copyright text
4. Style both section and footer

**Relevant Context**
- File: `index.html`
- Last content section before closing `</body>`

**Status:** `[ ] pending`
