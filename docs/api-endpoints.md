# 🔌 API ENDPOINTS — Pleco Clone

> Dokumentasi REST API untuk aplikasi kamus Cina-Inggris.  
> Base URL: `https://api.pleco-clone.app/v1` (staging: `https://staging.api.pleco-clone.app/v1`)

---

## 📋 Daftar Endpoint

| Endpoint | Method | Deskripsi | Auth |
|----------|--------|-----------|------|
| `/entries/search` | `GET` | Cari entri kamus (hanzi, pinyin, English) | ❌ |
| `/entries/:hanzi` | `GET` | Detail satu entri berdasarkan hanzi | ❌ |
| `/entries/:id/related` | `GET` | Kata turunan / common compounds | ❌ |
| `/entries/:id/audio` | `GET` | Stream audio TTS untuk entri | ❌ |
| `/entries/:id/examples` | `GET` | Contoh kalimat untuk entri | ❌ |
| `/history` | `GET` | Riwayat pencarian user | ✅ |
| `/history` | `POST` | Simpan pencarian ke riwayat | ✅ |
| `/history/:id` | `DELETE` | Hapus item riwayat | ✅ |
| `/favorites` | `GET` | Daftar kata tersimpan | ✅ |
| `/favorites` | `POST` | Tambah ke favorit | ✅ |
| `/favorites/:entryId` | `DELETE` | Hapus dari favorit | ✅ |
| `/wordlists` | `GET` | Daftar koleksi user (HSK, custom, dll.) | ✅ |
| `/wordlists` | `POST` | Buat koleksi baru | ✅ |
| `/wordlists/:id` | `PUT` | Update koleksi (rename, deskripsi) | ✅ |
| `/wordlists/:id` | `DELETE` | Hapus koleksi | ✅ |
| `/wordlists/:id/entries` | `POST` | Tambah entri ke koleksi | ✅ |
| `/wordlists/:id/entries/:entryId` | `DELETE` | Hapus entri dari koleksi | ✅ |
| `/ocr` | `POST` | OCR scan karakter Cina dari gambar | ✅ |
| `/speech-to-text` | `POST` | Konversi audio ke teks pinyin/hanzi | ✅ |
| `/auth/register` | `POST` | Registrasi user baru | ❌ |
| `/auth/login` | `POST` | Login user | ❌ |
| `/auth/me` | `GET` | Profil user saat ini | ✅ |
| `/auth/refresh` | `POST` | Refresh access token | ❌ |

---

## 🔍 1. Entries (Dictionary)

### `GET /entries/search`
Cari entri kamus dengan query string.

