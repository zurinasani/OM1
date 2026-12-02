# Plan: Overview Tab Redesign — Pilihan A (Hero Banner + Circular Progress)

## Overview

Reka bentuk semula tab **Overview** dalam dashboard dengan visual yang lebih menarik:
- **Hero Banner** dengan gradient biru → ungu, nama kursus besar, dan progress ring
- **Circular Progress Ring** menggunakan SVG, menggantikan progress bar lurus
- **Stat Cards** berwarna dengan icon besar
- **Maklumat Subjek** dan **Tarikh Penting** dikekalkan fungsinya, diperindah visual sahaja

Semua logik JavaScript (`renderInfo`, `renderProgress`, `renderDates`, `saveInfo`) **tidak berubah** — hanya HTML dan CSS yang dikemaskini.

Skop: Tab Overview dalam `organizational-dashboard/index.html` sahaja.

---

## Sub-Task 1: Bina Hero Banner dengan Gradient

**Intent**
Gantikan header biasa dengan hero banner bergradient biru (#3b82f6) ke ungu (#8b5cf6) yang memaparkan identiti kursus dengan jelas dan visual yang kuat.

**Expected Outcomes**
- Banner penuh lebar dengan gradient biru → ungu
- Papar: emoji 🎓, nama kursus (besar, putih), kod subjek, nama pensyarah, semester dan sesi
- Butang "✏️ Edit" kekal ada dalam banner untuk kemaskini maklumat
- Semua `id` elemen (`view-code`, `view-name`, `view-lecturer`, dll.) dikekalkan supaya JavaScript berfungsi

**Todo List**
- [ ] Gantikan `div` "Maklumat Subjek" sedia ada dengan hero banner bergradient
- [ ] Susun layout: kiri = ikon + teks kursus, kanan = butang Edit
- [ ] Pastikan semua `id` view (`view-code`, `view-name`, `view-lecturer`, `view-semester`, `view-session`) dan form edit dikekalkan
- [ ] Tambah CSS gradient `background: linear-gradient(135deg, #3b82f6, #8b5cf6)` dalam `<style>`

**Relevant Context**
- HTML sedia ada: baris 55–114 dalam `index.html` (Info Kad)
- JS: `renderInfo()` dan `toggleEditInfo()` membaca/tulis ke `id` elemen yang sama — mesti dikekalkan
- Gunakan teks putih (`text-white`) di atas gradient

**Status:** [x] done

---

## Sub-Task 2: Tambah Circular Progress Ring (SVG)

**Intent**
Gantikan progress bar lurus dengan **circular ring SVG** yang lebih visual dan menarik — nombor peratusan dipapar di tengah ring.

**Expected Outcomes**
- Ring bulat SVG dengan warna putih/transparen (track) dan warna biru/hijau (fill berdasarkan progress)
- Peratusan dipapar di tengah ring (teks besar, bold)
- Ring diletakkan dalam bahagian hero banner atau terus bawahnya
- `renderProgress()` dikemaskini untuk mengawal `stroke-dashoffset` pada SVG (bukannya `width` progress bar)

**Todo List**
- [ ] Tambah SVG circular ring dalam HTML (dua `<circle>`: satu track, satu progress)
- [ ] Gunakan `stroke-dasharray` dan `stroke-dashoffset` untuk animasi ring
- [ ] Kemaskini `renderProgress()` dalam JavaScript: gantikan logik `progress-bar` dengan logik `stroke-dashoffset`
- [ ] Kekalkan elemen `progress-text` dan `header-progress` untuk bacaan peratusan
- [ ] Tambah CSS transition untuk animasi ring yang lancar

**Relevant Context**
- `renderProgress()` — cari fungsi ini dalam `index.html`
- SVG circumference formula: `2 × π × r` (guna r=40 → circumference ≈ 251)
- `stroke-dashoffset = circumference × (1 - pct/100)`
- Elemen `id="progress-bar"` boleh digantikan dengan `id="progress-ring-fill"`

**Status:** [x] done

---

## Sub-Task 3: Kemaskini Stat Cards dengan Warna

**Intent**
Perindah 3 kad statistik (Jumlah Topik, Selesai, Dalam Proses) dengan warna yang lebih vibrant, icon lebih besar, dan layout yang lebih menonjol.

**Expected Outcomes**
- 3 kad dengan warna latar masing-masing: biru (Jumlah), hijau (Selesai), oren (Dalam Proses)
- Icon emoji besar di bahagian atas setiap kad
- Nombor statistik lebih besar dan bold
- Kad mempunyai shadow halus untuk kedalaman visual
- Semua `id` statistik (`stat-total`, `stat-done`, `stat-inprogress`) dikekalkan

**Todo List**
- [ ] Kemaskini HTML 3 stat cards dalam bahagian progress
- [ ] Tambah icon emoji besar (📚, ✅, 🔄) pada setiap kad
- [ ] Gunakan warna gradient atau warna solid yang lebih vibrant
- [ ] Tambah `shadow-sm` atau `shadow-md` pada setiap kad
- [ ] Pastikan `id` elemen statistik dikekalkan

**Relevant Context**
- HTML sedia ada: bahagian progress cards dalam `index.html`
- `id` yang mesti dikekalkan: `stat-total`, `stat-done`, `stat-inprogress`

**Status:** [x] done

---

## Sub-Task 4: Perindah Tarikh Penting

**Intent**
Kemaskini visual bahagian Tarikh Penting — reka bentuk kad event yang lebih menarik dengan warna mengikut jenis event.

**Expected Outcomes**
- Setiap event card mempunyai warna left-border mengikut jenis (exam=merah, assignment=biru, quiz=ungu, dll.)
- Icon dan label jenis event lebih menonjol
- Countdown hari dipapar dalam badge berwarna
- Semua fungsi `renderDates()`, `addDate()`, `saveDate()`, `deleteDate()` kekal berfungsi

**Todo List**
- [ ] Dalam `renderDates()`, kemaskini HTML template event card
- [ ] Tambah warna border-left mengikut jenis event
- [ ] Tambah badge countdown "X hari lagi" / "Hari ini!" / "Sudah lepas"
- [ ] Pastikan butang delete dan form tambah masih berfungsi

**Relevant Context**
- `renderDates()` — cari fungsi ini dalam `index.html`
- `EVENT_ICONS` — objek yang sudah ada untuk icon per jenis
- Warna per jenis: exam=red, assignment=blue, quiz=purple, presentation=green, other=gray

**Status:** [x] done

---

## Nota Teknikal

- Semua perubahan dalam satu fail: `organizational-dashboard/index.html`
- Tiada library tambahan — vanilla JS, Tailwind CSS, dan SVG native
- Semua `id` elemen JavaScript dikekalkan — tiada perubahan pada logik data
- Laksanakan sub-task mengikut urutan (1→2→3→4) kerana sub-task 2 mengubah `renderProgress()`
