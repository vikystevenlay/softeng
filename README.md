# SafeCredit

Platform P2P Lending berbasis web dengan mesin penilaian kredit hibrida (Logistic Regression + LightGBM), Explainable AI, dan Smart Auto-Restructuring. Dikembangkan untuk mendukung *responsible lending* sesuai SDG 8.

---

## Features

- **Interactive Safe-Borrow Simulator** = slider real-time yang menampilkan skor risiko gabungan sebelum pengajuan resmi.
- **Explainable AI (Glass-Box)** = kontribusi tiap faktor risiko dihitung eksak dari koefisien regresi logistik, bukan aproksimasi.
- **Hybrid Credit Engine** = Logistic Regression sebagai model utama, divalidasi silang oleh LightGBM.
- **Smart Auto-Restructuring** = otomatis mencari nominal pinjaman aman jika pengajuan awal berisiko.
- **Aturan keterjangkauan 28/36** = HER ≤ 28% dan TDOR ≤ 36% berstandar CFPB.
- **P2P Marketplace** = alur pendanaan dari pendana ke peminjam dengan dompet internal.
- **Sistem pembayaran cicilan** = pembayaran dari saldo internal dengan deadline otomatis 30 hari per siklus.

---

## Tech Stack

| Layer | Teknologi |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Machine Learning | scikit-learn (Logistic Regression), LightGBM |
| Data Processing | pandas, numpy, joblib |
| Frontend | HTML, CSS, JavaScript (Single-Page Application) |
| Validation | Pydantic |

---

## Prerequisites

- Python 3.9 atau lebih baru
- pip

---

## Installation

1. Clone repository ini:
   ```bash
   git clone https://github.com/username/safecredit.git
   cd safecredit
   ```

2. Install dependencies:
   ```bash
   pip install fastapi uvicorn pydantic joblib numpy pandas lightgbm scikit-learn
   ```

3. Latih model (menghasilkan file di folder `models/`):
   ```bash
   python train.py
   ```

---

## Running the App

Jalankan server backend:

```bash
uvicorn main:app --reload --port 8000
```

Buka `index.html` langsung di browser (tidak memerlukan web server tambahan).

Dokumentasi API interaktif tersedia di:

```
http://localhost:8000/docs
```

**Akun admin bawaan:** email `admin`, password `admin`.

---

## API Endpoints

| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/auth/register` | Registrasi akun (peminjam/pendana) |
| POST | `/api/auth/login` | Login pengguna |
| POST | `/api/kyc/submit` | Submit data verifikasi identitas |
| GET | `/api/kyc/status` | Cek status KYC |
| POST | `/api/loan/simulate` | Simulasi kredit real-time (tanpa simpan) |
| POST | `/api/loan/apply` | Pengajuan resmi + auto-restructuring |
| POST | `/api/loans/apply` | Daftarkan pinjaman ke marketplace |
| GET | `/api/loans/marketplace` | Daftar pinjaman pending |
| GET | `/api/loans/my-dashboard` | Dashboard pinjaman peminjam |
| POST | `/api/loans/fund/{loan_id}` | Danai pinjaman |
| GET | `/api/loans/my-portfolio` | Portofolio pendana |
| POST | `/api/loans/pay/{loan_id}` | Bayar cicilan dari saldo |
| POST | `/api/lender/topup` | Top-up saldo pendana |
| GET | `/api/lender/idle` | Cek saldo menganggur pendana |
| GET | `/api/borrower/balance` | Cek saldo peminjam |
| POST | `/api/borrower/withdraw` | Tarik saldo peminjam |
| GET | `/api/admin/loans` | Daftar semua pinjaman (admin) |
| DELETE | `/api/admin/loans/{loan_id}` | Hapus pinjaman (admin) |
| GET | `/api/health` | Health check |

---

## Project Structure

```
safecredit/
├── main.py                       # Backend API + mesin kredit
├── train.py                      # Script pelatihan model ML
├── index.html                    # Frontend SPA
├── app.js                        # Logika frontend
├── style.css                     # Styling
├── credit_risk_dataset.csv       # Dataset pelatihan
└── models/                       # Artefak model (hasil train.py)
    ├── logistic_model.pkl
    ├── lgbm_validator.pkl
    ├── preprocessor.pkl
    ├── preprocessor_lgbm.pkl
    ├── logistic_coefficients.json
    └── model_meta.json
```

---

## Credit Engine Overview

Setiap pengajuan dievaluasi melalui beberapa tahap:

1. **Keterjangkauan** — cek rasio HER (≤ 28%) dan TDOR (≤ 36%).
2. **Probabilitas Gagal Bayar** — dihitung via Logistic Regression, ambang batas 20%.
3. **Validasi ML** — LightGBM mengecek ulang; jika selisih > 10%, sistem memberi peringatan.
4. **Composite Risk Score** — `(0.60 × PD) + (0.40 × TDOR ternormalisasi)`.
5. **Auto-Restructuring** — jika berisiko, cari nominal aman dengan penurunan $500/iterasi.

---

## Configuration

Parameter utama dapat diubah di bagian konstanta `main.py`:

| Konstanta | Nilai | Keterangan |
|---|---|---|
| `HOUSING_EXPENSE_RATIO_LIMIT` | 0.28 | Batas HER |
| `TOTAL_DEBT_OBLIGATION_RATIO_LIMIT` | 0.36 | Batas TDOR |
| `PD_THRESHOLD` | 0.20 | Ambang probabilitas gagal bayar |
| `ML_AGREEMENT_TOLERANCE` | 0.10 | Toleransi selisih PD antar model |
| `BASE_ANNUAL_RATE` | 0.18 | Suku bunga dasar tahunan |
| `RESTRUCTURE_STEP_USD` | 500 | Langkah penurunan restructuring |
