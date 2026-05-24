# 📚 CHEAT SHEET SEMESTER 6 — Sistem Pembangkit Energi Listrik
**Berdasarkan format catatan kuliah Smt.6 | Dosen: [sesuai silabus]**

---

## 📋 CARA MENULIS CATATAN KULIAH (Format Referensi)

Format penulisan yang benar mengikuti pola catatan kuliah akademik:

```
Pertemuan-[N] ([tanggal])
[Topik Utama]

[Sub-topik 1]
  - Poin A
  - Poin B

[Sub-topik 2]
  [Rumus atau definisi]
  → [penjelasan singkat]
```

**Aturan format:**
- Tulis **Pertemuan** + nomor + tanggal di baris pertama
- Gunakan **huruf kapital** untuk judul utama
- Gunakan **tanda panah (→)** untuk keterangan/penjelasan
- Gunakan **titik dua (:)** untuk mendefinisikan istilah
- Gunakan **kurung siku []** atau **spasi indent** untuk sub-poin
- Tulis rumus di baris terpisah, rata tengah atau rata kiri
- Singkatan yang konsisten: PLTS, PLTB, PLTP, dll.

---

## ═══════════════════════════════════
## PERTEMUAN 1 — Pengantar Pembangkit Tenaga Listrik
## ═══════════════════════════════════

### 🎯 Sistem Penilaian
| Komponen | Bobot |
|----------|-------|
| Tugas | 10% |
| Kehadiran/Quiz | 5% |
| UTS | 10% |
| UAS | 20% |
| Studi Kasus | **55%** |

> ⚠️ Perizinan: **alpha maks. 4×**, izin tanpa surat maks. 2×

---

### ⚡ Pembangkit Tenaga Listrik (Power Plant)

**Klasifikasi:**

```
KONVENSIONAL                    NON-KONVENSIONAL (EBT)
─────────────────               ──────────────────────
• Steam Engine                  • PLTS (Surya)
• Steam Turbine                 • PLTB (Angin/Bayu)
• Diesel Generator              • PLTP (Panas Bumi)
• Gas Turbine (PLTG)            • PLTAir (Hydro)
• PLTU (Uap)                    • PLTGL (Gelombang Laut)
• PLTGU (Gas-Uap Combined)      • PLTBm (Biomassa)
• PLTA (Air/Hydro)              • PLTBg (Biogas)
• PLTN (Nuklir)
```

---

### 🔄 Sistem Konversi Energi

```
Energi Primer → Energi Mekanik → Energi Listrik
    (bahan          (turbin/         (generator)
    bakar)          rotor)
```

**Komponen utama sistem pembangkit:**
1. **Prime Mover** — penggerak utama (turbin, engine)
2. **Generator** — konverter energi mekanik → listrik
3. **Transformer** — penaik/penurun tegangan
4. **Switchgear** — proteksi & kontrol
5. **Sistem Eksitasi** — suplai medan magnet generator

---

## ═══════════════════════════════════
## PERTEMUAN 2 — PLTU (Pembangkit Listrik Tenaga Uap)
## ═══════════════════════════════════

### 🔥 Siklus Rankine (PLTU)

```
    ┌─────────────┐
    │   BOILER    │  ← Bahan bakar (batu bara, gas, minyak)
    └──────┬──────┘
           │ Uap bertekanan tinggi (T↑, P↑)
    ┌──────▼──────┐
    │   TURBIN    │  → Energi mekanik (shaft rotation)
    └──────┬──────┘
           │ Shaft → Generator
    ┌──────▼──────┐
    │  KONDENSER  │  ← Pendingin (air sungai/laut/menara)
    └──────┬──────┘
           │ Air kondensat
    ┌──────▼──────┐
    │    POMPA    │  → Kembali ke Boiler
    └─────────────┘
```

**Rumus Efisiensi Termal Rankine:**
```
η_rankine = W_net / Q_in

W_net = (h₁ - h₂) - (h₄ - h₃)
      = W_turbin - W_pompa

Q_in  = h₁ - h₄  (kalor yang diserap di boiler)
```

