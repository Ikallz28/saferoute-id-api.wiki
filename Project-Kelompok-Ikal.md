# API Documentation - SafeRoute

Dokumentasi ini dibuat dari route aktif pada `routes/api.php`.

## Informasi Dasar

- Base URL development: `http://127.0.0.1:8000`
- Format data: `application/json`
- Prefix API: `/api`
- Autentikasi: Laravel Sanctum menggunakan Personal Access Token
- Header token:

```http
Authorization: Bearer <ACCESS_TOKEN>
Accept: application/json
Content-Type: application/json
```

Endpoint yang memerlukan autentikasi ditandai **Terproteksi**. Endpoint publik tidak memerlukan `Authorization`.

## Format Respons Umum

### Respons berhasil

Sebagian besar endpoint menggunakan format berikut:

```json
{
  "success": true,
  "message": "Pesan berhasil",
  "data": {}
}
```

### Respons validasi gagal

```json
{
  "message": "Pesan validasi.",
  "errors": {
    "field": [
      "Pesan error field."
    ]
  }
}
```

Status HTTP validasi Laravel umumnya adalah `422 Unprocessable Entity`.

### Respons autentikasi gagal

```json
{
  "message": "Unauthenticated."
}
```

Status: `401 Unauthorized`.

---

## 1. Registrasi User

### Detail

- **Method:** `POST`
- **Path:** `/api/register`
- **Fungsi:** Membuat akun baru dan langsung menghasilkan Sanctum access token.
- **Akses:** Publik
- **Content-Type:** `application/json`

### Body

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `name` | string | Ya | Maksimal 255 karakter |
| `email` | string | Ya | Format email valid dan belum dipakai |
| `password` | string | Ya | Minimal 8 karakter |
| `role` | string | Tidak | `user` atau `admin`; default `user` |

### Contoh request

```http
POST http://127.0.0.1:8000/api/register
Accept: application/json
Content-Type: application/json
```

```json
{
  "name": "Budi Santoso",
  "email": "budi@example.com",
  "password": "password123",
  "role": "user"
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "success": true,
  "message": "Registrasi berhasil",
  "data": {
    "user": {
      "id": 1,
      "name": "Budi Santoso",
      "email": "budi@example.com",
      "role": "user"
    },
    "access_token": "1|contoh_token_sanctum",
    "token_type": "Bearer"
  }
}
```

### Respons gagal

- `422` jika nama/email/password tidak valid, email sudah terdaftar, atau role tidak diizinkan.
- Perbaiki field yang tercantum pada objek `errors`.

---

## 2. Login

### Detail

- **Method:** `POST`
- **Path:** `/api/login`
- **Fungsi:** Memvalidasi email dan password, lalu menghasilkan access token baru.
- **Akses:** Publik
- **Content-Type:** `application/json`

### Body

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `email` | string | Ya | Format email valid |
| `password` | string | Ya | Minimal 8 karakter |

### Contoh request

```http
POST http://127.0.0.1:8000/api/login
Accept: application/json
Content-Type: application/json
```

```json
{
  "email": "budi@example.com",
  "password": "password123"
}
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "user": {
      "id": 1,
      "name": "Budi Santoso",
      "email": "budi@example.com",
      "role": "user"
    },
    "access_token": "2|contoh_token_sanctum",
    "token_type": "Bearer"
  }
}
```

### Respons gagal

- `422` jika format email atau panjang password tidak valid.
- `401` dengan pesan `Email atau password salah` jika kredensial tidak cocok.

---

## 3. Data User Saat Ini

### Detail

- **Method:** `GET`
- **Path:** `/api/user`
- **Fungsi:** Mengembalikan data user dari access token aktif.
- **Akses:** Terproteksi

### Contoh request

```http
GET http://127.0.0.1:8000/api/user
Accept: application/json
Authorization: Bearer 2|contoh_token_sanctum
```

### Respons sukses

Status: `200 OK`

```json
{
  "id": 1,
  "name": "Budi Santoso",
  "email": "budi@example.com",
  "role": "user"
}
```

### Respons gagal

- `401 Unauthorized`: token tidak dikirim, salah, atau sudah dicabut.

---

## 4. Logout

### Detail

- **Method:** `POST`
- **Path:** `/api/logout`
- **Fungsi:** Mencabut personal access token yang sedang dipakai.
- **Akses:** Terproteksi