#### Query Parameters
| Param | Tipe | Wajib | Default | Deskripsi |
|-------|------|-------|---------|-----------|
| `q` | string | ✅ | — | Kata kunci pencarian (hanzi, pinyin, atau English) |
| `limit` | integer | ❌ | `20` | Jumlah hasil per halaman (max `50`) |
| `offset` | integer | ❌ | `0` | Offset pagination |
| `hsk` | string | ❌ | `all` | Filter HSK: `1`, `2`, `3`, `4`, `5`, `6`, `all` |
| `pos` | string | ❌ | `all` | Filter part of speech: `verb`, `noun`, `adj`, `adv`, `idiom` |
| `sort` | string | ❌ | `relevance` | Sort: `relevance`, `frequency`, `hsk_asc`, `hsk_desc` |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "total": 42,
    "limit": 20,
    "offset": 0,
    "results": [
      {
        "id": "entry_001",
        "hanzi": "学习",
        "pinyin": "xué xí",
        "definitions": ["to study", "to learn"],
        "hskLevel": 1,
        "frequencyRank": 87,
        "pos": "verb",
        "script": "simplified",
        "traditional": "學習"
      }
    ]
  }
}
```

#### Response `400 Bad Request`
```json
{
  "success": false,
  "error": {
    "code": "INVALID_QUERY",
    "message": "Query parameter 'q' is required and must be at least 1 character."
  }
}
```

---

### `GET /entries/:hanzi`
Ambil detail lengkap satu entri berdasarkan hanzi.

#### Path Parameters
| Param | Tipe | Deskripsi |
|-------|------|-----------|
| `hanzi` | string | Karakter/kata Cina (URL-encoded, e.g., `%E5%AD%A6%E4%B9%A0`) |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "entry_001",
    "hanzi": "学",
    "traditional": "學",
    "pinyin": "xué",
    "pinyinTones": ["xué", "xué", "xué"],
    "definitions": [
      "to learn; to study",
      "to imitate; to mimic",
      "learning; knowledge; science"
    ],
    "hskLevel": 1,
    "frequencyRank": 45,
    "pos": ["verb", "noun"],
    "script": "simplified",
    "radical": {
      "char": "子",
      "pinyin": "zǐ",
      "meaning": "child"
    },
    "strokeCount": 8,
    "audioUrl": "/entries/entry_001/audio",
    "examples": [
      {
        "id": "ex_001",
        "chinese": "我在学习中文。",
        "pinyin": "Wǒ zài xuéxí Zhōngwén.",
        "english": "I am learning Chinese.",
        "audioUrl": "/examples/ex_001/audio"
      }
    ],
    "compounds": [
      {
        "id": "entry_002",
        "hanzi": "学生",
        "pinyin": "xué sheng",
        "definition": "student"
      }
    ],
    "related": [
      {
        "id": "entry_003",
        "hanzi": "校",
        "pinyin": "xiào",
        "relation": "component"
      }
    ]
  }
}
```

#### Response `404 Not Found`
```json
{
  "success": false,
  "error": {
    "code": "ENTRY_NOT_FOUND",
    "message": "Entry '学' not found in dictionary."
  }
}
```

---

### `GET /entries/:id/related`
Ambil kata turunan dan kata yang berhubungan.

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "compounds": [...],
    "synonyms": [...],
    "antonyms": [...],
    "etymology": "From 爻 (yáo, lines) + 子 (zǐ, child) + 冖 (mì, cover)."
  }
}
```

---

### `GET /entries/:id/audio`
Stream audio TTS (Text-to-Speech) untuk entri.

#### Query Parameters
| Param | Tipe | Default | Deskripsi |
|-------|------|---------|-----------|
| `voice` | string | `female` | `male` / `female` |
| `speed` | string | `normal` | `slow` / `normal` / `fast` |

#### Response
- `200 OK` — `audio/mpeg` stream
- `404 Not Found` — Audio belum tersedia

---

## 🕐 2. Search History

> **Auth required:** Bearer token di header `Authorization`

### `GET /history`
Ambil riwayat pencarian user.

#### Query Parameters
| Param | Tipe | Default | Deskripsi |
|-------|------|---------|-----------|
| `limit` | integer | `20` | Max `100` |
| `offset` | integer | `0` | — |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "total": 156,
    "items": [
      {
        "id": "hist_001",
        "query": "学习",
        "queryType": "hanzi",
        "resultCount": 4,
        "searchedAt": "2026-04-26T14:30:00Z",
        "clickedEntry": {
          "id": "entry_001",
          "hanzi": "学习"
        }
      }
    ]
  }
}
```

---

### `POST /history`
Simpan pencarian baru ke riwayat.

#### Request Body
```json
{
  "query": "学习",
  "queryType": "hanzi",
  "resultCount": 4,
  "clickedEntryId": "entry_001"
}
```