**Notasi:**
- h₁ = entalpi uap masuk turbin (kJ/kg)
- h₂ = entalpi uap keluar turbin
- h₃ = entalpi air masuk pompa
- h₄ = entalpi air keluar pompa / masuk boiler

### 📊 Parameter Operasi PLTU Tipikal

| Parameter | Nilai Tipikal |
|-----------|---------------|
| Tekanan uap | 120–250 bar |
| Temperatur uap | 500–600°C |
| Efisiensi termal | 33–45% |
| Kapasitas Indonesia | 500 MW – 2.000 MW/unit |

---

## ═══════════════════════════════════
## PERTEMUAN 3 — PLTG & PLTGU
## ═══════════════════════════════════

### 🔥 Siklus Brayton (PLTG)

```
UDARA → [KOMPRESOR] → [RUANG BAKAR] → [TURBIN GAS] → EXHAUST
                      ↑ Bahan bakar
                        (gas/solar)
```

**Rumus Efisiensi Brayton Ideal:**
```
η_brayton = 1 - (1 / r_p^((γ-1)/γ))

r_p  = rasio tekanan (P₂/P₁)
γ    = rasio kalor spesifik udara = 1.4
```

**Efisiensi praktis PLTG: 25–35%**

---

### ⚡ PLTGU — Combined Cycle Gas Turbine (CCGT)

```
Gas Turbine → Generator 1 → Listrik
     ↓
  HRSG (Heat Recovery Steam Generator)
     ↓ Uap panas buang
Steam Turbine → Generator 2 → Listrik
```

**Keunggulan PLTGU:**
- Efisiensi total: **55–62%** (jauh lebih tinggi dari PLTU/PLTG saja)
- Start-up cepat
- Emisi CO₂ lebih rendah vs batu bara
- Fleksibel untuk beban puncak

**Rumus Efisiensi Combined Cycle:**
```
η_cc = η_GT + η_ST × (1 - η_GT)
```

---

## ═══════════════════════════════════
## PERTEMUAN 4 — PLTA (Pembangkit Listrik Tenaga Air)
## ═══════════════════════════════════

### 💧 Prinsip Dasar PLTA

```
Energi Potensial Air → Turbin Air → Generator → Listrik

P = ρ × g × Q × H × η

P   = Daya (Watt)
ρ   = massa jenis air = 1.000 kg/m³
g   = gravitasi = 9.81 m/s²
Q   = debit air (m³/s)
H   = head/tinggi jatuh efektif (m)
η   = efisiensi sistem (0.75–0.92)
```

### 🔧 Jenis Turbin Air

| Turbin | Head (m) | Tipe Aliran | Contoh Lokasi |
|--------|----------|-------------|---------------|
| **Pelton** | > 300 m | Impuls | Saguling, Cirata |
| **Francis** | 10–300 m | Reaksi campur | Jatiluhur |
| **Kaplan** | < 30 m | Reaksi aksial | Sungai besar |
| **Crossflow** | 2–200 m | Impuls-Reaksi | Mikro hidro |

### 📊 Klasifikasi PLTA berdasarkan kapasitas:

```
Piko Hidro    : < 5 kW
Mikro Hidro   : 5 kW – 100 kW
Mini Hidro    : 100 kW – 1 MW
Kecil         : 1 MW – 10 MW
Menengah      : 10 MW – 100 MW
Besar         : > 100 MW
```

---

## ═══════════════════════════════════
## PERTEMUAN 5 — PLTS (Pembangkit Listrik Tenaga Surya)
## ═══════════════════════════════════

### ☀️ Efek Fotovoltaik (Photovoltaic Effect)

Ketika foton menumbuk sel surya semikonduktor (Si p-n junction):
- Elektron tereksitasi → arus DC
- Tegangan tipikal 1 sel: **0.5–0.6 V**
- Arus tipikal: bergantung luas sel & irradiance