### Contoh request

```http
POST http://127.0.0.1:8000/api/logout
Accept: application/json
Authorization: Bearer 2|contoh_token_sanctum
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Logout berhasil, token telah dicabut"
}
```

### Respons gagal

- `401 Unauthorized`: token tidak valid atau sudah dicabut.

---

## 5. Daftar Ruas Jalan

### Detail

- **Method:** `GET`
- **Path:** `/api/roads`
- **Fungsi:** Mengambil seluruh ruas jalan, diurutkan dari yang terbaru.
- **Akses:** Publik
- **Query parameter:** Tidak ada

### Contoh request

```http
GET http://127.0.0.1:8000/api/roads
Accept: application/json
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Daftar ruas jalan terpantau",
  "data": [
    {
      "id": 1,
      "road_name": "Jalan Raya Merdeka",
      "latitude": -6.2001,
      "longitude": 106.8166,
      "road_type": "jalan_utama",
      "lighting_status": "baik",
      "speed_limit": 60
    }
  ]
}
```

---

## 6. Detail Ruas Jalan

### Detail

- **Method:** `GET`
- **Path:** `/api/roads/{id}`
- **Fungsi:** Mengambil detail ruas jalan beserta laporan bahaya dan riwayat prediksi.
- **Akses:** Publik

### Parameter path

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `id` | integer | Ya | ID ruas jalan |

### Contoh request

```http
GET http://127.0.0.1:8000/api/roads/1
Accept: application/json
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Detail informasi ruas jalan",
  "data": {
    "id": 1,
    "road_name": "Jalan Raya Merdeka",
    "latitude": -6.2001,
    "longitude": 106.8166,
    "road_type": "jalan_utama",
    "lighting_status": "baik",
    "speed_limit": 60,
    "hazard_reports": [],
    "risk_predictions": []
  }
}
```

### Respons gagal

- `404` jika ID ruas jalan tidak ditemukan:

```json
{
  "success": false,
  "message": "Ruas jalan tidak ditemukan"
}
```

Perbaiki nilai `{id}` dengan ID yang ada pada `GET /api/roads`.

---

## 7. Tambah Ruas Jalan

### Detail

- **Method:** `POST`
- **Path:** `/api/roads`
- **Fungsi:** Menambahkan master data ruas jalan.
- **Akses:** Terproteksi, khusus **administrator**
- **Content-Type:** `application/json`

### Body

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `road_name` | string | Ya | Maksimal 255 karakter |
| `latitude` | number | Ya | -90 sampai 90 |
| `longitude` | number | Ya | -180 sampai 180 |
| `road_type` | string | Ya | Maksimal 100 karakter |
| `lighting_status` | string | Ya | Maksimal 100 karakter |
| `speed_limit` | integer | Ya | 10 sampai 150 |

### Contoh request

```http
POST http://127.0.0.1:8000/api/roads
Accept: application/json
Authorization: Bearer <TOKEN_ADMIN>
Content-Type: application/json
```

```json
{
  "road_name": "Jalan Raya Merdeka",
  "latitude": -6.2001,
  "longitude": 106.8166,
  "road_type": "jalan_utama",
  "lighting_status": "baik",
  "speed_limit": 60
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "success": true,
  "message": "Data master ruas jalan berhasil ditambahkan",
  "data": {
    "id": 1,
    "road_name": "Jalan Raya Merdeka",
    "latitude": -6.2001,
    "longitude": 106.8166,
    "road_type": "jalan_utama",
    "lighting_status": "baik",
    "speed_limit": 60
  }
}
```

### Respons gagal

- `401` jika token tidak dikirim atau tidak valid.
- `403` jika akun bukan administrator:

```json
{
  "success": false,
  "message": "Akses ditolak. Hanya administrator yang dapat menambah ruas jalan."
}
```

- `422` jika field kurang lengkap atau nilai latitude, longitude, atau speed limit tidak sesuai.

---

## 8. Daftar Laporan Bahaya

### Detail

- **Method:** `GET`
- **Path:** `/api/reports`
- **Fungsi:** Mengambil daftar laporan bahaya dan dapat difilter berdasarkan status atau ruas jalan.
- **Akses:** Publik

### Query parameter

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `status` | string | Tidak | Diumpankan ke kolom status |
| `road_id` | integer | Tidak | ID ruas jalan pada `road_segment_id` |

