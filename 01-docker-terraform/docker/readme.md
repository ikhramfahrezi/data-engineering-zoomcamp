untuk menjalankan image di docker ada 2 versi
1. tanpa -it / interaktif
docker run ubuntu
2. dengan -it / interaktif
docker run -it ubuntu

jadi saat masuk mode interaktif itu kita bisa melakukan apapun, misalkan kita install python di image tersebut setelah nanti kita exit, maka python yang kita install juga ilang, misalkan jika kamu remove apapun sama mode -it maka aman karena bisa balik lagi

docker ps -a digunakan untuk liat container yang sedang jalan

docker run -it --rm python:3.9.16
syntax tersebut di gunakan jika ingin menjalankan image python

docker run -it \
    --rm \
    --entrypoint=bash \
    python:3.9.16-slim
jika kamu ingin menimpa entry point dengan bash bisa ketik berikut

docker juga bisa salin file dan folder yang kamu gunain di local host ke containernya di copynya

=====================================================================================

jika kamu ingin mengistall libary yang kamu butuhkan kamu harus pakai venv atau yang lebih canggih pakai uv, jadi tidak menyebkan konflik jadi terisolasi berikut contohnya:

pip install pandas pyarrow

Tetapi ini menginstalnya secara global di sistem Anda. Hal ini dapat menyebabkan konflik jika proyek yang berbeda membutuhkan versi yang berbeda dari paket yang sama.

Sebagai gantinya, kami ingin menggunakan lingkungan virtual - lingkungan Python yang terisolasi yang memisahkan ketergantungan untuk proyek ini dari proyek lain dan dari sistem Python Anda.

pip install uv

Sekarang inisialisasi proyek Python dengan uv:

uv init --python=3.13

jadi kita bisa install pandas dan pyarrow dalam isolasi uv
add pandas pyarrow #jadi tidak perlu install

=====================================================================================

kita bisa buat dockerfile bisa menggunakan uv ataupun tanpa uv

--tanpa uv
# base Docker image that we will build on
FROM python:3.13.11-slim

# set up our image by installing prerequisites; pandas in this case
RUN pip install pandas pyarrow

# set up the working directory inside the container
WORKDIR /app
# copy the script to the container. 1st name is source file, 2nd is destination
COPY pipeline.py pipeline.py

# define what to do first when the container runs
# in this example, we will just run the script
ENTRYPOINT ["python", "pipeline.py"]

--dengan uv 
# Start with slim Python 3.13 image
FROM python:3.13.10-slim

# Copy uv binary from official uv image (multi-stage build pattern)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# Set working directory
WORKDIR /app

# Add virtual environment to PATH so we can use installed packages
ENV PATH="/app/.venv/bin:$PATH"

# Copy dependency files first (better layer caching)
COPY "pyproject.toml" "uv.lock" ".python-version" ./
# Install dependencies from lock file (ensures reproducible builds)
RUN uv sync --locked

# Copy application code
COPY pipeline.py pipeline.py

# Set entry point
ENTRYPOINT ["uv", "run", "python", "pipeline.py"]

--cara jalaninnya 
docker build -t test:pandas .

docker run -it test:pandas some_number

=====================================================================================

cara jalanin postgres di container docker

docker run -it --rm \
  -e POSTGRES_USER="root" \
  -e POSTGRES_PASSWORD="root" \
  -e POSTGRES_DB="ny_taxi" \
  -v ny_taxi_postgres_data:/var/lib/postgresql \
  -p 5432:5432 \
  postgres:18

-e mengatur variabel lingkungan (pengguna, kata sandi, nama basis data)
-v ny_taxi_postgres_data:/var/lib/postgresqlmembuat volume bernama
Docker mengelola volume ini secara otomatis
Data tetap ada bahkan setelah wadah dikeluarkan
Volume disimpan dalam penyimpanan internal Docker
-p 5432:5432peta port 5432 dari kontainer ke host
postgres:18menggunakan PostgreSQL versi 18 (terlambat pada Desember 2025)

Volume Bernama vs Bind Mount

Volume bernama (name:/path): Dikelola oleh Docker, lebih mudah contoh simpan foto di drive
Bind mount (/host/path:/container/path): Pemetaan langsung ke sistem file host, lebih banyak kontrol contoh simpan foto di desktop

2 cara akses postges lewat cli atau dbeaver/pgadmin

lewat cli
uv add --dev pgcli

uv run pgcli -h localhost -p 5432 -u root -d ny_taxi

=====================================================================================
mau nambahin jupyter notebook untuk export csv ke postgres
uv add --dev jupyter
uv run jupyter notebook