### 📐 Rumus-Rumus PLTS

**1. Energi Harian:**
```
E = P × PSH × PR

E   = Energi harian (kWh)
P   = Kapasitas terpasang (kWp)
PSH = Peak Sun Hours = GHI (jam/hari)
PR  = Performance Ratio (0.70–0.85)
```

**2. Koreksi Suhu:**
```
ΔP/P = γ × (T_cell - T_STC)

γ    = koef. suhu Pmax (%/°C), biasanya -0.35 sampai -0.45
T_cell = suhu sel aktual
T_STC  = 25°C (Standard Test Condition)
```

**3. Suhu Sel (NOCT Model):**
```
T_cell = T_ambient + (NOCT - 20) / 800 × G

NOCT = Nominal Operating Cell Temperature (°C)
G    = Irradiance (W/m²)
```

**4. Indikator Kinerja (IEC 61724):**

| Indikator | Rumus | Satuan |
|-----------|-------|--------|
| Reference Yield (Yr) | GHI / 1.0 | h/hari |
| System Yield (Yf) | E_AC / P_rated | kWh/kWp/hari |
| **Performance Ratio (PR)** | **Yf / Yr** | **—** |
| Capacity Factor (CF) | E_annual / (P × 8760) | % |
| Specific Production (SP) | E_annual / P_rated | kWh/kWp/thn |

### 🗺️ Data Indonesia (Global Solar Atlas v2.13)

| Lokasi | GHI (kWh/m²/hari) | PVOUT (kWh/kWp/thn) | CF |
|--------|-------------------|---------------------|-----|
| Jakarta | 4.50 | 1.319,6 | 15.1% |
| Surabaya | 5.36 | 1.569,6 | 17.9% |
| **Kupang, NTT** | **5.72** | **1.689,5** | **19.3%** |
| Rata-rata Indonesia | 4.62 | ~1.339 | ~15.3% |

### 🔧 Komponen Sistem PLTS

```
PV MODULE → DC Combiner → INVERTER → AC Panel → PLN Grid
                ↑                ↑
           String Fuse      MPPT Controller
               ↕                ↕
          DC Disconnect    Monitoring System
```

**Tipe Sistem:**
- **On-grid (Grid-tied):** Terhubung PLN, tidak butuh baterai
- **Off-grid (Stand-alone):** Baterai, untuk daerah terpencil
- **Hybrid:** Kombinasi on-grid + baterai + genset

---

## ═══════════════════════════════════
## PERTEMUAN 6 — PLTB (Pembangkit Listrik Tenaga Bayu)
## ═══════════════════════════════════

### 💨 Rumus-Rumus PLTB

**1. Daya Angin Teoritis:**
```
P_angin = ½ × ρ × A × v³

ρ = kerapatan udara (kg/m³)
  → Standar: 1.225 kg/m³ (15°C, muka laut)
  → Tropis panas Indonesia: ~1.18–1.20 kg/m³

A = π × (D/2)²   [luas sapuan rotor, m²]
v = kecepatan angin (m/s)
```

**2. Batas Betz (Betz Limit):**
```
P_max = 16/27 × P_angin = 0.593 × P_angin

→ Tidak ada turbin yang bisa mengekstrak >59.3% energi angin
→ Turbin modern: Cp = 0.35–0.48 (75–80% dari batas Betz)
```

**3. Daya Keluaran Turbin:**
```
P_out = Cp × P_angin × η_mekanik × η_elektrik

P_out = Cp × ½ × ρ × A × v³ × η
```

**4. Koreksi Ketinggian (Hukum Hellmann / Power Law):**
```
v₂ = v₁ × (h₂/h₁)^α

v₁ = kecepatan angin di ketinggian referensi (biasanya 10 m)
v₂ = kecepatan angin di ketinggian hub turbin
h₁ = ketinggian pengukuran (m)
h₂ = ketinggian hub (m)
α  = Hellmann exponent (koefisien kekasaran):
```

