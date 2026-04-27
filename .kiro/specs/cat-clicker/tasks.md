# Tasks

## Task List

- [x] 1. Setup struktur file HTML dasar
  - [x] 1.1 Buat file `index.html` dengan boilerplate HTML5 (doctype, head, body)
  - [x] 1.2 Tambahkan elemen `#cat-container`, `#reaction-bubble`, dan `#click-counter` ke dalam body
  - [x] 1.3 Pastikan semua CSS dan JavaScript di-inline dalam satu file `index.html`

- [x] 2. Implementasi CSS dan animasi
  - [x] 2.1 Buat styling dasar untuk layout halaman (centering, background, font)
  - [x] 2.2 Buat styling untuk `#cat-container` (ukuran, cursor pointer, area klik)
  - [x] 2.3 Buat styling untuk `#reaction-bubble` (posisi, visibilitas default hidden, transisi)
  - [x] 2.4 Buat styling untuk `#click-counter` (posisi, font)
  - [x] 2.5 Definisikan kelas CSS animasi: `bounce`, `shake`, `wiggle`, `wobble`, `spin` menggunakan `@keyframes`

- [ ] 3. Implementasi data dan state
  - [-] 3.1 Definisikan array `REACTIONS` dengan minimal 8 objek Reaction (`text`, `emoji`, `animationClass`)
  - [~] 3.2 Inisialisasi objek `state` dengan `clickCount: 0`, `currentReaction: null`, `isAnimating: false`
  - [~] 3.3 Definisikan konstanta `ANIMATION_DURATION` (misal: 600ms)

- [ ] 4. Implementasi Reaction Engine
  - [~] 4.1 Implementasi fungsi `getRandomReaction()` yang mengembalikan Reaction acak dari `REACTIONS`
  - [~] 4.2 Tambahkan guard: jika `REACTIONS` kosong, gunakan fallback `{ text: "Meow!", animationClass: "bounce" }` dan log warning

- [ ] 5. Implementasi Animation Controller
  - [~] 5.1 Implementasi fungsi `showReaction(reaction)` yang menampilkan `reaction.text` di bubble dan menambahkan `reaction.animationClass` ke Cat_Element
  - [~] 5.2 Implementasi fungsi `clearReaction()` yang menghapus semua kelas animasi dari Cat_Element dan menyembunyikan Reaction_Bubble

- [ ] 6. Implementasi Click Counter
  - [~] 6.1 Implementasi fungsi `renderCounter(count)` yang memperbarui teks elemen counter di DOM

- [ ] 7. Implementasi Click Handler utama
  - [~] 7.1 Implementasi fungsi `handleCatClick(event)` dengan logika debounce (`isAnimating` guard)
  - [~] 7.2 Pastikan `handleCatClick` menginkremen `state.clickCount`, memanggil `renderCounter`, `showReaction`, dan menjadwalkan `clearReaction` via `setTimeout`
  - [~] 7.3 Tambahkan penanganan error: cek keberadaan elemen DOM sebelum digunakan, log error jika tidak ditemukan

- [ ] 8. Inisialisasi aplikasi
  - [~] 8.1 Tambahkan event listener `DOMContentLoaded` yang menghubungkan `handleCatClick` ke `#cat-container`

- [ ] 9. Tulis unit tests dan property-based tests
  - [~] 9.1 Tulis property test: `getRandomReaction()` selalu mengembalikan anggota `REACTIONS` (Property 1)
  - [~] 9.2 Tulis property test: `showReaction(reaction)` menerapkan `animationClass` yang benar pada Cat_Element (Property 2)
  - [~] 9.3 Tulis property test: `showReaction(reaction)` menampilkan `reaction.text` di Reaction_Bubble (Property 3)
  - [~] 9.4 Tulis property test: `clearReaction()` menghapus semua kelas animasi dan menyembunyikan bubble (Property 4)
  - [~] 9.5 Tulis property test: setiap klik valid menambah `clickCount` sebesar tepat 1 (Property 5)
  - [~] 9.6 Tulis property test: `renderCounter(count)` mencerminkan nilai count yang tepat di DOM (Property 6)
  - [~] 9.7 Tulis property test: `clickCount` meningkat secara monoton untuk urutan klik valid (Property 7)
  - [~] 9.8 Tulis property test: klik saat `isAnimating === true` tidak mengubah state (Property 8)
  - [~] 9.9 Tulis unit test: halaman memuat dan Cat_Element terlihat (Requirement 1.1)
  - [~] 9.10 Tulis unit test: Reaction_Pool berisi minimal 8 Reaction berbeda (Requirement 2.2)
  - [~] 9.11 Tulis edge case test: fallback reaction digunakan saat Reaction_Pool kosong (Requirement 7.1)
  - [~] 9.12 Tulis edge case test: app tidak crash saat elemen DOM tidak ditemukan (Requirement 7.2)
