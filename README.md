# RepoDrop

Website statis untuk **deploy file dan folder ke repository GitHub melalui link repository** — tanpa Git CLI, tanpa backend. Semua request dikirim langsung dari browser ke GitHub REST API.

Tema antarmuka: **biru + hitam**, responsif, dan siap di-host gratis di GitHub Pages.

## Fitur

- Hubungkan repository lewat link: `https://github.com/user/repo`, `user/repo`, atau link folder `/tree/branch`.
- Dukungan repo **publik dan privat** dengan Personal Access Token.
- **Drag & drop folder/file**, atau pilih lewat dialog. Struktur folder dipertahankan.
- Folder tujuan (prefix) opsional, misalnya semua file masuk ke `public/assets`.
- Filter file dengan pola ignore (`.git`, `node_modules`, wildcard `*` dan `**`).
- Pilih/batalkan file satu per satu, lihat total ukuran sebelum deploy.
- Deploy **atomik**: semua file masuk dalam satu commit menggunakan GitHub Git Data API (blob → tree → commit → ref).
- Branch tujuan bisa dipilih; repository kosong otomatis dibuatkan commit pertama.
- Progress upload, log proses, dan tautan ke commit setelah berhasil.
- Jika deploy gagal, muncul panel **masalah + langkah perbaikan** yang spesifik (token, izin, rate limit, branch protection, konflik, koneksi), lengkap dengan detail teknis dan tombol coba lagi.
- **BlueCode** — editor kode bawaan untuk membuat dan mengetik file langsung di browser, lalu mengirimnya ke daftar deploy.
- Token tidak pernah dikirim ke server lain. Opsional disimpan di `localStorage`.

## Menjalankan secara lokal

Tidak perlu build atau dependency. Jalankan server statis dari folder ini:

```bash
cd repodrop
python3 -m http.server 8080
```

Lalu buka <http://localhost:8080>.

Bisa juga membuka `index.html` langsung, tetapi server lokal lebih disarankan agar semua fitur browser berjalan normal.

## Membuat token GitHub

1. Buka **GitHub → Settings → Developer settings → Personal access tokens**.
2. Pilih salah satu:
   - **Classic token** — centang scope `repo` (untuk repo privat; repo publik juga butuh akses tulis).
   - **Fine-grained token** — pilih repository tujuan, lalu beri izin **Contents: Read and write**.
3. Generate dan salin token (`ghp_…` atau `github_pat_…`).
4. Tempel di kolom token RepoDrop, lalu klik **Hubungkan repository**.

> Jangan pernah membagikan token. RepoDrop tidak memiliki server dan tidak mengirim token ke mana pun selain `api.github.com`. Jika opsi “Ingat token” dicentang, token disimpan di `localStorage` browser pada perangkat tersebut.

## Cara deploy file

1. Masukkan link repository dan token, lalu **Hubungkan**.
2. Tarik folder/file ke area upload, atau gunakan **Pilih folder** / **Pilih file**.
3. Atur **Folder tujuan** bila perlu. Kosongkan untuk menaruh file di root repo.
4. Pilih branch tujuan dan periksa pesan commit.
5. Klik **Deploy ke GitHub** dan tunggu sampai commit selesai.

File di repository tidak akan terhapus. File dengan path yang sama akan ditimpa, sedangkan file lain tetap aman.

Jika deploy gagal, RepoDrop menampilkan panel error berisi:

- ringkasan masalah (token, izin, rate limit, koneksi, konflik, branch protected, dan sebagainya);
- langkah perbaikan yang bisa langsung dilakukan;
- detail teknis (HTTP status, respons GitHub, request ID, tahap yang gagal);
- tombol **Coba lagi** dan **Salin detail**.

## BlueCode — editor kode di browser

Klik tombol **BlueCode** di header untuk membuka editor.

1. Klik **File baru** atau ikon `+`, lalu isi path seperti `src/app.js`. Folder dibuat otomatis.
2. Ketik kode di editor. Tab, auto-indent, nomor baris, dan pintasan `Ctrl/Cmd + S` tersedia.
3. File lain bisa dibuat lewat tab `+`, diimpor dari perangkat, atau dimuat lewat **Muat contoh**.
4. Klik **Kirim ke Deploy**. Semua file BlueCode masuk ke daftar file RepoDrop.
5. Hubungkan repository, pilih branch, lalu deploy seperti biasa.

Draft BlueCode disimpan otomatis di `localStorage` browser dengan key `repodrop.bluecode.v1`. Tidak ada kode yang dikirim ke server sampai kamu menekan deploy.

## Deploy website ini ke GitHub Pages

Website ini 100% statis, jadi bisa langsung di-host di GitHub Pages.

### Opsi A — GitHub Actions (workflow sudah disertakan)

1. Upload semua isi folder ini ke repository GitHub (bisa menggunakan RepoDrop sendiri).
2. Buka **Settings → Pages** di repository.
3. Pada **Build and deployment → Source**, pilih **GitHub Actions**.
4. Push ke branch `main`. Workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) akan otomatis menerbitkan situs.
5. URL situs muncul di tab Actions / environment `github-pages`.

### Opsi B — Deploy dari branch

1. Upload semua file ke branch `main`.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Simpan; GitHub akan menerbitkan situs dalam beberapa saat.

### Upload lewat RepoDrop itu sendiri

Buka RepoDrop yang sudah berjalan, hubungkan ke repository tujuan, tarik folder `repodrop` ini, atur folder tujuan ke root, lalu deploy. Aktifkan GitHub Pages setelah commit masuk.

## Batas teknis

- Ukuran maksimum file di aplikasi: **95 MB per file** (batas blob GitHub API 100 MB).
- Maksimum sekitar **100.000 entri** per pembuatan tree/commit.
- Setiap file = satu request blob. Upload banyak file bisa memakan waktu dan terkena **rate limit GitHub** (5.000 request/jam untuk token terautentikasi).
- Branch yang dilindungi (*protected branch*) dapat menolak push langsung; gunakan branch biasa atau sesuaikan aturan branch.
- GitHub menolak file yang melanggar batas ukuran repository atau aturan lain; pesan error dari API ditampilkan di log dan panel masalah beserta saran perbaikannya.

## Struktur file

```
repodrop/
├── index.html                  # UI
├── styles.css                  # tema biru-hitam & layout responsif
├── app.js                      # koneksi GitHub, file handling, BlueCode, deploy
├── favicon.svg
├── .nojekyll                   # agar GitHub Pages tidak memproses Jekyll
├── .github/
│   └── workflows/
│       └── pages.yml           # auto-deploy ke GitHub Pages
└── README.md
```

## Cara kerja deploy

1. `GET /repos/{owner}/{repo}/git/ref/heads/{branch}` — ambil commit terakhir.
2. `POST /repos/{owner}/{repo}/git/blobs` — upload setiap file sebagai blob base64.
3. `POST /repos/{owner}/{repo}/git/trees` — susun tree baru dengan `base_tree` agar file lama tetap ada.
4. `POST /repos/{owner}/{repo}/git/commits` — buat satu commit.
5. `PATCH /repos/{owner}/{repo}/git/refs/heads/{branch}` — pindahkan branch ke commit baru.

Referensi: [GitHub REST API — Git Data](https://docs.github.com/rest/git).

## Lisensi

Bebas dipakai dan dimodifikasi untuk kebutuhanmu.