| Tipe Permukaan | α |
|----------------|---|
| Permukaan laut / pantai terbuka | 0.10 |
| Padang rumput / sawah | 0.14 |
| Perkebunan jarang | 0.16 |
| Pinggiran kota | 0.20 |
| Hutan lebat | 0.25–0.33 |

**5. Karakteristik Operasi Turbin:**
```
v < v_ci           → Turbin MATI (below cut-in)
v_ci ≤ v < v_rated → Daya naik kubik: P = P_r × [(v-v_ci)/(v_r-v_ci)]³
v_rated ≤ v < v_co → Daya PENUH = P_rated (pitch control)
v ≥ v_co           → Turbin MATI / emergency stop
```

**Nilai tipikal:**
- Cut-in speed (v_ci): **2.5–4 m/s**
- Rated speed (v_rated): **10–15 m/s**
- Cut-out speed (v_co): **20–28 m/s**

### 🏗️ Komponen Turbin Angin HAWT

```
         ← BLADE (3 sudu) →
              ↕
           HUB/ROTOR
              ↕
          MAIN SHAFT
              ↕
          GEARBOX  ← (beberapa turbin modern: direct drive, tanpa gearbox)
              ↕
          GENERATOR
              ↕ kabel di dalam tiang
           TOWER (Menara)
              ↕
         FOUNDATION
```

**Komponen Nacelle:**
- Main bearing, shaft, gearbox
- Generator (synchronous/asynchronous)
- Power converter (untuk variable speed)
- Yaw system (putar nacelle ikuti arah angin)
- Brake system (rem mekanik/aerodinamis)
- SCADA/monitoring

### 🌬️ Potensi Angin Indonesia

| Wilayah | Kec. Angin (m/s) | Potensi |
|---------|-----------------|---------|
| NTT (Sidrap, Flores) | 5.5–8.0 | ⭐⭐⭐⭐⭐ Sangat Baik |
| Sulawesi Selatan | 4.5–6.5 | ⭐⭐⭐⭐ Baik |
| Jawa Pesisir | 3.5–5.0 | ⭐⭐⭐ Sedang |
| Papua Utara | 4.0–6.0 | ⭐⭐⭐⭐ Baik |
| Kalimantan | 2.5–4.0 | ⭐⭐ Rendah |

---

## ═══════════════════════════════════
## PERTEMUAN 7 — PLTP (Pembangkit Listrik Tenaga Panas Bumi)
## ═══════════════════════════════════

### 🌋 Sumber Daya Panas Bumi

```
Magma (>1000°C) → memanaskan air tanah →
Reservoir geothermal (150–350°C) →
Sumur produksi → Steam separator → Turbin → Generator
```

**Tipe sistem PLTP:**
1. **Dry Steam** — uap langsung ke turbin (Kamojang, Darajat)
2. **Flash Steam** — air panas di-flash menjadi uap (Wayang Windu)
3. **Binary Cycle** — fluida panas bumi → penukar kalor → fluida kerja organik (ORC)

### 📊 Data Panas Bumi Indonesia

```
Potensi total: ~23.966 MWe (terbesar ke-2 dunia)
Terpasang: ~2.600 MWe (2024)
Lokasi utama: Sumatera, Jawa, Sulawesi, Maluku, NTT
```

**Rumus Daya PLTP:**
```
P = ṁ_steam × (h_in - h_out) × η_turbin

ṁ_steam = laju aliran massa uap (kg/s)
h_in    = entalpi uap masuk turbin (kJ/kg)
h_out   = entalpi uap keluar turbin (kJ/kg)
η       = efisiensi turbin (0.80–0.90)
```

---

## ═══════════════════════════════════
## PERTEMUAN 8 — Sistem Kelistrikan & Grid
## ═══════════════════════════════════

### ⚡ Komponen Sistem Tenaga Listrik

