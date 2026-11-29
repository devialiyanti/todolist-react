# TO DO LIST — Aplikasi Manajemen Kegiatan

Aplikasi web daftar kegiatan (*To Do List*) yang dibangun menggunakan **React** dan **Vite** dengan menerapkan konsep **Component-Based UI Development** untuk memenuhi Tugas Mata Kuliah Pengembangan Aplikasi Web.

## Identitas Mahasiswa
- **Nama:** Devi Aliyanti
- **NIM:** 124750029
- **Program Studi:** Teknik Informatika — UIN Sunan Gunung Djati Bandung
- **Materi:** Component-Based UI Development with React

## Fitur Utama
- **Tambah Kegiatan:** Menambahkan agenda baru lengkap dengan pilihan kategori (*Kuliah*, *Praktikum*, *Organisasi*, *Pribadi*) dan catatan tambahan.
- **Ubah Status & Progres:** Menandai kegiatan sebagai selesai atau belum selesai dengan pembaruan persentase progres secara otomatis.
- **Hapus Kegiatan:** Menghapus item kegiatan yang sudah tidak diperlukan.
- **Pencarian & Filter:** Mencari kegiatan berdasarkan kata kunci judul/kategori serta memfilter berdasarkan status (*Semua*, *Belum Selesai*, *Selesai*).
- **Tampilkan/Sembunyikan Informasi:** Mengatur visibilitas kartu ringkasan statistik dan membuka/menutup detail catatan pada setiap kegiatan.

## Penerapan Konsep React
1. **Components (6 Komponen Terpisah):**
   - `Navbar.jsx`: Navigasi utama dan tampilan identitas mahasiswa.
   - `StatsCard.jsx`: *Reusable component* untuk menampilkan ringkasan jumlah total kegiatan, belum selesai, dan selesai.
   - `TaskForm.jsx`: Formulir input kegiatan baru.
   - `FilterBar.jsx`: Kontrol pencarian, tab filter status, dan tombol visibilitas statistik.
   - `TaskItem.jsx`: *Reusable component* untuk merender setiap baris kegiatan beserta tombol aksi.
   - `Footer.jsx`: Informasi pembuat aplikasi pada bagian bawah halaman.
2. **Props:** Mengirimkan data (`studentName`, `studentNim`, `task`, `title`, `count`) serta fungsi *handler* (`onAddTask`, `onToggleStatus`, `onDeleteTask`) dari komponen induk (`App.jsx`) ke komponen anak.
3. **State (`useState`):** Mengelola data dinamis berupa daftar kegiatan (`tasks`), kata kunci pencarian (`searchQuery`), status filter (`filterStatus`), visibilitas statistik (`showStats`), serta visibilitas catatan (`showNotes`).
4. **Event Handling:** Menangani interaksi pengguna melalui `onSubmit` pada formulir, `onChange` pada input teks/dropdown, dan `onClick` pada tombol filter, ceklis status, serta hapus data.
5. **Conditional Rendering:** Menampilkan pesan ketika daftar kegiatan kosong, mengatur tampilan panel statistik, serta menampilkan catatan hanya saat tombol catatan diaktifkan.
6. **List Rendering:** Menampilkan array daftar kegiatan, kartu statistik, dan tombol filter menggunakan fungsi `.map()` dengan atribut `key` yang unik.

**Penjelasan singkat mengenai komponen React yang dibuat serta penggunaan props, state, dan event handling :**

1. Struktur Komponen React

Aplikasi TO DO LIST dibangun dengan memecah tampilan menjadi 6 komponen terpisah di dalam folder `src/components/` yang diintegrasikan oleh komponen utama `App.jsx`:

- `Navbar.jsx`: Menampilkan judul aplikasi (TO DO LIST), menu navigasi halaman, serta identitas mahasiswa (Devi Aliyanti — NIM 124750029).
- `StatsCard.jsx`: *Reusable component* yang dipanggil berulang kali untuk menampilkan kartu ringkasan statistik (Total Kegiatan, Belum Selesai, dan Selesai).
- `TaskForm.jsx`: Menampilkan formulir input untuk menambahkan kegiatan baru beserta pilihan kategori (`Kuliah`, `Praktikum`, `Organisasi`, `Pribadi`) dan catatan tambahan.
- `FilterBar.jsx`: Menyediakan kolom pencarian kata kunci, tombol filter status, serta tombol untuk menampilkan atau menyembunyikan kartu statistik.
- `TaskItem.jsx`: *Reusable component* yang dirender menggunakan `.map()` dan `key` untuk menampilkan setiap item kegiatan, lengkap dengan tombol ceklis status, tombol lihat/tutup catatan, dan tombol hapus.
- `Footer.jsx`: Menampilkan informasi identitas pembuat aplikasi pada bagian bawah halaman.

2. Penggunaan Props

*Props* digunakan untuk mengirimkan data maupun fungsi *callback* dari komponen induk (`App.jsx`) ke komponen anak:

- `Navbar` & `Footer`: Menerima props `studentName` dan `studentNim` untuk menampilkan identitas pembuat aplikasi.
- `StatsCard`: Menerima props `title`, `count`, `variant`, dan `subtitle` untuk menampilkan angka dan keterangan statistik yang berbeda pada setiap kartu.
- `TaskForm`: Menerima fungsi `onAddTask` untuk mengirimkan data kegiatan baru ke state utama di `App.jsx`.
- `FilterBar`: Menerima nilai state (`searchQuery`, `filterStatus`, `showStats`) serta fungsi pengubahnya (`onSearchChange`, `onFilterChange`, `onToggleStats`).
- `TaskItem`: Menerima objek `task` serta fungsi `onToggleStatus` dan `onDeleteTask` untuk menangani perubahan status dan penghapusan pada masing-masing item.

3. Penggunaan State (`useState`)

*Hook* `useState` digunakan untuk menyimpan dan memperbarui data yang berubah secara dinamis:

- `App.jsx` (State Utama)
  - `tasks`: Menyimpan *array* daftar kegiatan beserta status pengerjaannya.
  - `searchQuery`: Menyimpan kata kunci pencarian yang diketik pengguna.
  - `filterStatus`: Menyimpan kategori filter status yang sedang aktif (`all`, `active`, atau `completed`).
  - `showStats`: Menyimpan kondisi *boolean* (`true`/`false`) untuk mengatur visibilitas panel statistik.
- `TaskForm.jsx` (State Lokal Formulir)
  - Menggunakan state `title`, `category`, dan `notes` untuk mengontrol isi input formulir sebelum ditambahkan ke daftar.
- `TaskItem.jsx` (State Lokal Item)
  - Menggunakan state `showNotes` untuk membuka atau menutup detail catatan tambahan pada tiap kegiatan secara mandiri.

4. Penggunaan Event Handling

Aplikasi merespons interaksi pengguna melalui beberapa *event handler*:

- `onSubmit` (`TaskForm.jsx`): Menangani pengiriman formulir saat tombol "+ Tambah ke Daftar" ditekan, sekaligus mencegah *refresh* halaman dengan `e.preventDefault()`.
- `onChange` (`TaskForm.jsx

## Struktur Folder
```text
todolist-react/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── StatsCard.jsx
│   │   ├── TaskForm.jsx
│   │   ├── FilterBar.jsx
│   │   ├── TaskItem.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md