### Contoh request

```http
GET http://127.0.0.1:8000/api/reports?status=verified&road_id=1
Accept: application/json
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Daftar laporan bahaya & insiden lalu lintas",
  "data": [
    {
      "id": 1,
      "user_id": 2,
      "road_segment_id": 1,
      "incident_type": "jalan_berlubang",
      "severity_level": 4,
      "description": "Lubang cukup dalam di jalur kanan",
      "status": "verified",
      "reported_at": "2026-11-30T12:00:00.000000Z",
      "user": {
        "id": 2,
        "name": "Budi Santoso"
      },
      "road_segment": {
        "id": 1,
        "road_name": "Jalan Raya Merdeka"
      }
    }
  ]
}
```

---

## 9. Membuat Laporan Bahaya

### Detail

- **Method:** `POST`
- **Path:** `/api/reports`
- **Fungsi:** Membuat laporan bahaya baru milik user yang login.
- **Akses:** Terproteksi
- **Content-Type:** `application/json`

### Body

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `road_segment_id` | integer | Ya | Harus merupakan ID ruas jalan yang ada |
| `incident_type` | string | Ya | `jalan_berlubang`, `lampu_mati`, `kecelakaan`, atau `banjir` |
| `severity_level` | integer | Ya | 1 sampai 5 |
| `description` | string | Tidak | Maksimal 255 karakter |

### Contoh request

```http
POST http://127.0.0.1:8000/api/reports
Accept: application/json
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json
```

```json
{
  "road_segment_id": 1,
  "incident_type": "jalan_berlubang",
  "severity_level": 4,
  "description": "Lubang cukup dalam di jalur kanan"
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "success": true,
  "message": "Laporan bahaya jalan berhasil dikirim dan menunggu verifikasi",
  "data": {
    "id": 1,
    "user_id": 2,
    "road_segment_id": 1,
    "incident_type": "jalan_berlubang",
    "severity_level": 4,
    "description": "Lubang cukup dalam di jalur kanan",
    "status": "pending",
    "reported_at": "2026-11-30T12:00:00.000000Z"
  }
}
```

### Respons gagal

- `401` jika tidak ada atau token tidak valid.
- `422` jika ruas jalan tidak ditemukan, jenis insiden tidak tersedia, tingkat keparahan di luar 1-5, atau deskripsi terlalu panjang.

---

## 10. Verifikasi atau Tolak Laporan

### Detail

- **Method:** `PATCH`
- **Path:** `/api/reports/{id}/verify`
- **Fungsi:** Mengubah status laporan menjadi `verified` atau `rejected`.
- **Akses:** Terproteksi, khusus **administrator**
- **Content-Type:** `application/json`

### Parameter path

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `id` | integer | Ya | ID laporan |

### Body

| Field | Tipe | Wajib | Aturan |
|---|---|---:|---|
| `status` | string | Ya | Hanya `verified` atau `rejected` |

### Contoh request

```http
PATCH http://127.0.0.1:8000/api/reports/1/verify
Accept: application/json
Authorization: Bearer <TOKEN_ADMIN>
Content-Type: application/json
```

```json
{
  "status": "verified"
}
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Status laporan berhasil diperbarui menjadi verified",
  "data": {
    "id": 1,
    "status": "verified"
  }
}
```

### Respons gagal

- `403` jika user bukan administrator.
- `404` jika laporan tidak ditemukan.
- `422` jika status selain `verified` atau `rejected`.

---

## 11. Hapus Laporan Bahaya

### Detail

- **Method:** `DELETE`
- **Path:** `/api/reports/{id}`
- **Fungsi:** Menghapus laporan milik sendiri atau menghapus laporan apa pun sebagai administrator.
- **Akses:** Terproteksi

### Parameter path

| Parameter | Tipe | Wajib |
|---|---|---:|
| `id` | integer | Ya |

### Contoh request

```http
DELETE http://127.0.0.1:8000/api/reports/1
Accept: application/json
Authorization: Bearer <ACCESS_TOKEN>
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Laporan berhasil dihapus"
}
```

### Respons gagal

- `403` jika user bukan administrator dan laporan bukan miliknya.
- `404` jika laporan tidak ditemukan.
- `401` jika token tidak valid.

---

## 12. Fitur Ruas Jalan untuk ML

### Detail

