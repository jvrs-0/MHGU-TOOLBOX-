# 🐉 MHGU Toolbox

**Save Editor · Database · Pindah Data** untuk **Monster Hunter Generations Ultimate (MHGU, Switch)** dan **Monster Hunter XX (MHXX, 3DS / Switch)**.

Semua fitur ada dalam **satu file HTML**. Tidak perlu install apa pun dan tidak perlu internet setelah file dibuka. File save **tidak pernah diunggah ke mana pun**, semua diproses langsung di browser.

> **Versi:** v1.0 Beta  ·  **Dibuat oleh:** Jvrs._

---

## ⚠️ Peringatan

- **Selalu backup save sebelum mengedit.** Tool ini belum diuji menyeluruh dan bisa merusak save.
- Di Switch, salin hasil edit juga sebagai `system_backup`. **Jangan ubah nama file.**
- Pastikan equipment yang sedang dipakai hanya berasal dari kotak 1–8, atau game bisa crash.

---

## ✨ Fitur

Toolbox ini punya 4 tab utama: **Save Editor**, **Database**, **Catatan**, dan **Pindah Data**.

### 🛠️ Save Editor

#### Data Hunter
- Ubah nama hunter, HR Points, Zenny (maks 99.999.999, ada tombol **Zenny maksimal**), dan Play Time.
- Ubah poin desa: Academy, Bherna, Kokoto, Pokke, dan Yukumo Points.
- Hunter Rank ditampilkan (hanya baca).

#### Penampilan Hunter
- Ubah suara, mata, baju, rambut, wajah, dan semua warna karakter.

#### Item Box
- Cari item berdasarkan nama atau ID, lalu tambah atau ubah jumlahnya (0–99).
- Tombol cepat: **Semua jadi 99**, **Hapus duplikat**, **Kosongkan Item Box**.
- Filter tabel item.
- Ekspor dan impor Item Box (`.itemXX`).

#### Equipment Box
- Tambah senjata/armor baru ke slot kosong pertama.
- Pilih jenis, nama, dan level (1–32).
- **Transmogrify** untuk armor.
- Pasang hingga 3 dekorasi (Deco 1–3).
- Filter berdasarkan jenis dan cari nama, dengan navigasi per halaman.
- Ekspor dan impor Equipment Box (`.eqpboXX`, hanya slot 801–2000).

#### Palico
- Ubah nama, level (1–99), EXP, Forte, Target, Enthusiasm, dan salam (greeting).
- Ubah pemberi nama dan pemilik sebelumnya.
- Ubah desain (nilai mentah) dan warna RGBA (8 digit hex).
- Edit aksi dan skill yang terpasang.
- Edit 16 aksi dan 12 skill yang sudah dipelajari.
- Ekspor dan impor palico per slot (`.catzx`, 324 byte).

#### Palico Equipment
- Tambah atau ganti Palico Weapon, Palico Helmet, dan Palico Armor.
- Transmogrify untuk helmet dan armor.

#### Guild Card
- Ubah Guild Card ID (16 digit hex) dan play time.
- Ubah jumlah quest selesai.
- Ubah statistik pemakaian senjata (Village, Hub, Arena).
- Ubah rekor monster: kill, capture, ukuran terkecil, dan ukuran terbesar.
- Ubah data Arena (Grudge Match).

#### Shoutouts
- Edit 48 shoutout manual dan 27 shoutout otomatis (maks 60 byte per teks).

#### Convert 3DS ↔ Switch
- Deteksi otomatis platform save.
- Konversi save **3DS → Switch** dan **Switch → 3DS**.
- Konversi **MHXX Switch → MHGU** *(eksperimental)*.

#### Lainnya
- Unduh backup file asli sebelum mengedit.
- Indikator **"Ada perubahan yang belum diunduh"**.
- Tombol **Reset semua perubahan** untuk membatalkan semua edit.

### 📖 Database

Database lengkap MHGU yang **bisa dipakai tanpa file save**:

| Kategori | Isi |
|---|---|
| Monsters | Large, Small, Deviant |
| Weapons | Semua 14 jenis senjata, termasuk sharpness dan ammo |
| Armor | Low Rank, High Rank, G Rank |
| Quests | Village, Guild, Arena, Permit, Event |
| Items | Info item, combining, usage, drop monster, quest, lokasi |
| Combining | Daftar resep kombinasi |
| Locations | Daftar lokasi |
| Decorations | Dekorasi beserta skill-nya |
| Skills | Skill tree |
| Palico | Weapons, Helmets, Armor |
| Meowcenaries | Lokasi Meowcenaries |

- Fitur pencarian di tiap kategori.
- Jika save sudah dimuat, halaman item, senjata, dan armor punya **tombol tambah langsung ke Item Box / Equipment Box**.

### 🔄 Pindah Data

Salin data dari **save A (sumber)** ke **save B (tujuan)**. Mendukung MHXX 3DS / Switch dan MHGU Switch.

