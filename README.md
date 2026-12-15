# Latihan CI/CD — Automasi Kualitas Kode (Minggu 12)

Repository ini merupakan implementasi latihan dan tugas akhir mata kuliah **Standarisasi Coding (Minggu 12: Automasi CI/CD)** menggunakan Python, `pre-commit`, dan GitHub Actions.

**Identitas:**
- **Nama:** Rolanda Rafa Ibra Augusta
- **NIM:** E41251697
- **Golongan:** E

## 1. Cara Menjalankan Lint, Format Check, dan Test Secara Lokal

Aktifkan virtual environment terlebih dahulu:

```bash
# Windows PowerShell
.\venv\Scripts\Activate.ps1

# Linux / macOS / WSL
source venv/bin/activate
```

Install seluruh dependensi:

```bash
pip install -r requirements.txt
```

Jalankan pemeriksaan kualitas kode secara lokal:

```bash
# Linting dengan Ruff
ruff check .

# Pemeriksaan format kode dengan Black
black --check .

# Menjalankan unit test dan coverage gate (>= 80%)
pytest --cov=. --cov-report=term-missing --cov-fail-under=80
```

Aktifkan `pre-commit` hook untuk validasi otomatis sebelum commit:

```bash
pre-commit install
pre-commit run --all-files
```

## 2. Ringkasan Pipeline CI (GitHub Actions)

Workflow didefinisikan pada `.github/workflows/ci.yml` dengan nama **`CI - Code Quality`**. Pipeline berjalan otomatis pada setiap event `push` dan `pull_request` menuju branch `main` dengan tahapan job `quality`:

1. **Checkout repository** (`actions/checkout@v4`)
2. **Setup Python 3.11** (`actions/setup-python@v5` dengan cache `pip`)
3. **Install dependencies** (`pip install -r requirements.txt`)
4. **Lint (Ruff)** (`ruff check .`)
5. **Format Check (Black)** (`black --check .`)
6. **Run Tests with Coverage** (`pytest --cov=. --cov-report=term-missing --cov-fail-under=80`)

Branch `main` dilindungi oleh **Branch Protection Rule** yang mewajibkan Pull Request, required status check `quality` lulus, branch up-to-date, serta melarang bypass (push langsung ke `main` ditolak).

## 3. Threshold Coverage yang Ditetapkan

- **Minimum Coverage Threshold:** **80%** (`--cov-fail-under=80`).
- Jika cakupan pengujian kode sumber (`main.py`) berada di bawah 80%, langkah `Run Tests with Coverage` akan gagal (*pipeline merah*) dan merge Pull Request ke `main` otomatis diblokir oleh Branch Protection.