#### Response `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "hist_002",
    "query": "学习",
    "searchedAt": "2026-04-26T14:35:00Z"
  }
}
```

---

### `DELETE /history/:id`
Hapus satu item riwayat.

#### Response `204 No Content`

### `DELETE /history`
Hapus semua riwayat (bulk delete).

#### Response `204 No Content`

---

## ⭐ 3. Favorites

> **Auth required**

### `GET /favorites`
Daftar kata yang di-*star* oleh user.

#### Query Parameters
| Param | Tipe | Default | Deskripsi |
|-------|------|---------|-----------|
| `limit` | integer | `50` | — |
| `offset` | integer | `0` | — |
| `sort` | string | `added_desc` | `added_asc`, `added_desc`, `hanzi_asc` |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "total": 23,
    "items": [
      {
        "id": "fav_001",
        "entry": {
          "id": "entry_001",
          "hanzi": "学习",
          "pinyin": "xué xí",
          "definitions": ["to study", "to learn"]
        },
        "addedAt": "2026-04-25T10:00:00Z",
        "notes": "HSK 1 must-know"
      }
    ]
  }
}
```

---

### `POST /favorites`
Tambah entri ke favorit.

#### Request Body
```json
{
  "entryId": "entry_001",
  "notes": "HSK 1 must-know"
}
```

#### Response `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "fav_002",
    "entryId": "entry_001",
    "addedAt": "2026-04-26T15:00:00Z"
  }
}
```

#### Response `409 Conflict` (sudah di-favorite)
```json
{
  "success": false,
  "error": {
    "code": "ALREADY_FAVORITED",
    "message": "Entry '学习' is already in favorites."
  }
}
```

---

### `DELETE /favorites/:entryId`
Hapus entri dari favorit.

#### Response `204 No Content`

---

## 📚 4. Word Lists

> **Auth required**

### `GET /wordlists`
Ambil semua koleksi kata milik user.

#### Response `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "list_001",
      "name": "HSK 1 Core",
      "description": "150 kata dasar HSK level 1",
      "color": "#007AFF",
      "icon": "book",
      "entryCount": 150,
      "createdAt": "2026-04-01T00:00:00Z",
      "updatedAt": "2026-04-20T00:00:00Z",
      "isDefault": true
    },
    {
      "id": "list_002",
      "name": "My Travel Words",
      "description": "Kata-kata untuk traveling",
      "color": "#34C759",
      "icon": "plane",
      "entryCount": 24,
      "createdAt": "2026-04-15T00:00:00Z",
      "updatedAt": "2026-04-26T00:00:00Z",
      "isDefault": false
    }
  ]
}
```

---

### `POST /wordlists`
Buat koleksi baru.

#### Request Body
```json
{
  "name": "Business Chinese",
  "description": "Kata-kata untuk konteks bisnis",
  "color": "#FF9500",
  "icon": "briefcase"
}
```

#### Response `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "list_003",
    "name": "Business Chinese",
    "createdAt": "2026-04-26T15:00:00Z"
  }
}
```

---

### `PUT /wordlists/:id`
Update metadata koleksi.

#### Request Body
```json
{
  "name": "Business Chinese (Updated)",
  "description": "Updated description",
  "color": "#5856D6"
}
```

#### Response `200 OK`

---

### `DELETE /wordlists/:id`
Hapus koleksi (beserta semua entri di dalamnya).

#### Response `204 No Content`

---

### `POST /wordlists/:id/entries`
Tambah entri ke koleksi.

#### Request Body
```json
{
  "entryId": "entry_001",
  "notes": "Important for meetings"
}
```

#### Response `201 Created`

---

### `DELETE /wordlists/:id/entries/:entryId`
Hapus entri dari koleksi.

#### Response `204 No Content`

---

## 📷 5. OCR (MVP v2)

> **Auth required**

### `POST /ocr`
Scan karakter Cina dari gambar.

#### Request Body
`multipart/form-data`
| Field | Tipe | Deskripsi |
|-------|------|-----------|
| `image` | file | Gambar (JPEG/PNG, max 5MB) |
| `language` | string | `zh` (default) / `zh+en` |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "text": "我在学习中文。",
    "segments": [
      {
        "text": "我",
        "bbox": [10, 20, 40, 60],
        "confidence": 0.98
      },
      {
        "text": "在",
        "bbox": [45, 20, 75, 60],
        "confidence": 0.97
      }
    ],
    "matchedEntries": [
      {
        "id": "entry_001",
        "hanzi": "学习",
        "bbox": [80, 20, 150, 60]
      }
    ]
  }
}
```

