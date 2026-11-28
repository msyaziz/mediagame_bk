# Media Bimbingan Konseling Interaktif (UIN SATU Tulungagung)

Situs statis murni berisi satu landing page dan lima game edukatif BK (`Ep 1` sampai `Ep 5`) yang siap di-deploy ke Vercel.

## Struktur Folder

```text
/ (root)
├─ index.html                  ← Landing page
├─ ep1.html                    ← Campus Ready Cards
├─ ep2.html                    ← Misi UKT: Lolos Tanpa Drama
├─ ep3.html                    ← Campus Navigator
├─ ep4.html                    ← TOA Board
├─ ep5.html                    ← Teamwork Board Game
├─ vercel.json                 ← Konfigurasi URL bersih & cache Vercel
├─ README.md                   ← Panduan uji lokal & deploy
├─ .gitignore
└─ assets/
   └─ mascot/
      ├─ o_depan.webp  o_sapa.webp  o_tunggu.webp  o_pikir.webp  o_senang.webp   (Raka)
      ├─ k_depan.webp  k_sapa.webp  k_tunggu.webp  k_pikir.webp  k_senang.webp   (Sasa)
      ├─ b_depan.webp  b_sapa.webp  b_tunggu.webp  b_pikir.webp  b_senang.webp   (Dina)
      └─ sasa_hero.webp          ← Sasa HD untuk landing page
```

## Cara Menguji Lokal

> **Penting:** **Jangan** membuka `index.html` atau `ep1.html`–`ep5.html` langsung lewat `file://` (klik dua kali file HTML), karena seluruh path aset memakai path absolut `/assets/mascot/...` sehingga gambar maskot dan fitur kartu unduhan tidak akan terbaca.

Gunakan server HTTP statis dari folder root proyek:

1. **VS Code Live Server**
   - Buka folder root ini di VS Code, klik kanan `index.html`, lalu pilih **Open with Live Server**.
2. **Python (`http.server`)**
   ```bash
   python3 -m http.server 8080
   ```
   Lalu buka `http://localhost:8080`.
3. **Menguji Clean URL (`/ep1`–`/ep5`) persis seperti di Vercel**
   - `vercel.json` mengaktifkan `cleanUrls: true`, sehingga tautan di `index.html` mengarah ke `/ep1` sampai `/ep5` (tanpa `.html`).
   - Server statis dasar seperti `python3 -m http.server` atau Live Server standar membuka `/ep1.html`, bukan `/ep1`. Untuk menguji `/ep1`–`/ep5` secara lokal persis seperti di Vercel, gunakan Vercel CLI (`npx vercel dev`) atau `npx serve`.

## Langkah Deploy ke Vercel

### Opsi A: Lewat GitHub (Import Project)
1. Buat repository baru di GitHub, lalu push seluruh isi folder root proyek ini (folder `referensi/` sudah dikecualikan lewat `.gitignore`).
2. Masuk ke [Vercel Dashboard](https://vercel.com), klik **Add New… → Project**, lalu **Import** repository GitHub tersebut.
3. Pada pengaturan build:
   - **Framework Preset:** `Other`
   - **Build Command:** kosongkan
   - **Output Directory:** biarkan default (root)
4. Klik **Deploy**.

### Opsi B: Langsung lewat Vercel CLI
1. Instal/jalankan Vercel CLI di folder root proyek:
   ```bash
   npx vercel
   ```
2. Ikuti prompt konfirmasi (pilih framework `Other` / tanpa build step). Jika folder lokal masih menyimpan `referensi/`, pindahkan keluar terlebih dahulu atau gunakan GitHub (Opsi A) agar hanya file produksi yang terunggah.
3. Untuk deploy produksi:
   ```bash
   npx vercel --prod
   ```

## Cara Mengganti Judul, Deskripsi Card, dan Placeholder

Buka `index.html`:

1. **Teks hero & footer:** ganti bagian placeholder `[Judul Media BK]`, `[Tulis deskripsi singkat media ini di sini: ...]`, dan `[Nama Pengembang]`.
2. **Judul & deskripsi 5 card game:** edit array `GAMES` di bagian `<script>`:
   ```js
   const GAMES=[
    {title:"Campus Ready Cards",desc:"[Deskripsi singkat Episode 1]",file:"/ep1"},
    {title:"Misi UKT: Lolos Tanpa Drama",desc:"[Deskripsi singkat Episode 2]",file:"/ep2"},
    {title:"Campus Navigator",desc:"[Deskripsi singkat Episode 3]",file:"/ep3"},
    {title:"TOA Board",desc:"[Deskripsi singkat Episode 4]",file:"/ep4"},
    {title:"Teamwork Board Game",desc:"[Deskripsi singkat Episode 5]",file:"/ep5"}
   ];
   ```
   Ubah properti `title` dan `desc` sesuai kebutuhan. Biarkan `file` tetap `/ep1` sampai `/ep5` agar selaras dengan `cleanUrls` di `vercel.json`.
