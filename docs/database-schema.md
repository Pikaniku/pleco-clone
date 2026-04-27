# 🗄️ DATABASE SCHEMA — Pleco Clone

> Skema database relasional untuk aplikasi kamus Cina-Inggris.  
> Dirancang untuk **PostgreSQL** (primary) dengan dukungan **full-text search** dan **JSONB** untuk fleksibilitas metadata.

---

## 📐 Diagram Relasi (ERD)

```
┌─────────────────┐       ┌──────────────────┐       ┌─────────────────┐
│    entries      │       │   definitions    │       │    examples     │
├─────────────────┤       ├──────────────────┤       ├─────────────────┤
│ PK id           │◄──────┤ PK id            │       │ PK id           │
│    hanzi        │  1:M  │ FK entry_id      │       │ FK entry_id     │
│    traditional  │       │    definition    │       │    chinese      │
│    pinyin       │       │    pos           │       │    pinyin       │
│    pinyin_tones │       │    order_index   │       │    english      │
│    hsk_level    │       └──────────────────┘       │    audio_url    │
│    freq_rank    │                                  │    order_index  │
│    stroke_count │       ┌──────────────────┐       └─────────────────┘
│    radical_id   │◄──────┤    radicals      │
│    script       │  M:1  ├──────────────────┤       ┌─────────────────┐
│    audio_url    │       │ PK id            │       │   compounds     │
│    created_at   │       │    char          │       ├─────────────────┤
│    updated_at   │       │    pinyin        │       │ PK id           │
└─────────────────┘       │    meaning       │       │ FK entry_id     │
                          │    stroke_count  │       │ FK compound_id  │
                          └──────────────────┘       │    order_index  │
                                                     └─────────────────┘
┌─────────────────┐       ┌──────────────────┐       ┌─────────────────┐
│     users       │       │   word_lists     │       │ word_list_entries│
├─────────────────┤       ├──────────────────┤       ├─────────────────┤
│ PK id           │◄──────┤ PK id            │◄──────┤ PK id           │
│    email        │  1:M  │ FK user_id       │  1:M  │ FK list_id      │
│    password_hash│       │    name          │       │ FK entry_id     │
│    display_name │       │    description   │       │    notes        │
│    avatar_url   │       │    color         │       │    added_at     │
│    preferences  │       │    icon          │       └─────────────────┘
│    created_at   │       │    is_default    │
│    updated_at   │       │    created_at    │       ┌─────────────────┐
└─────────────────┘       └──────────────────┘       │   favorites     │
                                                     ├─────────────────┤
┌─────────────────┐                                  │ PK id           │
│ search_history  │                                  │ FK user_id      │
├─────────────────┤                                  │ FK entry_id     │
│ PK id           │                                  │    notes        │
│ FK user_id      │                                  │    added_at     │
│    query        │                                  └─────────────────┘
│    query_type   │
│    result_count │       ┌──────────────────┐
│    clicked_id   │       │   audio_cache    │
│    searched_at  │       ├──────────────────┤
└─────────────────┘       │ PK id            │
                          │ FK entry_id      │
                          │    voice_type    │
                          │    speed         │
                          │    file_path     │
                          │    created_at    │
                          └──────────────────┘
```

---

## 📋 Tabel Detail

### 1. `entries` — Entri Kamus Utama