- **Method:** `GET`
- **Path:** `/api/ml/features/{road_id}`
- **Fungsi:** Mengambil fitur agregasi ruas jalan dan jumlah insiden terverifikasi untuk proses ML.
- **Akses:** Terproteksi, khusus **administrator**

### Parameter path

| Parameter | Tipe | Wajib |
|---|---|---:|
| `road_id` | integer | Ya |

### Contoh request

```http
GET http://127.0.0.1:8000/api/ml/features/1
Accept: application/json
Authorization: Bearer <TOKEN_ADMIN>
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Agregasi fitur ruas jalan & histori insiden untuk ML",
  "data": {
    "road_segment_id": 1,
    "road_name": "Jalan Raya Merdeka",
    "road_type": "jalan_utama",
    "lighting_status": "baik",
    "speed_limit": 60,
    "verified_incident_count": 2,
    "avg_severity_level": 3.5
  }
}
```

### Respons gagal

- `403` jika akun bukan administrator.
- `404` jika ruas jalan tidak ditemukan.
- `401` jika token tidak valid.

---

## 13. Prediksi Risiko

### Detail

- **Method:** `POST`
- **Path:** `/api/predictions/risk`
- **Fungsi:** Menyimpan kondisi cuaca dan lalu lintas, menghitung skor risiko, lalu menyimpan prediksi.
- **Akses:** Terproteksi
- **Content-Type:** `application/json`

### Body

| Field | Tipe | Wajib | Nilai |
|---|---|---:|---|
| `road_segment_id` | integer | Ya | Harus merupakan ID ruas jalan yang ada |
| `weather_condition` | string | Ya | `cerah`, `hujan_ringan`, `hujan_lebat`, `kabut` |
| `traffic_density` | string | Ya | `rendah`, `sedang`, `tinggi` |
| `time_period` | string | Ya | `pagi`, `siang`, `sore`, `malam` |

### Contoh request

```http
POST http://127.0.0.1:8000/api/predictions/risk
Accept: application/json
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json
```

```json
{
  "road_segment_id": 1,
  "weather_condition": "hujan_lebat",
  "traffic_density": "tinggi",
  "time_period": "malam"
}
```

### Respons sukses

Status: `201 Created`

```json
{
  "success": true,
  "message": "Prediksi risiko kecelakaan berhasil diproses",
  "data": {
    "prediction_id": 1,
    "road_segment": {
      "id": 1,
      "road_name": "Jalan Raya Merdeka"
    },
    "risk_score": 0.99,
    "risk_category": "high",
    "recommendation": "Risiko kecelakaan tinggi. Kurangi kecepatan maksimal 40 km/jam dan nyalakan lampu kabut.",
    "predicted_at": "2026-11-30T12:00:00.000000Z"
  }
}
```

### Respons gagal

- `401` jika token tidak dikirim atau tidak valid.
- `422` jika ruas jalan tidak ditemukan atau salah satu field menggunakan nilai di luar daftar yang diizinkan.
- Perbaiki nilai pada objek `errors`; pastikan `road_segment_id` merujuk ID yang ada.

---

## 14. Riwayat Prediksi Risiko

### Detail

- **Method:** `GET`
- **Path:** `/api/predictions/history`
- **Fungsi:** Mengambil riwayat prediksi, dengan filter opsional berdasarkan ruas jalan.
- **Akses:** Publik

### Query parameter

| Parameter | Tipe | Wajib | Keterangan |
|---|---|---:|---|
| `road_segment_id` | integer | Tidak | Filter prediksi pada ruas jalan tertentu |

### Contoh request

```http
GET http://127.0.0.1:8000/api/predictions/history?road_segment_id=1
Accept: application/json
```

### Respons sukses

Status: `200 OK`

```json
{
  "success": true,
  "message": "Riwayat hasil prediksi risiko kecelakaan",
  "data": [
    {
      "id": 1,
      "road_segment_id": 1,
      "risk_score": "0.99",
      "risk_category": "high",
      "recommendation": "Risiko kecelakaan tinggi. Kurangi kecepatan maksimal 40 km/jam dan nyalakan lampu kabut.",
      "predicted_at": "2026-11-30T12:00:00.000000Z",
      "road_segment": {
        "id": 1,
        "road_name": "Jalan Raya Merdeka",
        "road_type": "jalan_utama"
      }
    }
  ]
}
```