```
PEMBANGKIT → STEP-UP TRAFO → TRANSMISI (HV) → STEP-DOWN →
DISTRIBUSI (MV) → STEP-DOWN → KONSUMEN (LV)

HV: 70kV, 150kV, 500kV (transmisi)
MV: 6kV, 20kV (distribusi primer)
LV: 380V/220V (distribusi sekunder/konsumen)
```

### 📐 Rumus Dasar Sistem Tenaga

**Daya:**
```
P  = V × I × cos φ       [Watt, Daya Aktif]
Q  = V × I × sin φ       [VAR, Daya Reaktif]
S  = V × I               [VA, Daya Semu]
S² = P² + Q²

cos φ = Power Factor (PF)
      Ideal: PF = 1.0
      Praktis PLN: PF ≥ 0.85 (industri)
```

**3-Phase:**
```
P_3φ = √3 × V_L × I_L × cos φ
     = 3 × V_φ × I_φ × cos φ
```

**Energi:**
```
E = P × t   [kWh, jika P dalam kW dan t dalam jam]
```

### 🔄 Load Factor & Capacity Factor

```
Load Factor (LF) = Beban rata-rata / Beban puncak

Capacity Factor (CF) = E_aktual / (P_nominal × 8760 jam)
                     = Jam operasi ekuivalen / 8760

Plant Load Factor (PLF) = E_aktual_setahun / E_maksimum_setahun
```

---

## ═══════════════════════════════════
## PERTEMUAN 9 — Analisis Ekonomi Pembangkit
## ═══════════════════════════════════

### 💰 Biaya Pembangkitan Listrik

**LCOE (Levelized Cost of Energy):**
```
LCOE = (Investasi + O&M + Bahan Bakar) / Total Energi Produksi

Satuan: Rp/kWh atau USD/kWh

LCOE Indonesia (estimasi 2024):
• PLTU batu bara: Rp 800–1.200/kWh
• PLTG/PLTGU  : Rp 1.000–1.500/kWh
• PLTS utility : Rp 700–1.000/kWh
• PLTB onshore : Rp 800–1.200/kWh
• PLTP         : Rp 900–1.300/kWh
• PLTA besar   : Rp 400–800/kWh
```

**Net Present Value (NPV):**
```
NPV = -C₀ + Σ [CF_t / (1+i)^t]

C₀  = Investasi awal
CF_t = Cash flow tahun ke-t
i   = Discount rate (tingkat bunga)
t   = tahun (1 sampai n)
```

**Payback Period:**
```
PP = Investasi Awal / Pendapatan Bersih per Tahun
```

### 📊 Perbandingan Teknologi Pembangkit

| Teknologi | CF Tipikal | Umur (thn) | Kelebihan | Kekurangan |
|-----------|-----------|------------|-----------|------------|
| PLTU | 60–80% | 30–40 | Baseload, murah | Emisi tinggi |
| PLTG | 30–50% | 20–25 | Cepat start | Bahan bakar mahal |
| PLTGU | 55–70% | 25–30 | Efisiensi tinggi | Investasi mahal |
| PLTA | 40–60% | 50–100 | Murah operasi | Tergantung cuaca |
| PLTS | 14–20% | 25–30 | Zero emisi | Intermiten |
| PLTB | 25–45% | 20–25 | Zero emisi | Bising, lokasi |
| PLTP | 70–90% | 30–40 | Baseload, hijau | Lokasi terbatas |

---

## ═══════════════════════════════════
## PERTEMUAN 10 — Studi Kasus & Analisis Proyek
## ═══════════════════════════════════

### 📋 Langkah Analisis Proyek PLTS (Contoh Format Studi Kasus)