Tabel inti yang menyimpan setiap karakter/kata Cina.

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK`, `DEFAULT gen_random_uuid()` | ID unik entri |
| `hanzi` | `VARCHAR(50)` | `NOT NULL`, `UNIQUE` | Karakter/kata Cina (simplified) |
| `traditional` | `VARCHAR(50)` | `NULL` | Versi traditional (kalau berbeda) |
| `pinyin` | `VARCHAR(100)` | `NOT NULL` | Pinyin dengan tone marks |
| `pinyin_tones` | `JSONB` | `NULL` | Array pinyin per karakter: `["xué", "xí"]` |
| `hsk_level` | `SMALLINT` | `NULL`, `CHECK (1-6)` | Level HSK (1–6) |
| `frequency_rank` | `INTEGER` | `NULL` | Peringkat frekuensi penggunaan (1 = paling umum) |
| `stroke_count` | `SMALLINT` | `NULL` | Jumlah stroke karakter |
| `radical_id` | `UUID` | `FK → radicals.id`, `NULL` | Referensi radical |
| `script` | `VARCHAR(20)` | `DEFAULT 'simplified'` | `simplified` / `traditional` / `both` |
| `audio_url` | `VARCHAR(255)` | `NULL` | URL file audio TTS |
| `etymology` | `TEXT` | `NULL` | Penjelasan etimologi |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Waktu pembuatan |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Waktu update terakhir |

#### Index
```sql
CREATE UNIQUE INDEX idx_entries_hanzi ON entries(hanzi);
CREATE INDEX idx_entries_hsk ON entries(hsk_level);
CREATE INDEX idx_entries_freq ON entries(frequency_rank);
CREATE INDEX idx_entries_pinyin ON entries USING gin (pinyin gin_trgm_ops);
```

#### Contoh Data
| id | hanzi | traditional | pinyin | hsk_level | freq_rank | stroke_count |
|----|-------|-------------|--------|-----------|-----------|--------------|
| `entry_001` | 学 | 學 | xué | 1 | 45 | 8 |
| `entry_002` | 学习 | 學習 | xué xí | 1 | 87 | — |
| `entry_003` | 学生 | 學生 | xué sheng | 1 | 92 | — |

---

### 2. `definitions` — Definisi Entri

Setiap entri bisa punya **banyak definisi** (1:N).

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik definisi |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Referensi entri |
| `definition` | `TEXT` | `NOT NULL` | Teks definisi dalam English |
| `pos` | `VARCHAR(30)` | `NULL` | Part of speech: `verb`, `noun`, `adj`, `adv`, `idiom`, `measure` |
| `order_index` | `SMALLINT` | `DEFAULT 0` | Urutan tampil definisi |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Contoh Data
| id | entry_id | definition | pos | order_index |
|----|----------|------------|-----|-------------|
| `def_001` | `entry_001` | to learn; to study | verb | 0 |
| `def_002` | `entry_001` | to imitate; to mimic | verb | 1 |
| `def_003` | `entry_001` | learning; knowledge | noun | 2 |

---

### 3. `examples` — Contoh Kalimat

Contoh penggunaan untuk setiap entri.

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik contoh |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Referensi entri |
| `chinese` | `TEXT` | `NOT NULL` | Kalimat dalam bahasa Cina |
| `pinyin` | `TEXT` | `NOT NULL` | Pinyin kalimat lengkap |
| `english` | `TEXT` | `NOT NULL` | Terjemahan English |
| `audio_url` | `VARCHAR(255)` | `NULL` | URL audio kalimat |
| `order_index` | `SMALLINT` | `DEFAULT 0` | Urutan tampil |
| `source` | `VARCHAR(100)` | `NULL` | Sumber kalimat (e.g., "HSK 1 Textbook") |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Contoh Data
| id | entry_id | chinese | pinyin | english |
|----|----------|---------|--------|---------|
| `ex_001` | `entry_001` | 我在学习中文。 | Wǒ zài xuéxí Zhōngwén. | I am learning Chinese. |
| `ex_002` | `entry_001` | 他学习很努力。 | Tā xuéxí hěn nǔlì. | He studies very hard. |

---

### 4. `radicals` — Radikal / Buku Shou

Informasi tentang radical Cina.

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik radical |
| `char` | `VARCHAR(10)` | `NOT NULL`, `UNIQUE` | Karakter radical |
| `pinyin` | `VARCHAR(50)` | `NOT NULL` | Pinyin radical |
| `meaning` | `VARCHAR(100)` | `NULL` | Arti radical dalam English |
| `stroke_count` | `SMALLINT` | `NOT NULL` | Jumlah stroke radical |
| `variant` | `VARCHAR(10)` | `NULL` | Varian bentuk radical (kalau ada) |
| `position` | `VARCHAR(20)` | `NULL` | Posisi: `left`, `right`, `top`, `bottom`, `enclosure` |

#### Contoh Data
| id | char | pinyin | meaning | stroke_count |
|----|------|--------|---------|--------------|
| `rad_001` | 子 | zǐ | child | 3 |
| `rad_002` | 水 | shuǐ | water | 4 |
| `rad_003` | 心 | xīn | heart | 4 |

---

### 5. `compounds` — Kata Turunan

Relasi many-to-many self-referencing pada `entries`.

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik relasi |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Kata induk |
| `compound_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Kata turunan |
| `order_index` | `SMALLINT` | `DEFAULT 0` | Urutan tampil |

> **Constraint:** `entry_id != compound_id` (prevent self-reference)

#### Contoh Data
| id | entry_id | compound_id | order_index |
|----|----------|-------------|-------------|
| `cmp_001` | `entry_001` (学) | `entry_002` (学习) | 0 |
| `cmp_002` | `entry_001` (学) | `entry_003` (学生) | 1 |

---

