# Plan: Nota Per Bab — Organizational Management Dashboard

## Overview

Tambah ciri **Nota Per Bab** pada Syllabus Tracker sedia ada.
Setiap kad bab akan mempunyai butang "📝 Nota" yang apabila diklik, membuka panel inline (expand/collapse) di bawah kad tersebut. Pengguna boleh taip, simpan, dan padam nota untuk mana-mana bab. Nota disimpan dalam `localStorage` supaya kekal walaupun browser ditutup.

Reka bentuk mengikut corak sedia ada: card-based, Tailwind CSS, vanilla JS, `localStorage`.

---

## Sub-Task 1: Kemaskini Struktur Data Topik

**Intent**
Tambah medan `notes` (string) pada setiap objek topik supaya nota boleh disimpan bersama data topik yang sedia ada.

**Expected Outcomes**
- `DEFAULT_TOPICS` mempunyai medan `notes: ''` pada setiap objek
- Fungsi `loadData()` mengendalikan data lama (tanpa medan `notes`) dengan menetapkan nilai kosong secara lalai
- Tiada data sedia ada yang hilang apabila data lama dimuatkan

**Todo List**
- [ ] Tambah `notes: ''` pada setiap objek dalam `DEFAULT_TOPICS`
- [ ] Dalam `loadData()`, pastikan setiap topik yang dimuatkan dari `localStorage` mempunyai medan `notes` (backward compatibility)

**Relevant Context**
- `DEFAULT_TOPICS` — baris 218–231 dalam `index.html`
- `loadData()` — baris 244–254 dalam `index.html`
- `localStorage` key: `om_topics`

**Status:** [x] done

---

## Sub-Task 2: Tambah UI Panel Nota pada Setiap Kad Bab

**Intent**
Kemaskini fungsi `renderTopics()` untuk menambah butang "📝 Nota" dan panel nota inline (tersembunyi secara lalai) pada setiap kad bab.

**Expected Outcomes**
- Setiap kad bab mempunyai butang "📝 Nota" di bahagian bawah kad
- Klik butang → panel nota expand di bawah kad dengan `<textarea>` untuk input
- Jika nota sudah ada, teks nota dipaparkan dalam textarea semasa panel dibuka
- Panel boleh ditutup semula dengan butang yang sama atau butang "Tutup"
- Hanya satu panel nota terbuka pada satu masa (klik bab lain tutup yang sebelumnya)

**Expected UI structure per card**
```
[ Bab X ]  [ Status Badge ]
Tajuk Bab
Deskripsi bab
[ Belum ] [ Proses ] [ ✓ Selesai ]   [ 📝 Nota ]
── panel expand (hidden by default) ──────────────
  [ textarea: taip nota di sini... ]
  [ Simpan Nota ]  [ Tutup ]
──────────────────────────────────────────────────
```

**Todo List**
- [ ] Dalam `renderTopics()`, tambah butang "📝 Nota" pada bahagian action buttons setiap kad
- [ ] Tambah `div` panel nota (hidden) selepas bahagian butang status dalam setiap kad
- [ ] Panel nota mengandungi: `<textarea>`, butang "Simpan Nota", butang "Tutup"
- [ ] Tambah fungsi `toggleNota(id)` — toggle visibility panel nota untuk bab berkenaan, tutup panel lain
- [ ] Pastikan textarea diisi dengan nilai `notes` semasa apabila panel dibuka

**Relevant Context**
- `renderTopics()` — baris 349–396 dalam `index.html`
- `STATUS_CONFIG` — baris 343–347 dalam `index.html`
- Guna kelas Tailwind sedia ada: `hidden`, `fade-in`, `rounded-xl`, `border`, `bg-gray-50`

**Status:** [x] done

---

## Sub-Task 3: Fungsi Simpan dan Padam Nota

**Intent**
Tambah fungsi JavaScript untuk menyimpan nota ke `localStorage` dan membersihkan nota jika pengguna mengosongkan textarea.

**Expected Outcomes**
- Fungsi `saveNota(id)` membaca nilai textarea dan menyimpan ke `topics[id].notes`
- `saveTopics()` dipanggil selepas simpan untuk persist ke `localStorage`
- Jika textarea kosong dan butang simpan diklik, medan `notes` dijadikan `''`
- Paparan kecil "✅ Tersimpan" muncul sebentar (1–2 saat) selepas simpan berjaya
- Butang "📝 Nota" pada kad menunjukkan indikator kecil (contoh: titik biru) jika nota sudah ada

**Todo List**
- [ ] Tambah fungsi `saveNota(id)` yang ambil nilai textarea dan simpan ke objek topik
- [ ] Panggil `saveTopics()` dalam `saveNota(id)`
- [ ] Tunjukkan feedback ringkas "✅ Tersimpan" selepas simpan (padam selepas 1.5 saat)
- [ ] Kemaskini butang "📝 Nota" — tunjuk dot indicator jika `topic.notes` tidak kosong (dalam `renderTopics()`)

**Relevant Context**
- `saveTopics()` — baris 256 dalam `index.html`
- `setStatus(id, status)` sebagai contoh corak fungsi update + save + render

**Status:** [x] done

---

## Nota Teknikal

- Semua perubahan dalam satu fail: `organizational-dashboard/index.html`
- Tiada library tambahan diperlukan — guna vanilla JS dan Tailwind CSS sedia ada
- `localStorage` key `om_topics` digunakan semula — struktur data dikembangkan, bukan diganti
- Backward compatible: data lama (tanpa `notes`) tetap berfungsi
