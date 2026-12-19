# Tiga Puluh untuk Desy

Web ucapan ulang tahun ke-30 (situs statis: HTML, CSS, JavaScript, tanpa build).

## Struktur
- `index.html` : halaman utama
- `foto/1.jpg` sampai `foto/8.jpg` : foto galeri
- `vercel.json` : pengaturan cache foto (opsional)

## Deploy ke GitHub dan Vercel
1. Buat repository baru di GitHub, lalu unggah semua isi folder ini (index.html di root repository).
2. Di vercel.com pilih Add New > Project, import repository itu.
3. Framework Preset: Other. Kosongkan Build Command dan Output Directory, lalu Deploy.

## Mengganti foto atau teks
Buka `index.html`, cari `var PHOTOS` untuk foto dan keterangan, `var REASONS` untuk 30 alasan, dan `id="letter-text"` untuk isi surat.
Ganti file di folder `foto/` dengan nama yang sama, lalu commit ulang.
