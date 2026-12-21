# HostIncome — Sambung Firebase Realtime Database

App ini **opt-in**: kalau config Firebase kosong, ia jalan mod demo (in-memory).
Isi config = terus jadi realtime (sync antara peranti / browser).

## 1. Buat projek Firebase
1. Pergi https://console.firebase.google.com → **Add project**.
2. Bila projek siap, buka **Build → Realtime Database → Create Database**.
   - Pilih lokasi **asia-southeast1 (Singapore)** (paling dekat Malaysia).
   - Mula dengan **Test mode** (sementara) → nanti tukar rules.
3. Salin **databaseURL**, contoh:
   `https://hostincome-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app`

## 2. Dapatkan config
**Project Settings (⚙️) → General → Your apps → Web app (</>)** → daftar app →
salin objek `firebaseConfig`.

## 3. Tampal config dalam app
Buka `src/HostIncome.jsx`, cari `const FIREBASE_CONFIG = {` (atas sekali fail) dan isi:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "hostincome-xxxx.firebaseapp.com",
  databaseURL: "https://hostincome-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "hostincome-xxxx",
  storageBucket: "hostincome-xxxx.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef",
};
```

Bila `databaseURL` ada nilai, app auto-guna Firebase. Kosongkan = balik mod demo.

## 4. Install & run
```bash
npm install      # firebase sudah ada dalam package.json
npm run dev
```
Kali pertama jalan, app akan **seed data demo** ke Realtime DB (kalau DB kosong).

## 5. Struktur data (RTDB)
```
hostincome/
  settings/           { hostName, phone, email, address, bankName, bankAccount, photo, maxSlots, ... }
  brands/   {brandId}  { name, rate, weekStart, color, phone, address, logo }
  sessions/ {sessionId}{ date, brandId, brand, start, end, hours, rate, commission, sales, kpi, note, income, status }
  claims/   {claimId}   { brandId, brand, color, start, end, invoiceNo, sessionIds[], sessions, hours, hourlyIncome, commission, total, paid, paidDate, ref }
