# Plan: Nota Bab 1 dalam Dashboard — Format Berstruktur dari PDF

## Overview

Gantikan panel nota textarea (tulis bebas) untuk **Bab 1** dalam Syllabus Tracker dengan **nota berstruktur read-only** yang kandungannya diambil terus dari fail `nota/DPB50213_TOPIC 1.pdf`.

Nota akan dipaparkan dalam format kemas (heading subtopik + bullet points) apabila pengguna klik butang "📖 Nota" pada kad Bab 1. Panel expand/collapse sedia ada dikekalkan — hanya kandungan dan logik dalam panel yang berubah.

Skop: **Bab 1 sahaja** menggunakan data PDF yang sudah ada. Bab lain kekal dengan textarea sedia ada.

---

## Sub-Task 1: Kemaskini Data Bab 1 dalam DEFAULT_TOPICS

**Intent**
Betulkan tajuk dan deskripsi Bab 1 supaya sepadan dengan kandungan sebenar PDF — kursus DPB50213 Topic 1 adalah tentang "Managers and Decision-Making", bukan "Pengenalan kepada Organizational Management".

**Expected Outcomes**
- `DEFAULT_TOPICS[0]` mempunyai `title` dan `desc` yang betul mengikut PDF
- Tiada perubahan pada bab lain
- Perubahan nampak serta-merta pada kad Bab 1 dalam syllabus tracker (untuk data baru; data localStorage lama perlu dikosongkan atau dikemaskini secara manual)

**Todo List**
- [ ] Dalam `DEFAULT_TOPICS`, kemaskini objek `id: 1`:
  - `title` → `"Managers and Decision-Making"`
  - `desc` → `"Konsep membuat keputusan, jenis keputusan, syarat, proses, dan teknik kumpulan"`
- [ ] Pastikan `chapter` kekal `"Bab 1"` dan `id` kekal `1`

**Relevant Context**
- `DEFAULT_TOPICS` — baris 218–231 dalam `index.html`
- Tajuk sebenar dari PDF: *"MANAGERS AND DECISION-MAKING — DPB50213 TOPIC 1"*
- Ini hanya ubah nilai string; tiada perubahan logik diperlukan

**Status:** [x] done

---

## Sub-Task 2: Tambah Data Nota Berstruktur untuk Bab 1

**Intent**
Cipta objek data JavaScript yang mengandungi kesemua nota berstruktur dari PDF — dibahagikan mengikut subtopik dengan poin-poin utama. Data ini akan digunakan oleh panel nota Bab 1.

**Expected Outcomes**
- Satu objek `NOTA_KULIAH` (atau `const`) yang mengandungi nota untuk `id: 1`
- Struktur: array subtopik, setiap subtopik ada `heading` dan `points` (array string)
- Data ini lengkap merangkumi 6 bahagian utama dari PDF:
  1. Definisi Decision-Making dalam Organisasi
  2. Jenis-Jenis Keputusan (Structured vs Unstructured)
  3. Syarat Membuat Keputusan (Certainty, Risk, Uncertainty)
  4. Proses Membuat Keputusan (5 langkah)
  5. Teknik Keputusan Berkumpulan (Brainstorming, NGT, Delphi, Electronic Meeting)
  6. Kelebihan & Kelemahan Keputusan Berkumpulan

**Todo List**
- [ ] Cipta `const NOTA_KULIAH = { 1: [ ... ] }` dalam blok `<script>` — selepas `DEFAULT_TOPICS`
- [ ] Isi subtopik 1: Definisi Decision-Making (3–4 poin utama dari PDF)
- [ ] Isi subtopik 2: Jenis Keputusan — Structured/Programmed vs Unstructured/Non-Programmed (poin perbandingan)
- [ ] Isi subtopik 3: Syarat Membuat Keputusan — Certainty, Risk, Uncertainty (definisi + contoh)
- [ ] Isi subtopik 4: Proses Membuat Keputusan — 5 langkah (Identify → Form → Analyze → Select → Implement)
- [ ] Isi subtopik 5: Teknik Kumpulan — Brainstorming, NGT, Delphi, Electronic Meeting (karakteristik ringkas)
- [ ] Isi subtopik 6: Kelebihan & Kelemahan Keputusan Berkumpulan