```
1. IDENTIFIKASI LOKASI
   → Koordinat: __, __
   → GHI dari GSA: __ kWh/m²/hari
   → Suhu rata-rata: __°C

2. PERHITUNGAN KEBUTUHAN ENERGI
   → Beban harian: __ kWh/hari
   → Beban puncak: __ kW

3. SIZING SISTEM
   → P_panel = E_harian / (PSH × PR)
   → Jumlah panel = P_total / P_1_panel
   → Kapasitas inverter = P_panel / η_inverter

4. ANALISIS INDIKATOR KINERJA
   → YF = E_AC / P_rated = __ kWh/kWp/hari
   → PR = YF / Yr = __
   → CF = E_annual / (P × 8760) = __%
   → SP = E_annual / P_rated = __ kWh/kWp/thn

5. ANALISIS EKONOMI
   → Total investasi: Rp __
   → LCOE = Total biaya / Total produksi
   → Payback period: __ tahun
   → NPV: Rp __

6. KESIMPULAN & REKOMENDASI
```

### 📋 Langkah Analisis Proyek PLTB (Format Studi Kasus)

```
1. DATA ANGIN
   → Kecepatan angin referensi (v_ref): __ m/s @ __ m
   → Koreksi ke hub: v_hub = v_ref × (h_hub/h_ref)^α

2. PEMILIHAN TURBIN
   → Daya nominal: __ kW
   → Diameter rotor: __ m
   → v_ci = __, v_rated = __, v_co = __ m/s

3. PERHITUNGAN DAYA
   → A = π(D/2)²
   → P_angin = ½ρAv³
   → P_out = Cp × P_angin × η

4. PRODUKSI ENERGI TAHUNAN
   → E = P_out × jam operasi efektif
   → CF = E / (P_rated × 8760)

5. ANALISIS EKONOMI
   → LCOE, NPV, IRR, Payback Period
```

---

## ═══════════════════════════════════
## RINGKASAN RUMUS PENTING (QUICK REFERENCE)
## ═══════════════════════════════════

```
╔══════════════════════════════════════════════════════╗
║           RUMUS KUNCI SEMESTER 6                    ║
╠══════════════════════════════════════════════════════╣
║ PLTU    P = ṁ(h₁-h₂), η = W_net/Q_in               ║
║ PLTG    η = 1 - 1/rp^((γ-1)/γ)                     ║
║ PLTA    P = ρgQHη                                   ║
║ PLTS    E = P×PSH×PR, PR = Yf/Yr                   ║
║ PLTB    P = Cp×½ρAv³×η, v_hub = v_ref(h₂/h₁)^α   ║
║ GRID    S² = P²+Q², CF = E/(P×8760)                ║
║ EKON    LCOE = Biaya_total/E_total                  ║
╚══════════════════════════════════════════════════════╝
```

---

## ═══════════════════════════════════
## ISTILAH & SINGKATAN PENTING
## ═══════════════════════════════════

| Singkatan | Kepanjangan |
|-----------|-------------|
| PLTU | Pembangkit Listrik Tenaga Uap |
| PLTG | Pembangkit Listrik Tenaga Gas |
| PLTGU | Pembangkit Listrik Tenaga Gas-Uap (Combined Cycle) |
| PLTA | Pembangkit Listrik Tenaga Air |
| PLTS | Pembangkit Listrik Tenaga Surya |
| PLTB | Pembangkit Listrik Tenaga Bayu (Angin) |
| PLTP | Pembangkit Listrik Tenaga Panas Bumi |
| PLTBm | Pembangkit Listrik Tenaga Biomassa |
| HRSG | Heat Recovery Steam Generator |
| MPPT | Maximum Power Point Tracker |
| PR | Performance Ratio |
| CF | Capacity Factor |
| GHI | Global Horizontal Irradiance |
| DNI | Direct Normal Irradiance |
| PSH | Peak Sun Hours |
| LCOE | Levelized Cost of Energy |
| NPV | Net Present Value |
| IRR | Internal Rate of Return |
| EBT | Energi Baru Terbarukan |
| NOCT | Nominal Operating Cell Temperature |

---

*📌 Cheat Sheet ini dibuat berdasarkan format catatan kuliah Smt.6*
*Data referensi: Global Solar Atlas v2.13, IEC 61724, Solargis/World Bank*