```

## 6. Security rules
Test mode terbuka untuk semua — **jangan guna untuk production**.
Untuk app peribadi 1 pengguna, paling ringkas tambah Firebase Auth (Anonymous/Email)
dan kunci ikut uid:

```json
{
  "rules": {
    "hostincome": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

Kalau nak skop per-pengguna (multi-host), tukar path jadi `hostincome/{uid}/...`
dan ubah `FB_ROOT` kepada `hostincome/` + uid selepas login.

## Nota
- **Gambar/logo** sekarang disimpan sebagai base64 dalam DB. Untuk fail besar / banyak,
  lebih elok guna **Firebase Storage** (simpan URL sahaja dalam RTDB).
- Semua tulisan (tambah slot, daftar brand, tutup bil, mark paid, simpan tetapan)
  terus tulis ke RTDB dan auto-sync ke semua peranti via listener `onValue`.

---

## 7. User Management (Auth + Admin Panel)

App sekarang ada **login** dan **Admin Panel**.

### a) Hidupkan Email/Password Auth
1. Firebase Console → **Build → Authentication → Get started**.
2. Tab **Sign-in method** → **Email/Password** → **Enable** → Save.

### b) Siapa jadi admin?
- **Pengguna PERTAMA** yang daftar auto jadi **admin**.
- Atau letak email dalam `ADMIN_EMAILS` (atas fail `HostIncome.jsx`), contoh:
  ```js
  const ADMIN_EMAILS = ["faiz@nadeenbeau.com"];
  ```
  Email dalam senarai ini sentiasa admin.

### c) Cara guna
- Buka app → skrin **Log Masuk / Daftar**.
- Admin nampak tab **Admin** di menu: senarai semua user, tukar role (Host/Admin),
  **Gantung/Aktifkan** akaun, dan padam rekod+data.
- Host hanya nampak tracker sendiri (data berasingan ikut UID).

### d) Struktur data baharu
```
hostincome/
  users/{uid}        { name, email, role: "admin"|"host", status: "active"|"suspended", createdAt }
  data/{uid}/        { brands, sessions, claims, settings }   <- data setiap host berasingan
```

### e) Rules disyorkan (selepas Auth aktif)
```json
{
  "rules": {
    "hostincome": {
      "users": {
        ".read": "auth != null",
        "$uid": { ".write": "auth != null" }
      },
      "data": {
        "$uid": {
          ".read": "auth != null && auth.uid == $uid",
          ".write": "auth != null && auth.uid == $uid"
        }
      }
    }
  }
}
```
> Nota: rules di atas benarkan host akses data sendiri sahaja. Untuk admin baca/tulis
> data semua host atau guna butang "Gantung", tambah semakan role admin dalam rules
> (perlu simpan senarai admin uid di satu nod yang rules boleh baca). Boleh saya
> tolong setup bila anda dah ready.

### Limitasi
- Padam akaun **log masuk** sepenuhnya perlu **Firebase Admin SDK** (server / Cloud Function).
  Butang "padam" di Admin Panel hanya buang rekod & data RTDB. Untuk block akses, guna **Gantung**.

---

## 8. Mod Team (Brand ↔ Host)

Brand yang ada beberapa host boleh tengok laporan semua host, sahkan sales/komisen,
tambah pelarasan dan tanda gaji dibayar ikut kitaran sendiri (mingguan / 2 minggu / bulanan).

### Aliran
1. **Brand daftar** → pilih "Brand / Team" di skrin Daftar. Admin tekan **Luluskan** → role auto jadi `brand`.
   (Admin juga boleh tukar role ke Brand dari dropdown.) Langganan brand diurus sama seperti host.
2. **Brand → Tetapan Syarikat**: nama, **kod syarikat**, kekerapan gaji, hari mula kitaran, rate & komisen.
3. **Host → Brand**: edit/daftar brand tersebut, isi **Kod Syarikat**. Status: menunggu kelulusan.
4. **Brand → Ahli Team**: Luluskan host. Mulai saat itu:
   - rate & komisen host untuk brand ini ikut tetapan syarikat,
   - slot host untuk brand ini disalin automatik ke laporan syarikat.
5. **Brand → Team & Gaji**: pilih tempoh → klik host → sahkan / tolak / ubah sales sah
   (komisen dikira semula) → tambah pelarasan → **Tanda Dibayar**. Export CSV untuk Excel.
6. Host nampak status pengesahan & bayaran di halaman **Pembayaran**. Slot yang disahkan/dibayar dikunci.
7. **Terma gaji ikut host** (Ahli Team → "Terma Gaji"): rate khas, komisen khas, dan **tempoh percubaan**
   (rate & komisen percubaan sehingga tarikh tertentu, kemudian bertukar automatik). Tanpa terma khas = standard syarikat.
8. **Jadual Team** (brand): kalendar semua host. Slot yang brand set terus masuk ke jadual host
   (bila app host dibuka). Bulk upload guna template CSV mingguan, atau "Salin minggu lepas".
   - Slot TIDAK boleh bertindih. Jika slot brand bertindih dengan kerja host untuk brand lain,
     slot tidak dimasukkan dan brand nampak "Bertindih — host tak terima" untuk tukar masa.
   - Host boleh tanda Selesai & isi sales terus. Tukar tarikh/masa atau batal → permintaan, brand Lulus/Tolak.
9. **Bayaran Pukal & Slip** (Team & Gaji → "Bayaran Pukal & Slip"): pilih dari–hingga tarikh
   (atau butang pantas minggu / 2 minggu / bulan), pilih host, muat turun **Senarai Bank (CSV)**
   untuk pemindahan, kemudian **Tanda Dibayar & Jana Slip** — satu slip (PDF) setiap host + ringkasan.
   Maklumat bank host diambil automatik dari Tetapan host (dikongsi hanya kepada syarikat yang disertai).
   Slip boleh dibuka semula dari Sejarah Bayaran (brand) atau halaman Pembayaran (host).
10. **Laporan Live Harian** (Jadual Team → "Laporan Harian"): brand pilih hari, set status setiap slot
    (Selesai / Tidak Live / Belum Live) & isi sales. Selesai = terus DISAHKAN & sedia dibayar.
    Jadual host dikemas kini ikut laporan brand (bila app host dibuka).
11. **Staff / PIC** (Ahli Team & Staff → panel "Staff / PIC Syarikat", pemilik sahaja): tambah email login staff
    (staff daftar sebagai Brand / Team, sahkan email, diluluskan admin). Peranan:
    - **PIC**: Jadual Team, Laporan Harian, sahkan/tolak slot, lihat Team & Gaji & slip.
    - **Admin**: semua di atas + bayaran, pelarasan, terma gaji, luluskan host, Tetapan Syarikat (kecuali kod).
    - Urus staff, kod syarikat & langganan: pemilik sahaja. Staff tidak perlu langganan sendiri.
    Staff yang juga ada syarikat sendiri boleh tukar syarikat dari menu tepi.

### Struktur data
```
hostincome/
  companyCodes/{KOD}                    -> uid brand
  staffIndex/{emailKey}/{brandUid}      { role, companyName }  — staff cari syarikat mereka
  companies/{brandUid}/
    profile                              { name, code, payCycle, weekStart, payAnchor, rates[], commission, ... }
    members/{hostUid}                    { status: pending|active|removed, name, email, phone, joinedAt, bank: { bankName, bankAccount, holder } }
    sessions/{hostUid}/{sessionId}       salinan slot host (ditulis oleh host)
    verify/{hostUid}/{sessionId}         { status: verified|rejected, sales, commission, note, hostSales, hostHours, at }
    adjustments/{hostUid}/{adjId}        { date, amount, note, at }
    payouts/{hostUid}/{payoutId}         { start, end, sessionIds[], adjIds[], hours, hourly, commission, adjustment, total, ref, paidAt, slipNo }
    hostTerms/{hostUid}                  { rateMode, rates[], commMode, commission, probation: { until, rate, commMode: same|none|custom, commission } }
    schedule/{hostUid}/{slotId}          slot yang DITETAPKAN brand { date, start, end, note, ver }
    staff/{emailKey}                     { email, name, role: pic|admin, addedAt }   (emailKey = email huruf kecil, "." → ",")
    liveReport/{hostUid}/{slotId}        laporan live oleh brand { status: Selesai|Tidak Live|Belum Live, sales, commission, at }
    requests/{hostUid}/{slotId}          { type: change|cancel|conflict, status: pending|rejected, date, start, end, from, ver, note }
```

### Deploy rules (WAJIB)
`database.rules.json` sudah dikemas kini. Deploy bersama app:
```bash
firebase deploy --only database
```
atau tampal isi fail ke Firebase Console → Realtime Database → Rules → Publish.