**Relevant Context**
- Sumber data: `nota/DPB50213_TOPIC 1.pdf` (sudah dibaca sepenuhnya)
- Letakkan `const NOTA_KULIAH` selepas baris 231 dalam `index.html` (selepas `DEFAULT_TOPICS`)
- Format contoh:
  ```js
  const NOTA_KULIAH = {
    1: [
      { heading: "Definisi Decision-Making", points: ["...", "..."] },
      { heading: "Jenis Keputusan", points: ["...", "..."] },
    ]
  };
  ```

**Status:** [x] done

---

## Sub-Task 3: Tukar Panel Nota Bab 1 — Dari Textarea ke Paparan Berstruktur

**Intent**
Ubah logik `renderTopics()` supaya Bab 1 memaparkan nota berstruktur dari `NOTA_KULIAH` dalam panel expand, manakala bab lain kekal dengan textarea sedia ada.

**Expected Outcomes**
- Butang "📝 Nota" pada Bab 1 menukar label kepada "📖 Nota Kuliah"
- Panel Bab 1 apabila dibuka papar:
  - Heading subtopik (bold/biru)
  - Bullet points di bawah setiap heading
  - Butang "Tutup" sahaja (tiada butang "Simpan Nota" kerana read-only)
- Bab 2–12 kekal dengan panel textarea dan butang Simpan sedia ada
- `toggleNota(id)` kekal berfungsi tanpa perubahan (panel buka/tutup sama)
- `saveNota(id)` tidak dipanggil untuk Bab 1

**Expected UI untuk panel Bab 1:**
```
[ Bab 1 ]  [ Status Badge ]
Managers and Decision-Making
Konsep membuat keputusan, jenis keputusan...
[ Belum ] [ Proses ] [ ✓ Selesai ]   [ 📖 Nota Kuliah ]
── panel expand ──────────────────────────────────────
  📌 Definisi Decision-Making
  • Proses mengenal pasti masalah, membangunkan alternatif...
  • Melibatkan proses individu dan berkumpulan...

  📌 Jenis Keputusan
  • Structured: rutin, berulang, ada SOP...
  • Unstructured: unik, kompleks, tiada penyelesaian tetap...
  ...
  [ Tutup ]
──────────────────────────────────────────────────────
```

**Todo List**
- [ ] Dalam `renderTopics()`, tambah semakan `const hasStructuredNota = NOTA_KULIAH[topic.id]`
- [ ] Jika `hasStructuredNota`, tukar label butang nota kepada "📖 Nota Kuliah" dan tandakan tiada dot indicator (kandungan sentiasa ada)
- [ ] Dalam HTML panel nota, buat dua versi menggunakan ternary/conditional:
  - Jika `NOTA_KULIAH[topic.id]` wujud → render HTML nota berstruktur (loop subtopik + poin)
  - Jika tidak → render textarea biasa (kod sedia ada)
- [ ] Format nota berstruktur: `<div>` dengan heading `<p class="font-semibold ...">` dan `<ul>` dengan `<li>` untuk setiap poin
- [ ] Pastikan butang "Tutup" kekal ada; buang butang "Simpan Nota" untuk Bab 1
- [ ] Kemaskini `toggleNota()` — buang baris `focus()` pada textarea jika panel adalah nota berstruktur (tiada textarea untuk difocus)

**Relevant Context**
- `renderTopics()` — baris 352–423 dalam `index.html`
- `toggleNota(id)` — baris 425–436 dalam `index.html`
- `saveNota(id)` — baris 438–457 dalam `index.html` — tidak perlu diubah
- Gunakan Tailwind sedia ada: `font-semibold`, `text-blue-700`, `text-sm`, `list-disc`, `pl-4`, `space-y-1`

**Status:** [x] done

---

## Nota Teknikal

- Semua perubahan dalam satu fail: `organizational-dashboard/index.html`
- Tiada library tambahan — vanilla JS dan Tailwind CSS sedia ada
- Bab 2–12 tidak terjejas — panel textarea mereka kekal berfungsi
- `localStorage` tidak diubah — `notes` field untuk Bab 1 kekal ada tapi tidak digunakan oleh panel berstruktur
- Data nota dari `NOTA_KULIAH` adalah hardcoded (static) — tidak disimpan ke localStorage kerana kandungannya tetap dari PDF
