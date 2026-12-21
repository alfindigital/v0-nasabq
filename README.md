# NasabQ

Aplikasi web untuk mencatat pohon keluarga dan silsilah nasab. Tambah anggota keluarga, lihat hubungannya dalam bentuk pohon, dan cari tahu hubungan kekeluargaan antara dua orang. Dibuat untuk siapa pun yang ingin menyimpan sejarah keluarganya sendiri.

**Demo online: belum ada.** Jalankan di komputermu dengan langkah di bawah.

Data keluarga disimpan di browser kamu (`localStorage`, kunci `nasab-data`). Tidak ada akun dan tidak ada server di kode ini. Karena itu, data hilang jika kamu menghapus data situs; pakai Export Data untuk cadangan.

## Fitur

- **Pohon**: tampilan pohon keluarga dengan zoom.
- **Daftar**: daftar anggota, tambah dan ubah data (nama, panggilan, jenis kelamin, tahun dan tempat lahir, wafat, alamat, catatan).
- **Hubungan**: pilih dua orang untuk melihat hubungan kekeluargaan mereka.
- **Bagikan**: salin teks silsilah atau simpan gambar pohon.
- **Data**: Export Data, Import Data, dan Hapus Semua Data.
- Pengaturan ukuran font dan mode gelap.

## Menjalankan di komputer sendiri

Butuh Node.js dan pnpm (repo memakai `pnpm-lock.yaml`).

```bash
git clone https://github.com/alfindigital/v0-nasabq.git
cd v0-nasabq
pnpm install
pnpm dev         # http://localhost:3000
pnpm build       # build produksi
pnpm lint        # cek kode
```

## Teknologi

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui, Zustand. Awalnya dibuat dengan [v0.dev](https://v0.dev).

## Lisensi

[MIT](LICENSE)