---

## 🎙️ 6. Speech-to-Text (MVP v2)

> **Auth required**

### `POST /speech-to-text`
Konversi audio ke teks.

#### Request Body
`multipart/form-data`
| Field | Tipe | Deskripsi |
|-------|------|-----------|
| `audio` | file | File audio (MP3/WAV, max 10MB) |
| `language` | string | `zh` (default) / `zh-CN` / `zh-TW` |

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "text": "你好，我在学习中文。",
    "pinyin": "Nǐ hǎo, wǒ zài xuéxí Zhōngwén.",
    "confidence": 0.94,
    "matchedEntries": [
      {
        "id": "entry_001",
        "hanzi": "学习",
        "startIndex": 7,
        "endIndex": 9
      }
    ]
  }
}
```

---

## 🔐 7. Authentication

### `POST /auth/register`
Registrasi user baru.

#### Request Body
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "displayName": "ChineseLearner99"
}
```

#### Response `201 Created`
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "usr_001",
      "email": "user@example.com",
      "displayName": "ChineseLearner99",
      "createdAt": "2026-04-26T15:00:00Z"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIs...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
      "expiresIn": 3600
    }
  }
}
```

---

### `POST /auth/login`
Login user.

#### Request Body
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "user": { ... },
    "tokens": { ... }
  }
}
```

#### Response `401 Unauthorized`
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Email or password is incorrect."
  }
}
```

---

### `GET /auth/me`
Ambil profil user saat ini.

#### Headers
```
Authorization: Bearer <access_token>
```

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "usr_001",
    "email": "user@example.com",
    "displayName": "ChineseLearner99",
    "avatarUrl": null,
    "preferences": {
      "defaultScript": "simplified",
      "ttsVoice": "female",
      "ttsSpeed": "normal",
      "theme": "system"
    },
    "stats": {
      "totalSearches": 156,
      "totalFavorites": 23,
      "totalLists": 3,
      "streakDays": 7
    }
  }
}
```

---

### `POST /auth/refresh`
Refresh access token menggunakan refresh token.

#### Request Body
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### Response `200 OK`
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": 3600
  }
}
```

---

## ⚠️ Error Response Format

Semua error mengikuti format konsisten:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE_SNAKE_CASE",
    "message": "Human-readable error description.",
    "details": {},
    "timestamp": "2026-04-26T15:00:00Z",
    "requestId": "req_abc123"
  }
}
```

### Kode Error Umum
| Kode | HTTP Status | Deskripsi |
|------|-------------|-----------|
| `BAD_REQUEST` | 400 | Parameter tidak valid |
| `UNAUTHORIZED` | 401 | Token tidak valid atau expired |
| `FORBIDDEN` | 403 | Tidak punya izin akses resource |
| `NOT_FOUND` | 404 | Resource tidak ditemukan |
| `CONFLICT` | 409 | Resource sudah ada (duplicate) |
| `RATE_LIMITED` | 429 | Terlalu banyak request |
| `INTERNAL_ERROR` | 500 | Error server internal |

---

## 📊 Rate Limiting

| Endpoint Group | Limit | Window |
|----------------|-------|--------|
| Search (`/entries/*`) | 100 req | 1 menit |
| Auth (`/auth/*`) | 10 req | 1 menit |
| OCR (`/ocr`) | 20 req | 1 menit |
| Speech-to-Text (`/speech-to-text`) | 20 req | 1 menit |
| Lainnya | 200 req | 1 menit |

Header response:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1714143600
```

---

## 🔐 Autentikasi

Gunakan **Bearer Token** di setiap request yang memerlukan auth:

```
Authorization: Bearer <access_token>
```

Token expired? Gunakan `/auth/refresh` untuk mendapatkan access token baru tanpa login ulang.

---

*Dokumen ini akan diperbarui seiring penambahan endpoint di iterasi berikutnya.*