### 6. `users` — Data Pengguna

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik user |
| `email` | `VARCHAR(255)` | `NOT NULL`, `UNIQUE` | Email login |
| `password_hash` | `VARCHAR(255)` | `NOT NULL` | Hash password (bcrypt) |
| `display_name` | `VARCHAR(100)` | `NOT NULL` | Nama tampilan |
| `avatar_url` | `VARCHAR(255)` | `NULL` | URL foto profil |
| `preferences` | `JSONB` | `DEFAULT '{}'` | Preferensi user (lihat bawah) |
| `last_login_at` | `TIMESTAMPTZ` | `NULL` | Waktu login terakhir |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Struktur `preferences` (JSONB)
```json
{
  "defaultScript": "simplified",
  "ttsVoice": "female",
  "ttsSpeed": "normal",
  "theme": "system",
  "dailyWordEnabled": true,
  "dailyWordTime": "09:00",
  "showPinyin": true,
  "showEnglish": true
}
```

---

### 7. `favorites` — Kata Tersimpan

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik |
| `user_id` | `UUID` | `FK → users.id`, `ON DELETE CASCADE` | Pemilik |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Entri yang di-star |
| `notes` | `TEXT` | `NULL` | Catatan user |
| `added_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Waktu ditambahkan |

#### Unique Constraint
```sql
ALTER TABLE favorites ADD CONSTRAINT uniq_user_entry 
  UNIQUE (user_id, entry_id);
```

---

### 8. `word_lists` — Koleksi Kata

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik koleksi |
| `user_id` | `UUID` | `FK → users.id`, `ON DELETE CASCADE` | Pemilik |
| `name` | `VARCHAR(100)` | `NOT NULL` | Nama koleksi |
| `description` | `TEXT` | `NULL` | Deskripsi |
| `color` | `VARCHAR(7)` | `DEFAULT '#007AFF'` | Warna koleksi (hex) |
| `icon` | `VARCHAR(50)` | `DEFAULT 'book'` | Nama ikon |
| `is_default` | `BOOLEAN` | `DEFAULT false` | Koleksi bawaan (tidak bisa dihapus) |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Contoh Data
| id | user_id | name | description | color | is_default |
|----|---------|------|-------------|-------|------------|
| `list_001` | `usr_001` | HSK 1 Core | 150 kata dasar | `#007AFF` | true |
| `list_002` | `usr_001` | Travel Words | Kata traveling | `#34C759` | false |

---

### 9. `word_list_entries` — Entri dalam Koleksi

Junction table untuk relasi many-to-many antara `word_lists` dan `entries`.

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik |
| `list_id` | `UUID` | `FK → word_lists.id`, `ON DELETE CASCADE` | Referensi koleksi |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Referensi entri |
| `notes` | `TEXT` | `NULL` | Catatan per entri dalam koleksi |
| `mastery_level` | `SMALLINT` | `DEFAULT 0`, `CHECK (0-5)` | Tingkat penguasaan (SRS): 0=baru, 5=master |
| `review_count` | `INTEGER` | `DEFAULT 0` | Jumlah kali review |
| `last_reviewed_at` | `TIMESTAMPTZ` | `NULL` | Review terakhir |
| `next_review_at` | `TIMESTAMPTZ` | `NULL` | Review berikutnya (SRS) |
| `added_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Unique Constraint
```sql
ALTER TABLE word_list_entries ADD CONSTRAINT uniq_list_entry 
  UNIQUE (list_id, entry_id);
```

---

### 10. `search_history` — Riwayat Pencarian

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik |
| `user_id` | `UUID` | `FK → users.id`, `ON DELETE CASCADE` | Pemilik |
| `query` | `VARCHAR(200)` | `NOT NULL` | Kata kunci pencarian |
| `query_type` | `VARCHAR(20)` | `NULL` | Tipe query: `hanzi`, `pinyin`, `english` |
| `result_count` | `INTEGER` | `NULL` | Jumlah hasil ditemukan |
| `clicked_entry_id` | `UUID` | `FK → entries.id`, `NULL` | Entri yang diklik (kalau ada) |
| `searched_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Waktu pencarian |

#### Index
```sql
CREATE INDEX idx_search_history_user ON search_history(user_id, searched_at DESC);
```

---

### 11. `audio_cache` — Cache Audio TTS

| Kolom | Tipe | Constraints | Deskripsi |
|-------|------|-------------|-----------|
| `id` | `UUID` | `PK` | ID unik |
| `entry_id` | `UUID` | `FK → entries.id`, `ON DELETE CASCADE` | Referensi entri |
| `voice_type` | `VARCHAR(20)` | `DEFAULT 'female'` | `male` / `female` |
| `speed` | `VARCHAR(20)` | `DEFAULT 'normal'` | `slow` / `normal` / `fast` |
| `file_path` | `VARCHAR(500)` | `NOT NULL` | Path file audio di storage |
| `file_size` | `INTEGER` | `NULL` | Ukuran file (bytes) |
| `duration_ms` | `INTEGER` | `NULL` | Durasi audio (ms) |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | — |

#### Unique Constraint
```sql
ALTER TABLE audio_cache ADD CONSTRAINT uniq_audio_cache 
  UNIQUE (entry_id, voice_type, speed);
```

---

## 🔍 Full-Text Search

Gunakan PostgreSQL `tsvector` untuk pencarian cepat di kolom `hanzi`, `pinyin`, dan `definitions`.

### Materialized View (Recommended)
```sql
CREATE MATERIALIZED VIEW search_index AS
SELECT 
  e.id AS entry_id,
  e.hanzi,
  e.pinyin,
  e.traditional,
  e.hsk_level,
  e.frequency_rank,
  string_agg(d.definition, ' ') AS definitions_text,
  to_tsvector('simple', 
    coalesce(e.hanzi, '') || ' ' ||
    coalesce(e.pinyin, '') || ' ' ||
    coalesce(e.traditional, '') || ' ' ||
    coalesce(string_agg(d.definition, ' '), '')
  ) AS search_vector
FROM entries e
LEFT JOIN definitions d ON d.entry_id = e.id
GROUP BY e.id;

CREATE INDEX idx_search_vector ON search_index USING gin(search_vector);

-- Refresh setelah bulk insert/update
REFRESH MATERIALIZED VIEW CONCURRENTLY search_index;
```

### Query Pencarian
```sql
SELECT entry_id, hanzi, pinyin, definitions_text
FROM search_index
WHERE search_vector @@ plainto_tsquery('simple', '学习')
ORDER BY frequency_rank ASC NULLS LAST
LIMIT 20;
```

---

## 🔒 Keamanan & Constraint

### Row Level Security (RLS) — untuk tabel user-specific
```sql
-- Enable RLS
ALTER TABLE favorites ENABLE ROW LEVEL SECURITY;
ALTER TABLE word_lists ENABLE ROW LEVEL SECURITY;
ALTER TABLE search_history ENABLE ROW LEVEL SECURITY;

-- Policy: user hanya bisa lihat data sendiri
CREATE POLICY user_isolation ON favorites
  FOR ALL
  USING (user_id = current_setting('app.current_user_id')::UUID);
```

### Trigger untuk `updated_at`
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_entries_updated_at BEFORE UPDATE ON entries
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_word_lists_updated_at BEFORE UPDATE ON word_lists
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

## 📊 Estimasi Ukuran Data (MVP)

| Tabel | Estimasi Baris | Ukuran per Baris | Total |
|-------|---------------|------------------|-------|
| `entries` | ~100,000 | ~500 bytes | ~50 MB |
| `definitions` | ~300,000 | ~300 bytes | ~90 MB |
| `examples` | ~500,000 | ~500 bytes | ~250 MB |
| `radicals` | ~214 | ~200 bytes | negligible |
| `compounds` | ~200,000 | ~50 bytes | ~10 MB |
| `users` | ~10,000 | ~1 KB | ~10 MB |
| `favorites` | ~50,000 | ~200 bytes | ~10 MB |
| `word_lists` | ~20,000 | ~300 bytes | ~6 MB |
| `word_list_entries` | ~200,000 | ~150 bytes | ~30 MB |
| `search_history` | ~500,000 | ~200 bytes | ~100 MB |
| `audio_cache` | ~50,000 | ~200 bytes | ~10 MB |
| **TOTAL** | — | — | **~566 MB** |

---

## 🔄 Migration Strategy

### Seed Data (Dictionary)
Gunakan file SQL atau script Python untuk import data dari sumber open-source:
- **CC-CEDICT** (Creative Commons CEDICT) — ~100k entri
- **HSK Word Lists** — official HSK 1–6 vocabulary
- **Make Me A Hanzi** — stroke order & etymology data

### Urutan Migration
1. `radicals` — tanpa FK
2. `entries` — FK ke `radicals`
3. `definitions` — FK ke `entries`
4. `examples` — FK ke `entries`   
5. `compounds` — FK ke `entries` (self-ref)
6. `users` — independent
7. `favorites` — FK ke `users`, `entries`
8. `word_lists` — FK ke `users`
9. `word_list_entries` — FK ke `word_lists`, `entries`
10. `search_history` — FK ke `users`, `entries`
11. `audio_cache` — FK ke `entries`
12. `search_index` — materialized view

---

*Skema ini dirancang untuk scalable dari MVP hingga production. Sesuaikan index dan partitioning saat data bertumbuh.*