- **Profil hunter:** data hunter, penampilan, dan Guild Card (bisa ikut menyalin Guild Card ID).
- **Palico** dan **Palico Equipment**.
- **Item Box** dan **Equipment Box**.
- Preset cepat: **Semua**, **Profil saja**, atau **Barang saja**.
- Dua mode:
  - **Gabung** (aman): hanya mengisi slot kosong / menambah jumlah, tidak menghapus apa pun di save B.
  - **Timpa:** mengganti seluruh isi milik save B.
- Tombol unduh backup save B asli.

### 📝 Catatan

Berisi penjelasan dan batasan tiap menu, riwayat versi, serta sumber dan kredit.

### 🌐 Lainnya

- Pilihan bahasa **Indonesia** atau **Inggris** (tersimpan otomatis di browser).
- Tampilan bertema Monster Hunter, mendukung mode terang dan gelap.
- Responsif, nyaman dipakai di HP maupun desktop.

---

## 🚀 Cara Pakai

1. Ekstrak save MHXX/MHGU dari konsol dengan save manager (**Checkpoint** / **JKSM**).
2. Buka `index.html` di browser, lalu pilih file `system`.
3. Ketuk **Unduh backup file asli** dan simpan baik-baik.
4. Edit Data Hunter, Item Box, Equipment Box, atau menu lain sesuai kebutuhan.
5. Ketuk **Simpan & unduh file**.
6. Impor kembali file hasil edit ke konsol dengan save manager.

### Menjalankan secara online (GitHub Pages)

1. Upload file HTML ke repository ini dengan nama `index.html`.
2. Buka **Settings → Pages**.
3. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu sebentar, lalu buka `https://<username>.github.io/<nama-repo>/`.

Atau cukup unduh file `index.html` dan buka langsung di browser.

---

## 🐞 Bug & Batasan yang Diketahui

- Nama equipment Hunter (Equipment Box) dan equipment Palico bisa **tampil berkedip (blink)** di daftar. Ini hanya masalah tampilan. Cek lagi nama dan jenis equipment sebelum menyimpan.
- **Talisman** dan **Kinsect** belum bisa diedit.
- Daftar nama item dan equipment mengikuti data **MHXX**, sedangkan tab Database memakai data **MHGU**. Entri khusus MHGU yang tidak ada di MHXX tidak bisa ditambahkan lewat tombol tambah.
- Konversi MHXX Switch → MHGU masih eksperimental.
- Memindah data dari save MHGU ke save MHXX bisa membuat save tujuan error.
- Waktu dan grade Arena ditulis apa adanya dan tidak dihitung otomatis.

---

## 📜 Riwayat Versi

- **Pembaruan terbaru:** tab Pindah Data, keterangan bug nama equipment berkedip, panduan singkat menyebut MHXX/MHGU.
- **v1.0 Beta:** tampilan bertema Monster Hunter, halaman Catatan, pilihan bahasa Indonesia/Inggris, tab Database dengan tombol tambah ke Item Box dan Equipment Box, edit aksi dan skill palico yang sudah dipelajari.
- **Tahap 3:** Palico dan Palico Equipment, Guild Card, Shoutouts, serta impor/ekspor Item Box, Equipment Box, dan palico.
- **Tahap 1 & 2:** editor dasar (Data Hunter, Penampilan Hunter, Item Box, Equipment Box, Convert 3DS ↔ Switch).

---

## 🙏 Sumber & Kredit

- **[MHXXSwitchSaveEditor](https://github.com/Dawnshifter/MHXXSwitchSaveEditor)** oleh Dawnshifter (berdasarkan karya Ukee di GBATemp dan MHXXSaveEditor oleh mineminemine): format save, offset, dan seluruh daftar nama item/equipment. Port web ini mengikuti logika kode C# aslinya (**GPL-3.0**).
- **[MHGU Database](https://github.com/gatheringhallstudios/MHGenDatabase)** (dahulu MHGen Database) oleh Gathering Hall Studios / DavianCorp (**MIT**): seluruh data dan ikon pada tab Database.
- Struktur save: Seth VanHeulen. Dasar editor: APM's MHX/MHGen Save Editor.

Gambar, ikon, dan nama dalam game adalah milik **Capcom**. Proyek ini tidak berafiliasi dengan Capcom.

---

## 📄 Lisensi

Copyright © 2026 Jvrs._

Proyek ini dirilis di bawah lisensi **[GNU GPL v3.0](LICENSE)**, karena merupakan port dari MHXXSwitchSaveEditor yang juga berlisensi GPL-3.0.

Artinya, kamu **boleh** memakai, menyalin, mengubah, dan membagikan ulang toolbox ini, termasuk versi modifikasinya, **dengan syarat**:
- tetap memakai lisensi GPL-3.0,
- mencantumkan kredit dan pemberitahuan lisensi, dan
- membagikan kode sumbernya (untuk file HTML ini, kodenya sudah otomatis terbuka).

Data dan ikon tab Database berasal dari MHGU Database dengan lisensi **MIT**. Rincian lisensi pihak ketiga ada di **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**.
