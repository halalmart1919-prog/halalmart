# Panduan Google Cloud, Service Account, dan Spreadsheet

Nama menu di Google Cloud Console bisa sedikit berubah. Pakai akun Google milik developer.

## 1. Proyek dan API
1. Buka https://console.cloud.google.com, buat proyek baru, misalnya `halalmart`.
2. **APIs & Services > Library**: aktifkan **Google Sheets API** dan **Google Drive API**.

## 2. Login dengan Google (OAuth)
1. Buka **Google Auth Platform**. Di **Branding** isi nama aplikasi dan email dukungan.
2. **Audience**: pilih External. Selama status Testing, tambahkan email penguji di **Test users**. Publikasikan sebelum dibuka untuk umum.
3. **Clients > Create client > Web application**.
   - Authorized redirect URIs: `http://localhost:4000/auth/google/callback` (dan alamat produksi nanti, harus sama persis).
4. Salin Client ID dan Client secret ke `apps/api/.env`, lalu jalankan ulang API.

Aplikasi hanya meminta `openid`, `email`, dan `profile`.

## 3. Service Account
1. **IAM & Admin > Service Accounts > Create service account**, nama `sheets-sync`. Tidak perlu peran IAM.
2. Buka akunnya, **Keys > Add key > Create new key > JSON**. Berkas terunduh sekali saja.
3. Jika tombolnya ditolak, organisasi Anda memblokir pembuatan kunci (`iam.disableServiceAccountKeyCreation`). Minta admin organisasi memberi pengecualian untuk proyek ini, atau buat proyek dari akun Google pribadi.

Perlakukan berkas JSON seperti kata sandi: jangan masuk Git atau chat. Hapus setelah diunggah ke Mode Developer.

## 4. Spreadsheet di Drive developer
1. Buat folder, lalu spreadsheet `HalalMart Registrasi` di dalamnya.
2. Buat dua tab: `Pembeli` dan `Penjual`. Biarkan kosong, header ditulis otomatis.
3. **Share**: tambahkan email service account (berakhiran `.iam.gserviceaccount.com`) sebagai **Editor**, tanpa notifikasi.
4. General access tetap **Restricted**. Periksa juga siapa yang punya akses ke folder induknya.
5. Salin Spreadsheet ID, yaitu bagian di antara `/d/` dan `/edit` pada URL.

## 5. Hubungkan ke aplikasi
Halaman Mode Developer belum dibuat di tahap ini, jadi pakai `curl`.

Daftar akun di http://localhost:3000, lalu dari `apps/api`:

    ADMIN_EMAIL=anda@contoh.com npm run admin:create

    API=http://localhost:4000
    H='-H Origin:http://localhost:3000 -H Content-Type:application/json'
    read -rsp 'Kata sandi: ' PW; echo
    curl -c jar $H -d "{\"email\":\"anda@contoh.com\",\"password\":\"$PW\"}" $API/auth/login
    curl -b jar $H -X PUT --data-binary @service-account.json $API/developer/google/service-account
    curl -b jar $H -X PUT -d '{"spreadsheetId":"ID_ANDA","buyerTab":"Pembeli","sellerTab":"Penjual"}' $API/developer/google/sheets
    curl -b jar $H -X POST $API/developer/google/test
    rm jar

Hasil uji yang benar: `missingTabs` kosong dan `publicAccess` bernilai `false`.

Pendaftaran yang masuk sebelum konfigurasi akan terkirim otomatis setelah ini.

## Jika gagal
| Pesan | Penyebab |
|---|---|
| `redirect_uri_mismatch` | URI di Console berbeda dengan `GOOGLE_REDIRECT_URI` |
| `403 ... permission` | Spreadsheet belum dibagikan ke email service account |
| `404` | Spreadsheet ID salah |
| `Unable to parse range` | Nama tab berbeda |
| `429` | Batas kuota; antrean mencoba lagi sendiri |

Cek detail di `GET /developer/sync-logs?status=FAILED`.
