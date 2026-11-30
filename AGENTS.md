# AGENTS.md: subset

## Proyek

Anggaran amplop pribadi. `index.html` (satu file) memanggil web app Google Apps Script yang menulis ke Google Sheet milik pengguna. Cara kerja ada di `README.md`, pemasangan di `PANDUAN.md`.

- `index.html`, `sw.js`, `manifest.webmanifest`, ikon: aplikasi (PWA)
- `apps-script/Code.gs`, `appsscript.json`: API dan penyiapan sheet
- `test/`: tes Node

## Menjalankan

Tanpa build step.

```bash
python3 -m http.server 8000      # lalu buka http://localhost:8000
```

Tanpa URL dan token, aplikasi berjalan lokal.

## Tes

Repo tidak punya `package.json`. `gas-test.js` hanya butuh Node; tiga lainnya butuh Playwright dan Chromium.

```bash
npm install --no-save playwright
npx playwright install chromium
node test/gas-test.js            # API Code.gs dengan runtime tiruan
node test/e2e.js                 # alur aplikasi (port 4173)
node test/map-e2e.js             # tab Peta (port 4177)
node test/regress.js             # regresi
```

Jangan commit `node_modules`, `package.json`, atau lockfile hasil pemasangan itu. Hanya Chromium yang diuji; Safari dan Google Sheets asli belum.

## Aturan mengubah

- Saat mengubah file shell, naikkan versi `CACHE` di `sw.js`.
- Jangan mengganti kunci `localStorage` `budgetsaver.v1`.
- Operasi sinkron harus idempoten (aman diulang).
- Struktur sheet, `MAX_CATEGORIES = 10`, dan rumus di `Code.gs` harus selaras dengan perhitungan di `index.html`. Jangan mengubah kolom ID.
- Setelah `Code.gs` berubah, pengguna harus deploy versi baru di Apps Script; sampaikan itu.
- Antarmuka berbahasa Indonesia; README berbahasa Inggris.

## Keamanan

`API_TOKEN` di repo harus tetap `GANTI_TOKEN_INI`. Jangan commit URL `/exec`, token, atau tautan penyiapan.

## Git: commit & push (wajib)

Berlaku untuk semua agent dan semua perubahan, sekecil apa pun.

1. **Sebelum commit & push, tanya dulu** ke pengguna: mau commit & push sendiri, atau agent yang melakukannya? Tunggu jawabannya.
2. Bila pengguna memilih sendiri: jangan jalankan `git commit` atau `git push`. Cukup sebutkan file yang berubah.
3. Bila agent yang melakukannya: **tanya lagi mau diisi apa pesan commit-nya**, lalu pakai pesan itu persis. Jangan mengarang pesan, dan jangan commit sebelum dijawab.
4. Persetujuan hanya berlaku untuk commit & push saat itu. Untuk perubahan berikutnya, tanya lagi.

### Identitas (bila agent yang commit & push)

Author **dan** committer harus `cassieorcasey <sheishirorakki@gmail.com>`. Atur di repo ini (tanpa `--global`):

```bash
git config user.name "cassieorcasey"
git config user.email "sheishirorakki@gmail.com"
git commit -m "<pesan dari pengguna>"
git log -1 --format='%an <%ae> | %cn <%ce>'
```

Variabel lingkungan `GIT_AUTHOR_*` dan `GIT_COMMITTER_*` mengalahkan `git config`. Bila `git log` menampilkan identitas lain, hapus variabel itu, jalankan `git commit --amend --reset-author --no-edit` pada commit yang belum di-push, lalu periksa lagi sebelum push.

### Verifikasi lewat API GitHub (wajib, setelah push)

Jalankan untuk setiap commit yang baru di-push (ganti `HEAD` dengan SHA lain bila lebih dari satu):

```bash
gh api "repos/cassieorcasey/subset/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/subset/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.
