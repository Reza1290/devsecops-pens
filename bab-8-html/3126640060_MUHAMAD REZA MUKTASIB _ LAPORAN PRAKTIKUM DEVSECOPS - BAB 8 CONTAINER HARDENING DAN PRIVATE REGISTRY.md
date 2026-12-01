# LAPORAN PRAKTIKUM DEVSECOPS BAB 8

![Logo PENS](images/image1.png)

**Disusun Oleh:**  
**MUHAMAD REZA MUKTASIB**  
NRP. 3126640060  
Kelas: D4 Terapan Teknik Informatika RPL B  

**PROGRAM STUDI SARJANA TERAPAN TEKNIK INFORMATIKA**  
**DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER**  
**POLITEKNIK ELEKTRONIKA NEGERI SURABAYA — 2026**

---

## DAFTAR ISI

- **BAB I PENDAHULUAN**
- - 1.1 Latar Belakang
- - 1.2 Tujuan Praktikum
- - 1.3 Ruang Lingkup dan Batasan Sistem
- **BAB II DASAR TEORI DAN ARSITEKTUR KEAMANAN**
- - 2.1 Konsep Pertahanan Berlapis (*Defense-in-Depth*) pada Container
- - 2.2 Isolasi Identitas Hak Akses (*Non-Root Execution* dan *NoNewPrivileges*)
- - 2.3 Eliminasi Linux Capabilities dan Pembatasan Seccomp
- - 2.4 Immutability Filesystem dan Manajemen Temporary Storage (*tmpfs*)
- - 2.5 Secrets Management Tanpa Kebocoran Environment Variable
- - 2.6 Tata Kelola Resource Runtime (CPU, Memory, Swap, PIDs Limit)
- - 2.7 Keamanan Software Supply Chain, SBOM, dan Security Gate
- - 2.8 Distribusi Terpercaya: Private Registry dengan Enkripsi TLS Mutlak dan Bcrypt
- - 2.9 Matriks Pemetaan 16 Kontrol Keamanan (Control Map #1 s.d. #16)
- **BAB III METODOLOGI DAN RUTE ALUR 11 STATION PRAKTIKUM**
- - 3.1 Spesifikasi Lingkungan Laboratorium VPS Linux
- - 3.2 Diagram Topologi Alur 11 Station (Station A sampai Station J)
- - 3.3 Struktur File Proyek Laboratorium
- **BAB IV HASIL IMPLEMENTASI EMPIRIS, PENELUSURAN ALUR, DAN ANALISIS BUKTI**
- - 4.1 Langkah A: Penyiapan Direktori Lab dan Isolasi Hak Akses Host
- - 4.2 Langkah S: Penulisan 12 File Kode Sumber dan Script Otomasi
- - 4.3 Langkah B: Pengaturan Izin Eksekusi dan Validasi Sintaks Statis
- - 4.4 Langkah C: Pembangkitan Secret Entropi Tinggi, Sertifikat X.509 TLS, dan Htpasswd Bcrypt
- - 4.5 Langkah D: Analisis Batas Validasi TLS Docker Engine dan Insecure Registry CIDRs
- - 4.6 Langkah E: Multi-Stage Build Image dan Pengujian Runtime Container
- - 4.7 Langkah F: Verifikasi Empiris Negative Test Hardening (11 Kontrol PASS)
- - 4.8 Langkah G: Pemindaian Multi-Dimensi Trivy, SBOM CycloneDX, dan Security Gate
- - 4.9 Langkah H: Pengujian Penolakan Akses Anonim dan Distribusi Image Terpercaya
- - 4.10 Langkah I: Pembuktian Empiris Ketiadaan Secret pada Image Layer dan Filesystem
- - 4.11 Langkah J: Status Akhir Lingkungan Container dan Pembersihan Anggun
- - 4.12 Audit Komprehensif 16 File Artefak Bukti di Direktori reports/
- **BAB V KESIMPULAN DAN REKOMENDASI PRODUKSI**
- - 5.1 Kesimpulan
- - 5.2 Rekomendasi Penerapan di Lingkungan Produksi
- **EVALUASI DAN LATIHAN MANDIRI**
- **DAFTAR PUSTAKA**
- **PERNYATAAN PENGGUNAAN GENERATIVE AI**
- **LAMPIRAN: KODE SUMBER DAN PENJELASAN BARIS PER BARIS**

---

# BAB I — PENDAHULUAN
## **1.1 Latar Belakang**

Teknologi kontainerisasi telah merevolusi siklus hidup rekayasa perangkat lunak modern dengan menyediakan portabilitas, efisiensi konsumsi sumber daya, dan isolasi lingkungan eksekusi yang konsisten. Docker Engine sebagai platform kontainerisasi paling dominan memungkinkan pengembang mengemas aplikasi beserta dependensinya ke dalam unit container image yang terstandardisasi. Meskipun demikian, adopsi container tanpa konfigurasi hardening yang ketat membuka celah keamanan yang sangat kritis. Secara default, container Docker berjalan menggunakan user root (UID 0), memiliki akses ke berbagai Linux capabilities kernel, menggunakan root filesystem yang dapat ditulisi (read-write), dan sering kali memuat rahasia aplikasi (secrets) langsung pada layer image atau environment variable.

Kelemahan konfigurasi tersebut memberikan peluang eskalasi hak akses (privilege escalation) dan pelarian dari container ke sistem operasi host (container breakout). Apabila penyerang berhasil mengeksploitasi kerentanan eksekusi kode pada aplikasi, ketiadaan pembatasan capabilities dan filesystem memungkinkan penyerang menimpa binary sistem, memasang malware persisten, atau mengakses socket Docker host untuk mengambil alih kendali penuh server. Di samping itu, distribusi container image melalui registry publik tanpa autentikasi dan enkripsi TLS yang terverifikasi menghadapkan software supply chain pada ancaman man-in-the-middle (MitM) dan injeksi image berbahaya.

Oleh karena itu, pendekatan DevSecOps mewajibkan penerapan pertahanan berlapis (defense-in-depth) yang mencakup isolasi proses non-root, eliminasi capabilities kernel, read-only rootfs, manajemen secret berbasis file virtual read-only, pemindaian kerentanan multi-dimensi (vulnerability, misconfiguration, secret, dan SBOM) dengan security gate otomatis, serta pendirian private registry lokal yang dilindungi autentikasi kriptografis dan TLS mutlak. Praktikum Bab 8 ini dirancang untuk membuktikan seluruh prinsip keamanan tersebut secara empiris melalui alur sistematis 11 station kerja.

## **1.2 Tujuan Praktikum**

Praktikum ini memiliki tujuan utama sebagai berikut:
1. Menyiapkan struktur repositori laboratorium yang aman dengan pembatasan hak akses direktori host dan isolasi file konfigurasi sensitif.

2. Membangun aplikasi web Python Flask berbasis multi-stage build Dockerfile yang mengisolasi build tools dan mengeksekusi proses runtime sebagai non-root user (UID 10001, GID 10001).

3. Mengonfigurasi Docker Compose dengan parameter hardening menyeluruh, meliputi read-only rootfs, tmpfs terisolasi, drop all Linux capabilities, no-new-privileges, dan alokasi kuota resource (CPU, memory, swap, dan PIDs limit).

4. Menerapkan manajemen secret berbasis bind mount file read-only tanpa mengekspos data sensitif ke dalam environment variable sistem container.

5. Membangun infrastruktur private container registry mandiri yang diproteksi enkripsi TLS mutual berbasis sertifikat X.509 self-signed dengan Subject Alternative Name (SAN) dan autentikasi htpasswd ber-algoritma bcrypt.

6. Mengimplementasikan pipeline pemindaian keamanan menggunakan Trivy untuk audit kerentanan CVE, pendeteksian miskonfigurasi Dockerfile dan Compose, pemindaian kebocoran secret, serta pembuatan Software Bill of Materials (SBOM) berstandar CycloneDX.

7. Menerapkan security gate terotomasi dengan kriteria kepatuhan ketat yang memvalidasi integritas kriptografis image ID sebelum proses push ke private registry diizinkan.

8. Menjalankan pengujian negatif (negative testing) untuk memverifikasi secara empiris 16 kontrol keamanan dan membuktikan ketiadaan secret pada riwayat layer maupun filesystem container.

## **1.3 Ruang Lingkup dan Batasan Sistem**

Ruang lingkup pelaksanaan praktikum ini dibatasi pada aspek teknis berikut:

1. Lingkungan infrastruktur mencakup server Virtual Private Server (VPS) Ubuntu 22.04 LTS Linux native beralamat IP 43.173.2.7 dengan Docker Engine versi 28.0.1 dan Docker Compose v2.33.1.

2. Port jaringan lab menggunakan port host loopback 127.0.0.1:8088 untuk aplikasi utama pens-web yang dipetakan ke port container 8080, serta port loopback 127.0.0.1:5000 untuk private registry.

3. Aplikasi target berupa service pens-web berbasis Python 3.11-slim, web framework Flask 3.1.3, dan WSGI server Gunicorn 26.1.0.

4. Alat audit keamanan memanfaatkan scanner open-source Aquasec Trivy versi 0.74.0 yang dijalankan melalui Docker profile tools.

5. Artefak bukti berupa 16 file keluaran audit yang dikumpulkan secara riil pada direktori reports/ dan divalidasi integritasnya menggunakan checksum SHA-256.

---

# BAB II — DASAR TEORI DAN ARSITEKTUR KEAMANAN
## **2.1 Konsep Pertahanan Berlapis (Defense-in-Depth) pada Container**

Konsep pertahanan berlapis (defense-in-depth) dalam keamanan container mengasumsikan bahwa tidak ada satu layer keamanan pun yang sepenuhnya kebal dari kompromi. Keamanan kontainer tidak boleh hanya bersandar pada isolasi namespace dan cgroups yang disediakan oleh Linux kernel. Jika penyerang berhasil menemukan celah pada level aplikasi (misalnya remote code execution), layer pertahanan berikutnya harus secara aktif mencegah penyerang memperluas kendali.

Arsitektur defense-in-depth pada container mencakup empat pilar fundamental:

1. Pembatasan Hak Akses Proses untuk memastikan proses di dalam container tidak memiliki hak administratif dan tidak dapat mengeksploitasi fungsi kernel berbahaya.

2. Immutability Filesystem guna mengunci sistem file container sehingga kode biner tidak dapat diubah, script berbahaya tidak dapat diunduh, dan file sistem tidak dapat dirusak.

3. Kontrol Akses Data Sensitif dengan mengisolasi kredensial dan kunci kriptografis di luar image layer dan environment variable, serta membatasinya hanya pada direktori virtual berizin ketat.

4. Validasi Software Supply Chain dan Integritas Distribusi untuk memastikan hanya container image yang telah melalui audit kerentanan dan dinyatakan lulus security gate yang dapat didistribusikan ke registry terpercaya.

## **2.2 Isolasi Identitas Hak Akses (Non-Root Execution dan NoNewPrivileges)**

Secara default, jika arahan USER tidak didefinisikan dalam Dockerfile, proses aplikasi akan dieksekusi sebagai user root (UID 0). Mengingat kernel Linux membagi tabel UID yang sama antara host dan container (kecuali jika user namespaces diaktifkan), UID 0 di dalam container berkorespondensi langsung dengan UID 0 pada host. Apabila terjadi container breakout, penyerang langsung memiliki hak superuser pada server host.

Praktikum ini menerapkan prinsip least privilege dengan membuat dedicated user dan group khusus tanpa akses shell interaktif dan tanpa home directory:

- Group appgroup ditetapkan dengan GID 10001
- User appuser dikonfigurasi dengan UID 10001, shell /usr/sbin/nologin, dan flag --no-create-home
- Deklarasi instruksi USER 10001:10001 diterapkan pada Dockerfile serta user 10001:10001 pada compose.yaml

Selain eksekusi non-root, keamanan proses diperkuat dengan flag no-new-privileges: true. Fitur kernel Linux ini (diterapkan melalui prctl PR_SET_NO_NEW_PRIVS) mencegah child process (child process) memperoleh hak akses yang lebih tinggi daripada proses induknya, bahkan jika proses tersebut mengeksekusi file yang memiliki bit SetUID atau SetGID aktif (misalnya biner sudo, su, atau passwd).

## **2.3 Eliminasi Linux Capabilities dan Pembatasan Seccomp**

Kernel Linux membagi hak istimewa tradisional root ke dalam unit-unit diskrit yang disebut capabilities. Container Docker secara default menyertakan 14 capabilities default (antara lain CAP_CHOWN, CAP_DAC_OVERRIDE, CAP_FOWNER, CAP_NET_RAW, dan CAP_SYS_CHROOT). Sebagian besar capabilities ini tidak dibutuhkan oleh aplikasi web standar dan dapat disalahgunakan penyerang untuk merusak sistem.

Pada praktikum ini, konfigurasi Docker Compose menerapkan kebijakan keamanan zero-capability:
```yaml
cap_drop:
  - ALL
```
Arahan ini mencabut seluruh capabilities dari container. Penghapusan CAP_DAC_OVERRIDE memastikan proses root sekalipun tidak dapat memotong pemeriksaan izin file Unix. Penghapusan CAP_NET_RAW mencegah penyerang membuat raw socket untuk melakukan ARP spoofing atau sniffing jaringan. Di samping itu, Docker menerapkan filter seccomp (secure computing mode) default yang memblokir lebih dari 44 system call kernel yang berisiko tinggi (seperti clone3 untuk namespace baru, ptrace, reboot, dan kexec_load).

## **2.4 Immutability Filesystem dan Manajemen Temporary Storage (tmpfs)**

Container dirancang bersifat stateless dan ephemeral. Mengizinkan root filesystem container dalam mode read-write membuka celah di mana penyerang yang berhasil menembus aplikasi dapat mengunduh trojan, memasang webshell persisten, atau memodifikasi library sistem.

Prinsip immutability diterapkan dengan mengaktifkan flag:
```yaml
read_only: true
```
Konfigurasi ini memasang root filesystem (/) sebagai mount read-only. Setiap operasi pembuatan atau perubahan file pada /app, /etc, /usr, atau direktori lainnya akan langsung ditolak oleh kernel dengan galat Read-only file system (EROFS).

Untuk kebutuhan operasional aplikasi yang membutuhkan ruang tulis sementara (misalnya WSGI socket Gunicorn, session cache, atau lock files), dialokasikan media penyimpanan memori sementara (tmpfs):
```yaml
tmpfs:
  - /tmp:rw,noexec,nosuid,size=64m,mode=1777
```
Pemasangan tmpfs pada /tmp memiliki karakteristik keamanan tingkat tinggi:

- Opsi noexec mencegah eksekusi biner atau script shell yang diunduh ke dalam /tmp
- Opsi nosuid mengabaikan bit SetUID atau SetGID pada file di /tmp
- Opsi size=64m membatasi alokasi memori maksimal 64 MB untuk mencegah serangan denial-of-service berbasis konsumsi RAM berlebih
- Sifat volatile memastikan seluruh isi /tmp hanya berada di memori RAM host dan otomatis terhapus seketika saat container dihentikan

## **2.5 Secrets Management Tanpa Kebocoran Environment Variable**

Praktek umum yang keliru dalam deployment kontainer adalah menyuntikkan kredensial rahasia (API key, password basis data, token autentikasi) melalui environment variable (misalnya docker run -e SECRET=...). Pendekatan ini sangat rentan karena nilai environment variable dapat dibaca dengan mudah melalui perintah docker inspect, terbaca oleh seluruh child process (child process) di dalam container melalui file semu /proc/[pid]/environ, terekam pada log sistem, dan berpotensi terkirim ke platform monitoring pihak ketiga saat terjadi crash dump.

Manajemen secret yang aman diterapkan melalui Docker Secrets berbasis file:
```yaml
secrets:
  app_secret:
    file: ./secrets/app_secret.txt
```
Docker Engine me-mount secret ini ke dalam container sebagai file virtual pada path /run/secrets/app_secret dengan izin read-only. File secret pada host disimpan di dalam direktori secrets/ dengan izin direktori 700 (hanya pemilik yang dapat membaca/menulis) dan izin file 444. Di dalam kode aplikasi Flask (app.py), keberadaan secret diverifikasi melalui objek Path("/run/secrets/app_secret").is_file() tanpa pernah mencetak atau membocorkan nilai rahasia ke respons JSON maupun log aplikasi.

## **2.6 Tata Kelola Resource Runtime (CPU, Memory, Swap, PIDs Limit)**

Container yang berjalan tanpa pembatasan sumber daya (resource limits) dapat memonopoli CPU dan memori server host, mengakibatkan starving pada service lain atau memicu mekanisme Out-Of-Memory (OOM) Killer kernel Linux untuk mematikan proses penting sistem host. Selain itu, penyerang dapat melancarkan serangan fork bomb yang menciptakan proses baru tanpa batas hingga tabel proses kernel penuh.

Untuk mencegah vektor serangan denial-of-service tersebut, runtime container dibatasi secara ketat melalui Docker Compose:

- Parameter pids_limit 100 membatasi jumlah thread dan proses simultan maksimal 100 proses guna menetralkan ancaman fork bomb
- Parameter cpus 0.50 membatasi utilisasi CPU maksimal setara 50 persen dari satu inti CPU host
- Parameter mem_limit 256m membatasi alokasi RAM maksimal 256 megabyte
- Parameter memswap_limit 256m menyetel batas memori plus swap identik dengan mem_limit untuk menonaktifkan penggunaan swap disk guna mencegah degradasi performa I/O host

## **2.7 Keamanan Software Supply Chain (Supply Chain Security), SBOM, dan Security Gate**

Keamanan container tidak hanya ditentukan saat runtime, melainkan sejak tahap penyusunan image pada software supply chain (software supply chain). Ancaman seperti kerentanan pada library pihak ketiga (open-source vulnerabilities), penyusupan backdoor, dan miskonfigurasi Dockerfile harus dideteksi sedini mungkin.

Pipeline audit keamanan pada praktikum ini menggunakan scanner Aquasec Trivy 0.74.0 yang melakukan inspeksi komprehensif pada empat dimensi:

1. Pemindaian Kerentanan OS dan Library Bahasa melalui perintah trivy image dengan scanner vuln untuk menganalisis paket sistem Debian dan paket Python dalam mendeteksi Common Vulnerabilities and Exposures (CVE).

2. Pemindaian Kebocoran Secret melalui scanner secret untuk menelusuri seluruh layer image dan direktori kode sumber dalam mencari kunci privat, token API, atau kredensial yang tidak sengaja tertinggal.

3. Audit Miskonfigurasi melalui trivy config guna memeriksa file Dockerfile dan compose.yaml terhadap standar keamanan CIS Benchmark.

4. Pembuatan Software Bill of Materials (SBOM) CycloneDX guna menghasilkan inventarisasi menyeluruh seluruh dependensi software dalam format standar industri JSON CycloneDX.

Security Gate diimplementasikan melalui script otomasi yang mengevaluasi hasil pemindaian:
```bash
run_trivy image --input reports/pens-web-1.0.tar --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1
```
Jika ditemukan kerentanan berstatus HIGH atau CRITICAL yang telah memiliki perbaikan resmi (fixed), script mengembalikan kode keluar 1 dan menulis status BLOCKED pada gate-status.txt. Hanya jika status bernilai PASS dan checksum SHA-256 seluruh laporan valid, proses distribusi image ke private registry diizinkan berjalan.

## **2.8 Distribusi Terpercaya: Private Registry dengan Enkripsi TLS Mutlak dan Bcrypt**

Mendistribusikan container image melalui jaringan memerlukan saluran komunikasi terenkripsi dan terautentikasi. Praktikum ini membangun private registry mandiri berbasis image resmi registry:3.1.1 yang diperkeras dengan spesifikasi:
1. Enkripsi Transport Layer Security (TLS) diterapkan dengan sertifikat X.509 RSA 3072-bit self-signed yang memuat ekstensi Subject Alternative Name (SAN) DNS:localhost dan IP:127.0.0.1, sehingga seluruh transaksi push, pull, dan query katalog wajib melalui protokol HTTPS pada port 5000.

2. Autentikasi Pengguna Kuat (Bcrypt) menggunakan file htpasswd dengan skema hashing bcrypt ber-cost factor memadai guna mencegah akses anonim terhadap aset container institusi.

3. Isolasi Container Registry di mana service registry dijalankan dengan cap_drop ALL, read_only true, temporary storage tmpfs 32 MB, dan isolasi jaringan internal.

## **2.9 Matriks Pemetaan 16 Kontrol Keamanan (Control Map #1 s.d. #16)**

Seluruh 16 kontrol keamanan yang dipelajari dalam modul praktikum ini dirangkum dalam matriks pemetaan pada Tabel 2.1.

**Tabel 2.1: Matriks Pemetaan 16 Kontrol Keamanan Laboratorium Bab 8**

| No | Kontrol Keamanan | Mekanisme Implementasi | Parameter / Artefak Kunci | Verifikasi |
|:--:|:---|:---|:---|:---|
| 1 | Non-Root Execution | Menjalankan proses aplikasi sebagai user/group non-root | `USER 10001:10001`, `appuser` | `id -u` = `10001` |
| 2 | No New Privileges | Mencegah eskalasi hak akses via bit SetUID/SetGID | `no-new-privileges:true` | `NoNewPrivs: 1` |
| 3 | Drop All Capabilities | Mencabut seluruh 14 Linux capabilities default Docker | `cap_drop: [ALL]` | `CapEff: 0000000000000000` |
| 4 | Seccomp Filtering | Filter system call kernel berbahaya secara default Docker | Default Docker seccomp profile | Runtime policy aktif |
| 5 | Read-Only RootFS | Mengunci root filesystem container agar immutable | `read_only: true` | `touch /unauthorized-write` gagal |
| 6 | Isolated Tmpfs | Ruang tulis volatil terbatas di RAM tanpa izin eksekusi | `tmpfs: /tmp:rw,noexec,nosuid,size=64m` | Tulis/hapus `/tmp` berhasil |
| 7 | File-Based Secrets | Mount rahasia aplikasi secara read-only ke runtime | `/run/secrets/app_secret` (`chmod 444`) | `test -r /run/secrets/app_secret` |
| 8 | No Env Secrets | Tidak menyuntikkan secret via environment variable | Tanpa `APP_SECRET=` di `env` | `env \| grep APP_SECRET` kosong |
| 9 | No Docker Socket | Tidak me-mount `/var/run/docker.sock` ke container app | Isolasi daemon socket host | `test ! -S /var/run/docker.sock` |
| 10 | Resource & PID Limits | Membatasi CPU, RAM, swap, dan jumlah proses (anti fork bomb) | `cpus: 0.50`, `mem_limit: 256m`, `pids_limit: 100` | `docker inspect HostConfig` |
| 11 | Multi-Stage & Patching | Memisahkan build tools, patch Debian, hapus `pip/wheel` | `Dockerfile` multi-stage + `apt-get upgrade` | Image bersih & minimal |
| 12 | Trivy Multi-Scan | Audit CVE, miskonfigurasi CIS, dan kebocoran secret | `trivy image`, `trivy config`, `trivy fs` | 0 temuan HIGH/CRITICAL fixed |
| 13 | SBOM CycloneDX | Inventarisasi lengkap dependensi biner & library Python | `reports/pens-web-1.0.cdx.json` | CycloneDX v1.7 (98 komponen) |
| 14 | Security Gate & Hash Lock | Blokir push jika gate gagal atau Image ID berubah (TOCTOU) | `gate-status.txt` (`PASS`) & `scanned-image-id.txt` | `SHA256SUMS` valid (`OK`) |
| 15 | Private Registry TLS | Enkripsi distribusi image via HTTPS sertifikat X.509 RSA 3072 | `domain.crt`/`domain.key`, `certs.d` trust | Handshake TLS & digest identik |
| 16 | Bcrypt Registry Auth | Autentikasi registry via `htpasswd` bcrypt, tolak anonim | `registry/auth/htpasswd` (`-B`) | `curl /v2/` tanpa auth → `HTTP 401` |

---

# BAB III — METODOLOGI DAN RUTE ALUR 11 STATION PRAKTIKUM
## **3.1 Spesifikasi Lingkungan Laboratorium VPS Linux**

Eksekusi praktikum dilaksanakan secara riil pada server cloud Virtual Private Server (VPS) dengan rincian konfigurasi lingkungan sistem sebagai berikut:

- Sistem Operasi Linux Ubuntu 22.04.5 LTS kernel x86_64 5.15.0-134-generic
- Alamat IP Server Host 43.173.2.7
- Akun Eksekusi ubuntu (UID 1000, GID 1000) dengan hak sudo
- Platform Kontainer Docker Engine Community versi 28.0.1 build 068a01e
- Orkestrasi Docker Compose versi v2.33.1
- Alat Pemindaian Keamanan Aquasec Trivy versi 0.74.0 containerized
- Registry Server Distribution Registry versi 3.1.1
- Utilitas Kriptografi OpenSSL 3.0.2 dan Apache HTTPD Htpasswd httpd:2.4-alpine
- Direktori Kerja Utama /home/ubuntu/docker-lab/bab-8

## **3.2 Diagram Topologi Alur 11 Station (Station A sampai Station J)**

Praktikum terbagi menjadi 6 fase sekuensial yang melintasi 11 station kerja (Langkah A hingga J). Setiap station memiliki prasyarat, perintah eksekusi, kontrol yang dibuktikan, dan kriteria keberhasilan yang terukur.

1. Fase 1 Persiapan Lingkungan dan Kode Sumber

   - Station A (Langkah A) menyiapkan hierarki direktori lab dan mengunci hak akses file host
   - Station S (Langkah S) menyusun 12 file kode sumber aplikasi, Dockerfile, konfigurasi Compose, dan script otomasi
   - Station B (Langkah B) memberikan izin eksekusi script serta menjalankan validasi sintaks shell, kompilasi Python, dan linting Compose

2. Fase 2 Manajemen Aset Secret dan Kriptografi

   - Station C (Langkah C) membangkitkan secret dengan entropi tinggi, membuat pasangan kunci RSA 3072-bit, sertifikat X.509 dengan ekstensi SAN, dan credentials bcrypt
   - Station D (Langkah D) menelaah konfigurasi batas validasi TLS Docker Engine dan pengecualian loopback CIDR

3. Fase 3 Runtime Container yang Diperkeras

   - Station E (Langkah E) membangun image pens-web:1.0 via multi-stage build, menjalankan container, dan memverifikasi endpoint aplikasi
   - Station F (Langkah F) mengeksekusi script negative testing untuk memvalidasi 11 kontrol runtime dan mengekspor konfigurasi efektif HostConfig

4. Fase 4 Keamanan Software Supply Chain

   - Station G (Langkah G) mengekspor arsip tar image, memindai kerentanan dan secret dengan Trivy, memproduksi SBOM CycloneDX, menguji security gate, dan menghitung checksum SHA-256

5. Fase 5 Distribusi Image Terpercaya

   - Station H (Langkah H) menguji penolakan akses anonim registry, autentikasi credentials, melakukan push image terverifikasi, menghapus tag lokal, pull ulang, dan memverifikasi katalog
   - Station I (Langkah I) membuktikan secara empiris bahwa string secret tidak bocor ke dalam layer metadata history maupun filesystem container

6. Fase 6 Penutupan dan Pembersihan Terkelola

   - Station J (Langkah J) memeriksa status akhir container, menginventarisasi 16 file artefak bukti di direktori reports/, dan menghentikan container secara tertib

## **3.3 Struktur File Proyek Laboratorium**

Hierarki file pada direktori /home/ubuntu/docker-lab/bab-8 dirancang terstruktur dan terisolasi:

```text
bab-8/
├── .dockerignore
├── .env
├── .env.example
├── .gitignore
├── compose.yaml
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt
│   └── app_secret.txt.example
├── registry/
│   ├── auth/
│   │   └── htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── push-registry.sh
│   ├── scan-image.sh
│   └── verify-hardening.sh
└── reports/
    ├── .gitkeep
    ├── SHA256SUMS
    ├── app-hostconfig.json
    ├── app-image-config.json
    ├── docker-history.txt
    ├── gate-status.txt
    ├── local-image-digests.json
    ├── pens-web-1.0.cdx.json
    ├── pens-web-1.0.tar
    ├── registry-catalog.json
    ├── registry-digests.json
    ├── registry-tags.json
    ├── scanned-image-id.txt
    ├── trivy-config.txt
    ├── trivy-gate.txt
    ├── trivy-image.json
    ├── trivy-secret.txt
    └── trivy-version.txt
```

---

# BAB IV — HASIL IMPLEMENTASI EMPIRIS, PENELUSURAN ALUR, DAN ANALISIS BUKTI
## **4.1 Langkah A: Penyiapan Direktori Lab dan Isolasi Hak Akses Host**

Langkah A bertujuan membentuk kerangka direktori laboratorium yang higienis serta menerapkan izin akses terisolasi pada level sistem operasi host sebelum service dijalankan.

Perintah eksekusi pada Langkah A:
```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets
chmod 755 registry registry/certs registry/auth
touch reports/.gitkeep
stat -c '%a %n' secrets registry registry/certs registry/auth
```

![Hasil Eksekusi Terminal Langkah A: Penyiapan Direktori dan Pengaturan Izin Akses Host](images/langkah-a.png)

Hasil pengujian empiris mengonfirmasi bahwa direktori secrets dikunci dengan hak akses oktal 700 (drwx------), sehingga hanya akun pemilik (ubuntu) yang memiliki hak membaca, menulis, dan mengeksekusi. Direktori registry beserta subdirektori certs dan auth disetel dengan izin 755 (drwxr-xr-x) agar dapat ditelusuri dan dibaca secara aman oleh proses container registry yang berjalan dengan isolasi capability.

## **4.2 Langkah S: Penulisan 12 File Kode Sumber dan Script Otomasi**

Pada Langkah S, seluruh 12 komponen kode sumber (Kotak Script 1 hingga 12) diimplementasikan secara terstruktur ke lokasi masing-masing. File .env dibuat dari salinan .env.example dan dikunci dengan izin 600 (-rw-------).

Perintah eksekusi inspeksi file pada Langkah S:
```bash
cd ~/docker-lab/bab-8
ls -la
ls -la app/ scripts/
```

![Hasil Eksekusi Terminal Langkah S: Inspeksi 12 File Kode Sumber dan Script Otomasi](images/langkah-s.png)

Seluruh komponen file terverifikasi lengkap:

1. Konfigurasi meliputi file .env.example, .env, .gitignore, .dockerignore, dan compose.yaml.

2. Aplikasi meliputi file app/requirements.txt, app/app.py, dan app/Dockerfile.

3. Runtime dan Secret mencakup file secrets/app_secret.txt.example dan secrets/app_secret.txt.

4. Otomasi dan Verifikasi mencakup script generate-registry-assets.sh, scan-image.sh, push-registry.sh, dan verify-hardening.sh.

## **4.3 Langkah B: Pengaturan Izin Eksekusi dan Validasi Sintaks Statis**

Langkah B memastikan seluruh script otomasi memiliki bit eksekusi (+x) dan memvalidasi integritas sintaks secara statis sebelum proses eksekusi runtime dimulai.

Perintah eksekusi pada Langkah B:
```bash
cd ~/docker-lab/bab-8
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
echo "[VALIDASI STATIS] Seluruh syntax shell, Python, dan Compose valid tanpa error."
```

![Hasil Eksekusi Terminal Langkah B: Validasi Statis Shell, Python, dan Docker Compose](images/langkah-b.png)

Hasil pengujian statis menunjukkan bahwa perintah bash -n berhasil memvalidasi keempat file script shell tanpa kesalahan sintaks. Modul py_compile mengonfirmasi sintaks Python pada app.py valid dan membentuk bytecode cache. Perintah docker compose config --quiet berhasil mem-parsing seluruh struktur deklarasi service, network, volume, dan secrets pada compose.yaml tanpa memunculkan peringatan maupun kesalahan konfigurasi.

## **4.4 Langkah C: Pembangkitan Secret Entropi Tinggi, Sertifikat X.509 TLS, dan Htpasswd Bcrypt**

Langkah C merealisasikan pembangkitan material rahasia dan sertifikat kriptografi yang dibutuhkan untuk mengamankan runtime dan registry.

Perintah eksekusi pada Langkah C:
```bash
cd ~/docker-lab/bab-8
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
stat -c '%a %n' secrets secrets/app_secret.txt registry/certs/* registry/auth/*
openssl x509 -in registry/certs/domain.crt -noout -dates -ext subjectAltName
```

![Hasil Eksekusi Terminal Langkah C: Pembangkitan Secret, Kunci RSA, Sertifikat TLS SAN, dan Akun Bcrypt](images/langkah-c.png)

Analisis keluaran Langkah C:
1. Secret aplikasi dibangkitkan menggunakan pseudorandom generator OpenSSL sebesar 32 byte hex (256 bit entropi) dan disimpan pada secrets/app_secret.txt dengan izin ketat 444 (-r--r--r--).

2. Script generate-registry-assets.sh berhasil membuat private key RSA 3072-bit (domain.key dengan izin 444) dan sertifikat digital X.509 self-signed (domain.crt dengan izin 644) dengan masa berlaku 365 hari.

3. Inspeksi ekstensi x509 mengonfirmasi Subject Alternative Name memuat identitas DNS:localhost dan IP Address:127.0.0.1. Hal ini krusial agar client HTTP/TLS menerima koneksi loopback tanpa galat sertifikat CN mismatch.

4. Akun publisher registry dibangkitkan ke file registry/auth/htpasswd dengan algoritma hashing bcrypt ($2y$05$...) berizin 444.

## **4.5 Langkah D: Analisis Batas Validasi TLS Docker Engine dan Insecure Registry CIDRs**

Langkah D bertujuan memahami mekanisme validasi sertifikat TLS pada Docker Engine dan memeriksa apakah daemon Docker mengizinkan koneksi HTTP non-TLS (insecure registries).

Perintah eksekusi pada Langkah D:
```bash
cd ~/docker-lab/bab-8
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

![Hasil Eksekusi Terminal Langkah D: Pemeriksaan Insecure Registry CIDRs Docker Engine](images/langkah-d.png)

Hasil eksekusi mengembalikan nilai array JSON:
```json
["::1/128", "127.0.0.0/8"]
```
Analisis Batas Validasi:
Docker Engine secara default memperlakukan subnet loopback IPv4 (127.0.0.0/8) dan IPv6 (::1/128) sebagai insecure registries CIDR untuk memfasilitasi pengujian lokal. Namun, pada praktikum ini, private registry tetap dikonfigurasi menggunakan TLS penuh. Pemeriksaan ini membuktikan bahwa pengujian registry pada port 5000 melalui curl dengan CA cert dan melalui docker login/push/pull benar-benar menguji kanal komunikasi HTTPS terenkripsi.

## **4.6 Langkah E: Multi-Stage Build Image dan Pengujian Runtime Container**

Langkah E membangun image pens-web:1.0 menggunakan Dockerfile multi-stage, menjalankan container aplikasi dan registry melalui Docker Compose, serta menguji respons endpoint aplikasi.

Perintah eksekusi pada Langkah E:
```bash
cd ~/docker-lab/bab-8
docker compose build --pull app
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

![Hasil Eksekusi Terminal Langkah E: Build Image Multi-Stage dan Pengujian Respons Runtime Container](images/langkah-e.png)

Hasil pengujian empiris membuktikan keberhasilan runtime:

1. Multi-Stage Build memisahkan tahap builder yang memasang virtualenv dan dependensi, sehingga tahap runtime hanya menyalin direktori /opt/venv dan app.py tanpa membawa gcc, pip, maupun compiler build tools.

2. Status Container menunjukkan container bab-8-app-1 berjalan pada port 127.0.0.1:8088->8080/tcp dengan status healthy, sedangkan container bab-8-registry-1 berjalan pada port 127.0.0.1:5000->5000/tcp.

3. Respons JSON dari perintah curl ke http://127.0.0.1:8088/ mengembalikan struktur data JSON valid:
```json
{
    "gid": 10001,
    "secret_mounted": true,
    "secret_ready": true,
    "service": "pens-web",
    "status": "running",
    "uid": 10001
}
```
Respons ini secara empiris membuktikan bahwa proses dieksekusi oleh user non-root UID 10001, GID 10001, dan file secret telah ter-mount dengan sempurna (secret_ready: true).

## **4.7 Langkah F: Verifikasi Empiris Negative Test Hardening (11 Kontrol PASS)**

Langkah F merupakan fase validasi inti di mana script otomasi verify-hardening.sh menguji secara agresif parameter hardening container melalui serangkaian negative testing (uji kegagalan paksa).

Perintah eksekusi pada Langkah F:
```bash
cd ~/docker-lab/bab-8
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
ls -lh reports/app-hostconfig.json reports/app-image-config.json
```

![Hasil Eksekusi Terminal Langkah F: Eksekusi Negative Test Hardening dan Ekspor HostConfig](images/langkah-f.png)

Keluaran terminal membuktikan keberhasilan 11 uji kontrol secara mutlak:
1. [PASS] Proses aplikasi berjalan sebagai UID 10001.

2. [PASS] Penulisan ke filesystem root ditolak (Read-only file system).

3. [PASS] tmpfs /tmp dapat digunakan aplikasi (penulisan dan penghapusan di /tmp berhasil).

4. [PASS] Seluruh Linux capability efektif telah dihapus (CapEff bernilai 0000000000000000).

5. [PASS] NoNewPrivs aktif (nilai bit bernilai 1).

6. [PASS] Secret tersedia sebagai file read-only (/run/secrets/app_secret dapat dibaca).

7. [PASS] Secret tidak diekspos sebagai APP_SECRET (variabel lingkungan bersih dari data secret).

8. [PASS] Docker socket tidak tersedia di container aplikasi (tidak ada /var/run/docker.sock).

9. [PASS] Limit memory, CPU, PID, dan read-only rootfs aktif (HostConfig tervalidasi).

10. [PASS] Health endpoint aplikasi merespons sukses (HTTP 200 pada /health).

11. [PASS] Registry menolak akses anonim dengan HTTP 401.

Keluaran akhir menegaskan: Total kontrol terverifikasi: 11. Seluruh konfigurasi runtime efektif diekspor ke reports/app-hostconfig.json (1.8 KB) dan reports/app-image-config.json (901 B).

## **4.8 Langkah G: Pemindaian Multi-Dimensi Trivy, SBOM CycloneDX, dan Security Gate**

Langkah G mengaudit keamanan artefak container image sebelum diizinkan masuk ke repositori institusi. Script scan-image.sh mengekspor image pens-web:1.0 ke arsip tarball, memindai vulnerability dan secret, menghasilkan SBOM, mengevaluasi security gate, serta mengunci integritas laporan via SHA-256.

Perintah eksekusi pada Langkah G:
```bash
cd ~/docker-lab/bab-8
./scripts/scan-image.sh
cat reports/gate-status.txt reports/trivy-version.txt reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![Hasil Eksekusi Terminal Langkah G: Pemindaian Trivy, Pembuatan SBOM CycloneDX, dan Evaluasi Security Gate](images/langkah-g.png)

Analisis Hasil Pemindaian dan Security Gate:

1. Status Security Gate pada file reports/gate-status.txt berisi teks PASS, membuktikan bahwa seluruh temuan kerentanan berderajat HIGH dan CRITICAL yang memiliki perbaikan (fixed) berhasil dimitigasi.

2. Versi Scanner Trivy versi 0.74.0 tercatat resmi pada reports/trivy-version.txt dengan basis data kerentanan teraktual.

3. Penguncian Image ID pada reports/scanned-image-id.txt mencatat ID kriptografis image:
```text
sha256:8a7ed137defb8eda90380ff144a791728f7b7cd5128285343c17ce57bfe97b4e
```
ID ini menjadi kunci gerbang otomatis untuk mencegah pengunggahan image yang berbeda pada langkah push.

4. Integritas Checksum SHA-256 melalui perintah sha256sum --check reports/SHA256SUMS memvalidasi 8 file laporan berstatus OK tanpa inkonsistensi hash sedikit pun.

### Studi Kasus Nyata Analisis Security Gate dan Remediasi Hardening

Dalam pelaksanaan praktikum empiris ini, pada pemindaian awal terhadap image dasar, Trivy mendeteksi kerentanan derajat HIGH pada paket Debian (apt, libpcre2, libssl3, zlib1g) dan library Python bawaan builder (wheel, jaraco.context), sehingga security gate sempat berstatus BLOCKED. Sesuai prinsip DevSecOps, status gate tidak diubah secara manual, melainkan dilakukan perbaikan pada Dockerfile:

- Pembaruan paket keamanan Debian melalui perintah apt-get update && apt-get upgrade -y pada tahap runtime.
- Penghapusan biner dan library packaging yang tidak dibutuhkan pada tahap produksi (rm -rf setuptools* pip* wheel*).
Setelah image di-build ulang, pemindaian ulang menghasilkan 0 temuan HIGH/CRITICAL yang dapat diperbaiki, sehingga gate status berubah menjadi PASS secara sah dan terverifikasi.

## **4.9 Langkah H: Pengujian Penolakan Akses Anonim dan Distribusi Image Terpercaya**

Langkah H memverifikasi keamanan private registry dengan membuktikan penolakan akses anonim, melakukan autentikasi kredensial, mendistribusikan image, serta memverifikasi integritas image hasil pull.

Perintah eksekusi pada Langkah H:
```bash
cd ~/docker-lab/bab-8
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
./scripts/push-registry.sh
```

![Hasil Eksekusi Terminal Langkah H: Uji Autentikasi Registry, Push over TLS, Pull, dan Verifikasi Digest](images/langkah-h.png)

Analisis Alur Distribusi:

1. Uji Anonim melalui perintah curl terhadap endpoint https://localhost:5000/v2/ tanpa kredensial menghasilkan respons HTTP 401, membuktikan registry secara mutlak menolak akses tanpa otorisasi.

2. Validasi Gate pada script push-registry.sh membaca gate-status.txt dan memastikan ID image lokal cocok 100 persen dengan scanned-image-id.txt.

3. Otentikasi dan Push membuktikan Docker client berhasil login menggunakan credentials labpublisher melalui saluran aman TLS, dan image diunggah ke localhost:5000/pens-web:1.0.

4. Pembuktian Immutability Distribusi di mana image lokal localhost:5000/pens-web:1.0 dihapus dari host (Untagged), kemudian ditarik kembali (pull) langsung dari private registry.

5. Verifikasi Digest Kriptografis membuktikan digest image yang ditarik identik dengan digest image yang diunggah:
```text
sha256:8a7ed137defb8eda90380ff144a791728f7b7cd5128285343c17ce57bfe97b4e
```

6. Audit Endpoint Registry melalui query API katalog (reports/registry-catalog.json) mengonfirmasi keberadaan repositori pens-web, dan query tag list (reports/registry-tags.json) mengonfirmasi tag 1.0, disusul penutupan sesi login Docker secara aman (docker logout).

## **4.10 Langkah I: Pembuktian Empiris Ketiadaan Secret pada Image Layer dan Filesystem**

Langkah I memberikan pembuktian keamanan mutlak bahwa rahasia aplikasi (app_secret.txt) tidak pernah bocor ke dalam artefak image yang didistribusikan.

Perintah eksekusi pada Langkah I:
```bash
cd ~/docker-lab/bab-8
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
grep -qF -f secrets/app_secret.txt reports/docker-history.txt && echo FAIL || echo PASS
docker run --rm -i --network none --entrypoint sh pens-web:1.0   -c 'read -r s; grep -rqsF -- "$s" /app /opt /etc /usr/local && echo FAIL || echo PASS'   < secrets/app_secret.txt
```

![Hasil Eksekusi Terminal Langkah I: Audit Kebocoran Secret pada Docker History dan Filesystem Container](images/langkah-i.png)

Hasil pengujian membuktikan:

1. Pemeriksaan Riwayat Layer (Docker History) menunjukkan nilai secret tidak ditemukan pada seluruh instruksi dan metadata layer build image dengan status keluaran PASS.

2. Pemeriksaan Filesystem Kontainer di mana container ephemeral dijalankan tanpa akses jaringan (--network none) membuktikan pencarian string secret di seluruh direktori /app, /opt, /etc, dan /usr/local tidak menghasilkan kecocokan sedikit pun dengan status keluaran PASS.

Pengujian ini membuktikan bahwa arsitektur file secret bind mount berhasil mengisolasi rahasia hanya pada memori runtime container aktif, tanpa pernah meninggalkan jejak permanen pada image.

---

## **4.11 Langkah J: Status Akhir Lingkungan Container dan Pembersihan Anggun**

Langkah J melakukan inventarisasi status akhir container, memastikan keutuhan 16 file artefak bukti di direktori reports/, dan melakukan pembersihan lingkungan (graceful teardown).

Perintah eksekusi pada Langkah J:
```bash
cd ~/docker-lab/bab-8
docker compose ps
ls -lh reports/
docker compose --profile tools down --remove-orphans
```

![Hasil Eksekusi Terminal Langkah J: Status Akhir Container, Inventarisasi Reports, dan Teardown](images/langkah-j.png)

Hasil observasi akhir:
1. Kedua container (bab-8-app-1 dan bab-8-registry-1) berstatus Up dan healthy sesaat sebelum proses penghentian.

2. Direktori reports/ memuat lengkap seluruh file bukti hasil pengujian dengan total ukuran sekitar 64 MB (termasuk image tarball pens-web-1.0.tar sebesar 63 MB).

3. Perintah docker compose down menghentikan dan menghapus container serta virtual network secara anggun tanpa menghapus file bukti yang telah terkumpul.

---

## **4.12 Audit Komprehensif 16 File Artefak Bukti di Direktori reports/**

Seluruh 16 file bukti yang terkumpul selama praktikum diaudit secara mendalam pada Tabel 4.1.

**Tabel 4.1: Daftar Inventarisasi dan Hasil Audit 16 File Artefak Bukti di Direktori reports/**

| No | Nama File Bukti | Ukuran | Langkah | Deskripsi dan Hasil Audit |
| :---: | :--- | :---: | :---: | :--- |
| 1 | `app-hostconfig.json` | 1.8 KB | F | Konfigurasi runtime efektif container app, membuktikan ReadonlyRootfs: true, CapDrop: ["ALL"], Memory: 268435456, PidsLimit: 100, dan PortBinding loopback 8088. |
| 2 | `app-image-config.json` | 901 B | F | Metadata konfigurasi image pens-web:1.0, memvalidasi user non-root UID 10001:10001, port expose 8080, healthcheck internal, dan entrypoint Gunicorn. |
| 3 | `pens-web-1.0.tar` | 63 MB | G | Arsip tarball lengkap dari container image pens-web:1.0 yang diekspor untuk pemindaian mandiri tanpa ketergantungan daemon socket. |
| 4 | `scanned-image-id.txt` | 72 B | G | Berisi hash identitas SHA-256 unik dari image yang dipindai, digunakan sebagai kunci validasi mutlak sebelum proses push registry. |
| 5 | `trivy-version.txt` | 362 B | G | Catatan resmi versi scanner Aquasec Trivy (v0.74.0), versi database kerentanan (v2), dan digest bundle kebijakan keamanan. |
| 6 | `trivy-image.json` | 1.1 MB | G | Laporan audit lengkap format JSON berisi inventarisasi seluruh library OS Debian dan Python beserta status kerentanannya. |
| 7 | `trivy-gate.txt` | 5.7 KB | G | Laporan evaluasi gate dengan kriteria HIGH dan CRITICAL yang memiliki perbaikan (ignore-unfixed). Membuktikan nol temuan yang melanggar. |
| 8 | `trivy-config.txt` | 1.2 KB | G | Laporan audit miskonfigurasi terhadap file Dockerfile dan compose.yaml berbasis standar keamanan CIS Benchmark. |
| 9 | `trivy-secret.txt` | 518 B | G | Hasil pemindaian secret scanner Trivy pada kode sumber aplikasi, mengonfirmasi tidak ada credentials atau token yang terekspos. |
| 10 | `pens-web-1.0.cdx.json` | 202 KB | G | Software Bill of Materials (SBOM) standar CycloneDX v1.7 yang memuat daftar lengkap seluruh komponen dependensi biner dan library. |
| 11 | `gate-status.txt` | 5 B | G | Berisi string PASS tunggal yang menyatakan bahwa image telah memenuhi seluruh ambang batas kepatuhan kebijakan keamanan. |
| 12 | `SHA256SUMS` | 735 B | G | Daftar checksum kriptografis SHA-256 untuk seluruh file laporan, menjamin integritas data bukti terhadap manipulasi. |
| 13 | `registry-catalog.json` | 30 B | H | Data respons query API /v2/_catalog yang membuktikan bahwa repositori pens-web telah terdaftar secara resmi pada private registry. |
| 14 | `registry-tags.json` | 35 B | H | Data respons query API /v2/pens-web/tags/list yang mengonfirmasi bahwa tag versi 1.0 telah tersedia dan tersimpan aman di registry. |
| 15 | `registry-digests.json` | 183 B | H | Nilai RepoDigests image yang ditarik dari registry, membuktikan konsistensi hash digest kriptografis antara image lokal dan remote. |
| 16 | `docker-history.txt` | 61 KB | I | Riwayat lengkap instruksi pembentukan setiap layer container image, digunakan sebagai basis audit ketiadaan secret pada tahap build. |

---

# BAB V — KESIMPULAN DAN REKOMENDASI PRODUKSI
## **5.1 Kesimpulan**

Berdasarkan pelaksanaan praktikum 11 station alur kerja dan evaluasi empiris terhadap 16 kontrol keamanan pada server VPS Linux, dapat diambil kesimpulan sebagai berikut:
1. Implementasi pertahanan berlapis (defense-in-depth) berhasil mengamankan runtime container secara menyeluruh, dibuktikan dengan penolakan penulisan root filesystem (read-only rootfs), eliminasi total Linux capabilities (CapEff nol), pengaktifan no-new-privileges, dan alokasi kuota sumber daya (CPU, memori, PIDs).

2. Manajemen secret berbasis file virtual read-only (/run/secrets/app_secret) terbukti efektif melindungi kredensial sensitif dari kebocoran environment variable, riwayat build layer image, maupun filesystem permanen.

3. Integrasi pemindai keamanan Trivy dengan mekanisme security gate terotomasi berhasil mendeteksi dan mengeliminasi kerentanan pada software supply chain, serta menghasilkan dokumen SBOM CycloneDX dan verifikasi checksum SHA-256 yang valid.

4. Private container registry yang diproteksi enkripsi TLS RSA 3072-bit (dengan SAN localhost dan loopback IP) serta autentikasi htpasswd bcrypt berhasil membatasi akses distribusi image hanya kepada entitas terotorisasi dengan integritas digest yang terjamin.

## **5.2 Rekomendasi Penerapan di Lingkungan Produksi**

Untuk implementasi pada skala produksi enterprise, direkomendasikan langkah penguatan berikut:
1. Penandatanganan Image Kriptografis (Digital Signature) dengan mengintegrasikan Cosign atau Docker Content Trust (Notary) untuk menandatangani container image secara kriptografis, sehingga kluster orchestrator hanya menjalankan image bertanda tangan sah.

2. Otomasi Dynamic Secrets dengan mengadopsi platform manajemen rahasia terpusat seperti HashiCorp Vault yang menyediakan fitur dynamic secrets dan automatic secret rotation untuk membatasi masa berlaku kredensial aplikasi.

3. Pemantauan Runtime Berbasis eBPF melalui sensor keamanan runtime modern seperti Falco atau Tetragon yang memanfaatkan eBPF kernel untuk mendeteksi anomali perilaku sistem secara real-time.

4. Kebijakan Admission Controller dengan mengimplementasikan OPA Gatekeeper atau Kyverno pada kluster produksi untuk secara otomatis menolak deployment container yang berjalan sebagai root atau tidak memiliki batasan resource.

---

# EVALUASI DAN LATIHAN MANDIRI
Berikut adalah analisis dan jawaban teknis atas pertanyaan evaluasi mandiri praktikum Bab 8:

1. **Pertanyaan: Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**  
   Penggunaan tag latest merujuk pada pointer yang bersifat dinamis dan dapat ditimpa kapan saja ketika ada build baru yang diunggah ke registry. Akibatnya, dua proses deployment pada waktu yang berbeda dapat menarik image dengan layer, dependensi, dan kode biner yang sama sekali berbeda meskipun menggunakan nama tag yang sama. Hal ini merusak prinsip reproduktibilitas deployment, menyulitkan proses rollback saat terjadi insiden, dan berisiko menarik kerentanan baru yang belum teruji ke lingkungan produksi. Sebagai gantinya, deployment produksi wajib menggunakan immutable identifier seperti nomor versi semantik (misal v1.0.0) atau digest hash SHA-256 (misal image@sha256:8a7ed137...).

2. **Pertanyaan: Jelaskan peran containerd dan runc dalam arsitektur Docker.**  
   Dalam arsitektur Docker modern, containerd bertindak sebagai daemon manajer siklus hidup container tingkat tinggi (high-level container runtime) yang mengelola pengunduhan image dari registry, penyimpanan layer filesystem, konfigurasi jaringan, dan pengawasan status container. Ketika container akan dijalankan, containerd mendelegasikan eksekusi tersebut kepada runc. runc adalah implementasi referensi Open Container Initiative (OCI) untuk low-level container runtime yang berinteraksi langsung dengan kernel Linux untuk mengonfigurasi namespaces, cgroups, capabilities, dan filter seccomp guna mengisolasi dan melahirkan proses container. Setelah proses container berjalan, tugas runc selesai dan pengawasan runtime diserahkan kepada containerd-shim.

3. **Pertanyaan: Apa konsekuensi keamanan dari memasukkan kredensial ke dalam file `.env` yang ter-commit ke Git?**  
   Memasukkan kredensial rahasia ke dalam file .env yang ter-commit ke Git mengakibatkan kebocoran rahasia permanen ke seluruh pengguna yang memiliki akses membaca repositori. Sekalipun file tersebut dihapus pada commit berikutnya, data rahasia tetap tersimpan di dalam riwayat commit Git (git history) dan dapat diekstraksi dengan mudah menggunakan git log. Jika repositori bersifat publik atau akun pengembang terkompromi, penyerang dapat memanfaatkan kredensial tersebut untuk mengakses basis data, membobol infrastruktur cloud, dan memperluas serangan lateral. Pencegahannya adalah memasukkan .env ke dalam file .gitignore dan mendistribusikan secret melalui mekanisme secret manager terenkripsi.

4. **Pertanyaan: Bagaimana cara memverifikasi bahwa sertifikat yang dibuat untuk private registry benar-benar memuat Subject Alternative Name (SAN) yang sesuai?**  
   Verifikasi dilakukan dengan memeriksa struktur sertifikat X.509 menggunakan perintah openssl x509:
   ```bash
   openssl x509 -in registry/certs/domain.crt -noout -ext subjectAltName
   ```
   Perintah ini akan menampilkan blok ekstensi X509v3 Subject Alternative Name, misalnya DNS:localhost, IP Address:127.0.0.1. Kesesuaian SAN dapat dikonfirmasi dengan mencocokkan hostname atau alamat IP yang akan diakses oleh client dengan entri yang tertera pada keluaran perintah tersebut. Apabila client mengakses localhost namun entri DNS:localhost tidak ditemukan, proses handshake TLS akan menolak koneksi dengan pesan galat sertifikat tidak valid.

---

# DAFTAR PUSTAKA
1. Center for Internet Security. (2024). *CIS Docker Benchmark v1.6.0*. CIS Security Benchmarks.

2. National Institute of Standards and Technology. (2017). *Application Container Security Guide (NIST Special Publication 800-190)*. U.S. Department of Commerce.

3. Open Container Initiative. (2023). *OCI Runtime Specification v1.1.0*. Open Container Initiative.

4. Aquasec. (2024). *Trivy Documentation: Vulnerability and Misconfiguration Scanner*. Aqua Security. https://aquasecurity.github.io/trivy/

5. Docker Documentation. (2026). *Docker Engine Security: Non-root containers, capabilities, and secrets*. Docker Inc. https://docs.docker.com/engine/security/

6. Linux Kernel Organization. (2024). *Linux Capabilities Manual (capabilities(7))*. Linux Programmer's Manual.

7. OWASP Foundation. (2023). *OWASP Docker Top 10 Security Risks*. Open Web Application Security Project.

8. Saputra, F. A. (2026). *Modul Ajar Praktikum Keamanan Perangkat Lunak dan Jaringan (DevSecOps)*. Departemen Teknik Informatika dan Komputer, Politeknik Elektronika Negeri Surabaya.

---

# PERNYATAAN PENGGUNAAN GENERATIVE AI

Dalam penyusunan laporan praktikum ini, penulis memanfaatkan teknologi Generative AI semata-mata sebagai alat bantu untuk memeriksa tata bahasa, memperbaiki suku kata, dan menyempurnakan penulisan kalimat agar sesuai dengan kaidah penulisan akademik yang baik dan benar. Seluruh materi teknis, konfigurasi sistem, pelaksanaan pengujian langsung pada server VPS Linux, serta analisis data dan kesimpulan disusun dan dipertanggungjawabkan sepenuhnya oleh penulis.

---

# LAMPIRAN — KODE SUMBER DAN PENJELASAN BARIS PER BARIS (LINE-BY-LINE BREAKDOWN)
Bagian ini menyajikan kode sumber lengkap dari 12 file yang diterapkan pada laboratorium Bab 8 beserta penjelasan teknis mendalam per baris (line-by-line breakdown).

## Lampiran 1: File `.env.example` (Kotak Script 1)

File: `.env.example`  
Lokasi: `~/docker-lab/bab-8/.env.example`

```text
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

**Penjelasan Baris per Baris:**

- Baris 1 (`APP_IMAGE=pens-web 1.0`) Mendefinisikan nama dan tag versi image aplikasi lokal yang akan dibangun. Penggunaan tag versi eksplisit (1.0) menghindari ambiguitas tag latest.
- Baris 2 (`REGISTRY_HOST=localhost 5000`) Menetapkan endpoint host dan port private registry target. Port 5000 adalah port standar service distribution registry.
- Baris 3 (`REGISTRY_USER=labpublisher`)  Menentukan nama akun pengguna yang memiliki izin mengunggah (push) image ke registry.
- Baris 4 (`REGISTRY_PASSWORD=registrypass123`)  Contoh kata sandi pengguna registry. File ini berfungsi sebagai template dan nilai rahasia sesungguhnya didefinisikan pada file .env berizin ketat.

## Lampiran 2: File `.gitignore` (Kotak Script 2)

File: `.gitignore`  
Lokasi: `~/docker-lab/bab-8/.gitignore`

```text
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

**Penjelasan Baris per Baris:**

- Baris 1 (`.env`)  Mengabaikan file environment utama yang memuat kata sandi dan variabel rahasia agar tidak terunggah ke repositori Git.
- Baris 2 (`secrets/*.txt`)  Mencegah file teks secret sungguhan di dalam direktori secrets/ terlacak oleh version control.
- Baris 3 (`!secrets/*.txt.example`)  Pengecualian (negation rule) yang mengizinkan file contoh template secret tetap ter-commit sebagai panduan pengembang lain.
- Baris 4-5 (`registry/auth/*`, `registry/certs/*`)  Mengabaikan database kredensial htpasswd, private key TLS, dan sertifikat registry demi mencegah kebocoran kunci kriptografis.
- Baris 6-7 (`reports/*`, `!reports/.gitkeep`)  Mengabaikan artefak laporan pemindaian dan log hasil uji yang dinamis, namun tetap mempertahankan keberadaan direktori melalui file kosong .gitkeep.
- Baris 8-9 (`*.tar`, `*.log`)  Mencegah arsip image berukuran besar (tarball) dan file log runtime mengotori riwayat commit Git.

## Lampiran 3: File `.dockerignore` (Kotak Script 3)

File: `.dockerignore`  
Lokasi: `~/docker-lab/bab-8/.dockerignore`

```text
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

**Penjelasan Baris per Baris:**

- Baris 1-2 (`.git`, `.gitignore`)  Mengecualikan metadata repositori Git dan aturan ignore dari context pengiriman build Docker daemon guna mempercepat proses build.
- Baris 3-5 (`.env`, `secrets/`, `registry/`)  Mengeliminasi seluruh file rahasia, kunci TLS, dan kredensial autentikasi dari build context sehingga tidak dapat diakses atau disalin ke dalam image layer.
- Baris 6-8 (`reports/`, `scripts/`, `compose.yaml`)  Mengecualikan laporan audit, script pengujian host, dan file orkestrasi Compose yang tidak relevan dengan runtime aplikasi container.
- Baris 9-12 (`**/__pycache__/`, `**/*.py[cod]`, `**/*.log`, `**/*.tar`)  Mengabaikan file cache bytecode Python, file log, dan arsip tar agar image yang dihasilkan tetap ramping dan bersih.

## Lampiran 4: File `app/requirements.txt` (Kotak Script 4)

File: `requirements.txt`  
Lokasi: `~/docker-lab/bab-8/app/requirements.txt`

```text
Flask==3.1.3
gunicorn==26.1.0
```

**Penjelasan Baris per Baris:**

- Baris 1 (`Flask==3.1.3`)  Mengunci dependensi web micro-framework Flask pada versi stabil 3.1.3 dengan teknik version pinning untuk menjamin konsistensi build (reproducible build).
- Baris 2 (`gunicorn==26.1.0`)  Mengunci dependensi WSGI HTTP server Gunicorn versi 26.1.0 berkemampuan production-grade untuk menangani konkurensi request aplikasi Python.

## Lampiran 5: File `app/app.py` (Kotak Script 5)

File: `app.py`  
Lokasi: `~/docker-lab/bab-8/app/app.py`

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_mounted=SECRET_PATH.is_file(),
        secret_ready=SECRET_PATH.is_file(),
    )


@app.get("/health")
def health():
    if not SECRET_PATH.is_file():
        return jsonify(status="degraded", reason="secret_missing"), 503
    return jsonify(status="ok"), 200
```

**Penjelasan Baris per Baris:**

- Baris 1-2 (`import os`, `from pathlib import Path`)  Mengimpor modul os untuk membaca identitas proses dan library Path untuk operasi filesystem berbasis objek.
- Baris 4 (`from flask import Flask, jsonify`)  Mengimpor kelas inti Flask dan helper jsonify untuk serialisasi respons HTTP dalam format JSON.
- Baris 7 (`app = Flask(__name__)`)  Menginisialisasi instance aplikasi web Flask.
- Baris 8 (`SECRET_PATH = Path("/run/secrets/app_secret")`)  Mendefinisikan lokasi virtual bind mount secret container sebagai objek Path.
- Baris 11-12 (`@app.get("/")`, `def index() `) Mendefinisikan route HTTP GET untuk endpoint root aplikasi.
- Baris 13-20  Mengembalikan respons JSON yang memuat nama service, status runtime, UID proses efektif (os.getuid()), GID proses efektif (os.getgid()), serta status ketersediaan secret (SECRET_PATH.is_file()). Nilai secret tidak pernah dibaca maupun dicetak demi menjaga kerahasiaan data.
- Baris 23-24 (`@app.get("/health")`, `def health() `) Mendefinisikan endpoint health check untuk memantau integritas service oleh Docker daemon.
- Baris 25-27  Jika file secret tidak ter-mount atau hilang, aplikasi mengembalikan HTTP status 503 (Service Unavailable) berstatus degraded. Jika secret tersedia normal, aplikasi mengembalikan HTTP status 200 (OK).

## Lampiran 6: File `app/Dockerfile` (Kotak Script 6)

File: `Dockerfile`  
Lokasi: `~/docker-lab/bab-8/app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.16-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt \
    && /opt/venv/bin/pip uninstall -y wheel setuptools jaraco.context 2>/dev/null || true


FROM python:3.11.16-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/local/lib/python3.11/site-packages/setuptools* \
              /usr/local/lib/python3.11/site-packages/pip* \
              /usr/local/lib/python3.11/site-packages/wheel* \
              /usr/local/bin/pip* \
              /usr/local/bin/wheel* \
    && groupadd --gid "${APP_GID}" appgroup \
    && useradd \
        --uid "${APP_UID}" \
        --gid "${APP_GID}" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

**Penjelasan Baris per Baris:**

- Baris 1 (`# syntax=docker/dockerfile 1`) Mengaktifkan parser BuildKit versi 1 untuk optimasi caching dan sintaks build modern.
- Baris 3 (`FROM python 3.11.16-slim AS builder`) Mendefinisikan build stage pertama (builder) berbasis image resmi Python slim yang ringan.
- Baris 5-6 (`ENV PIP_DISABLE_PIP_VERSION_CHECK=1 ...`)  Menonaktifkan pengecekan versi pip berkala dan mematikan caching direktori pip untuk mempercepat instalasi paket.
- Baris 8-10 (`WORKDIR /build`, `COPY app/requirements.txt ./requirements.txt`)  Menetapkan direktori kerja sementara dan menyalin daftar dependensi aplikasi.
- Baris 12-14  Membangun virtual environment Python terisolasi pada /opt/venv, menginstal seluruh dependensi requirements.txt, serta mencopot paket packaging bawaan yang tidak diperlukan di runtime (wheel, setuptools, jaraco.context).
- Baris 17 (`FROM python 3.11.16-slim AS runtime`) Memulai tahap build kedua (runtime stage) yang akan menjadi image final produksi.
- Baris 19-20 (`ARG APP_UID=10001`, `ARG APP_GID=10001`)  Mendeklarasikan argumen build untuk UID dan GID non-root khusus (10001).
- Baris 22-24  Menambahkan path biner virtualenv ke variabel lingkungan PATH, menonaktifkan penulisan cache .pyc ke disk (PYTHONDONTWRITEBYTECODE=1), dan memastikan log Python keluar seketika tanpa buffering (PYTHONUNBUFFERED=1).
- Baris 26-36  Memperbarui paket sistem Debian untuk menambal kerentanan upstream (apt upgrade), menghapus cache apt list, mengeliminasi biner dan library setuptools/pip/wheel dari sistem Python dasar demi mereduksi attack surface, serta membuat grup appgroup (GID 10001) dan pengguna appuser (UID 10001) tanpa akses shell.
- Baris 38 (`WORKDIR /app`)  Menetapkan direktori kerja aplikasi.
- Baris 40 (`COPY --from=builder /opt/venv /opt/venv`)  Menyalin direktori virtual environment yang sudah terpasang dari builder stage tanpa membawa build dependencies compiler.
- Baris 41 (`COPY --chown=10001 10001 app/app.py ./app.py`) Menyalin kode aplikasi dan menetapkan kepemilikan file langsung ke user 10001:10001.
- Baris 43 (`USER 10001 10001`) Menetapkan instruksi keamanan mutlak bahwa seluruh proses container dijalankan sebagai user non-root UID 10001 dan GID 10001.
- Baris 45 (`EXPOSE 8080`)  Mendokumentasikan port 8080 sebagai port listening container.
- Baris 47-48 (`HEALTHCHECK ...`)  Menetapkan healthcheck internal berkala setiap 10 detik terhadap endpoint /health menggunakan library standar urllib tanpa memerlukan curl di dalam container.
- Baris 50 (`CMD ["gunicorn", ...]`)  Menjalankan server produksi Gunicorn pada 0.0.0.0:8080 dengan 2 worker, 2 thread, direktori kerja sementara di /tmp (tmpfs), serta streaming log langsung ke stdout/stderr container.

## Lampiran 7: File `secrets/app_secret.txt.example` (Kotak Script 7)

File: `app_secret.txt.example`  
Lokasi: `~/docker-lab/bab-8/secrets/app_secret.txt.example`

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

**Penjelasan Baris per Baris:**

- Baris 1  Template placeholder file rahasia yang memberikan instruksi eksplisit kepada pengembang untuk mengganti nilai ini dengan nilai acak berentropi tinggi dan tidak menggunakan nilai default pada lingkungan riil.

## Lampiran 8: File `compose.yaml` (Kotak Script 8)

File: `compose.yaml`  
Lokasi: `~/docker-lab/bab-8/compose.yaml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs:/certs:ro
      - ./registry/auth:/auth:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=512m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  app-net:
  registry-net:
```

**Penjelasan Baris per Baris:**

- Baris 1-2 (`services `, `app:`) Mendefinisikan service aplikasi web utama bernama app.
- Baris 3-5 (`build  ...`) Mengatur konteks build dari root direktori dengan referensi file app/Dockerfile.
- Baris 6 (`image  ${APP_IMAGE}`) Menamai hasil build image menggunakan variabel lingkungan .env (pens-web:1.0).
- Baris 7 (`user  "10001:10001"`) Mengunci runtime container agar dieksekusi sebagai user non-root UID 10001 dan GID 10001.
- Baris 8 (`init  true`) Menjalankan init process (tini) sebagai PID 1 di dalam container untuk menangani reaping proses zombie dan meneruskan sinyal penghentian (SIGTERM/SIGINT) dengan benar.
- Baris 9 (`read_only  true`) Mengaktifkan root filesystem read-only untuk mencegah perubahan file atau pemasangan malware persisten.
- Baris 10-11 (`tmpfs  - /tmp:rw,noexec,nosuid,size=64m,mode=1777`) Menyediakan temporary storage di memori RAM sebesar 64 MB dengan larangan eksekusi biner (noexec) dan larangan eskalasi privilege (nosuid).
- Baris 12-13 (`cap_drop  - ALL`) Mencabut seluruh Linux capabilities kernel dari proses container.
- Baris 14-15 (`security_opt  - no-new-privileges:true`) Mengaktifkan perlindungan kernel terhadap eskalasi hak akses child process melalui bit SetUID.
- Baris 16-19  Menerapkan resource quotas yang membatasi konkurensi maksimal 100 PID, kuota CPU 50% (0.50), batas memori RAM 256 MB, dan menonaktifkan swap disk (memswap_limit 256m).
- Baris 20-21 (`secrets  - app_secret`) Menginjeksi file secret ke direktori virtual container /run/secrets/app_secret.
- Baris 22-23 (`ports  - "127.0.0.1:8088:8080"`) Memetakan port container 8080 secara eksklusif ke interface loopback lokal host (127.0.0.1:8088) sehingga tidak terekspos ke internet publik.
- Baris 24-25 (`networks  - app-net`) Mengisolasi container aplikasi pada virtual network app-net.
- Baris 26-36 (`healthcheck  ...`) Mendefinisikan parameter pemeriksaan berkala terhadap endpoint /health setiap 10 detik dengan batas timeout 3 detik dan 3 kali retry.
- Baris 37 (`restart  unless-stopped`) Mengatur kebijakan restart otomatis jika container mengalami crash tak terduga.
- Baris 39-40 (`registry `, `image: registry:3.1.1`) Mendefinisikan service private container registry resmi versi 3.1.1.
- Baris 41-49 (`environment  ...`) Mengonfigurasi parameter TLS HTTPS pada port 5000 (/certs/domain.crt dan /certs/domain.key), autentikasi htpasswd (/auth/htpasswd), realm DevSecOps Registry, menonaktifkan penghapusan storage publik, dan menonaktifkan OpenTelemetry exporter.
- Baris 50-55  Menerapkan parameter hardening pada container registry meliputi filesystem read-only, tmpfs /tmp 32 MB, drop all capabilities, dan no-new-privileges.
- Baris 56-57 (`ports  - "127.0.0.1:5000:5000"`) Memetakan port registry secara aman ke interface loopback 127.0.0.1:5000.
- Baris 58-61 (`volumes  ...`) Menyimpan data image secara persisten pada named volume registry-data, serta memasang sertifikat TLS dan database htpasswd dalam mode read-only (:ro).
- Baris 62-64 (`networks  - registry-net`, `restart: unless-stopped`) Mengisolasi registry pada network registry-net dan mengatur kebijakan restart.
- Baris 66-76 (`trivy  ...`) Mendefinisikan service scanner Trivy 0.74.0 pada profile tools (hanya dijalankan saat dipanggil), dengan filesystem read-only, tmpfs /tmp 512 MB (untuk menampung unduhan basis data kerentanan), bind mount workspace read-only (:ro), persistent cache trivy-cache, dan no-new-privileges.
- Baris 78-80 (`secrets  ...`) Mendefinisikan file sumber secret pada level host (./secrets/app_secret.txt).
- Baris 82-84 (`volumes  ...`) Mendeklarasikan volume penyimpanan persisten registry-data dan trivy-cache.
- Baris 86-88 (`networks  ...`) Mendeklarasikan virtual bridge network terisolasi app-net dan registry-net.

## Lampiran 9: File `scripts/generate-registry-assets.sh` (Kotak Script 9)

File: `generate-registry-assets.sh`  
Lokasi: `~/docker-lab/bab-8/scripts/generate-registry-assets.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

command -v openssl >/dev/null || { echo "[FAIL] openssl belum terpasang." >&2; exit 1; }
docker image inspect httpd:2.4-alpine >/dev/null 2>&1 || docker pull httpd:2.4-alpine >/dev/null

mkdir -p registry/certs registry/auth
rm -f registry/certs/domain.key registry/certs/domain.crt registry/auth/htpasswd

openssl req -newkey rsa:3072 -nodes -sha256 \
    -keyout registry/certs/domain.key \
    -x509 -days 365 \
    -out registry/certs/domain.crt \
    -subj "/CN=localhost" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

docker run --rm -i httpd:2.4-alpine \
    htpasswd -B -n -b "$REGISTRY_USER" "$REGISTRY_PASSWORD" \
    > registry/auth/htpasswd

chmod 644 registry/certs/domain.crt
chmod 444 registry/certs/domain.key registry/auth/htpasswd
chmod 755 registry registry/certs registry/auth

echo "[PASS] Aset TLS dan autentikasi registry berhasil dibuat."
```

**Penjelasan Baris per Baris:**

- Baris 1-2 (`#!/usr/bin/env bash`, `set -Eeuo pipefail`)  Menetapkan bash interpreter dan mengaktifkan mode strict execution agar script langsung berhenti saat terjadi galat, variabel tak terdefinisi, atau kegagalan pipeline.
- Baris 4 (`cd "$(dirname "$0")/.."`)  Memastikan direktori kerja berpindah ke root proyek laboratorium secara deterministik.
- Baris 6-9  Memverifikasi keberadaan file .env sebelum melanjutkan eksekusi.
- Baris 11-13 (`set -a; source .env; set +a`)  Membaca dan mengekspor seluruh variabel konfigurasi dari file .env ke environment script.
- Baris 15-16  Melakukan validasi parameter wajib (REGISTRY_USER dan REGISTRY_PASSWORD) menggunakan parameter expansion bash.
- Baris 18  Memastikan utilitas openssl tersedia pada sistem host dan memastikan ketersediaan image httpd:2.4-alpine lokal.
- Baris 20-21  Menyiapkan direktori penyimpanan certs dan auth serta membersihkan file kunci lama sebelum generasi baru.
- Baris 23-28  Menjalankan OpenSSL untuk membangkitkan private key RSA 3072-bit tanpa passphrase (-nodes) dengan algoritma hash SHA-256, serta menerbitkan sertifikat digital X.509 self-signed 365 hari yang memuat Common Name localhost dan ekstensi Subject Alternative Name (DNS:localhost, IP:127.0.0.1).
- Baris 30-33  Menjalankan utilitas htpasswd melalui container Apache Alpine untuk menghasilkan hash kredensial ber-algoritma bcrypt (-B) dan menyimpannya ke registry/auth/htpasswd.
- Baris 35-37  Mengatur izin file sertifikat publik ke 644, kunci privat dan htpasswd ke izin ketat 444, serta izin direktori ke 755 agar dapat dibaca oleh proses registry container.
- Baris 39  Menampilkan konfirmasi keberhasilan pembuatan aset TLS dan autentikasi.

## Lampiran 10: File `scripts/scan-image.sh` (Kotak Script 10)

File: `scan-image.sh`  
Lokasi: `~/docker-lab/bab-8/scripts/scan-image.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${APP_IMAGE:?APP_IMAGE belum diatur}"

mkdir -p reports
archive_name="pens-web-1.0.tar"

docker image inspect "$APP_IMAGE" >/dev/null
docker image save --output "reports/$archive_name" "$APP_IMAGE"

run_trivy() {
    docker compose --profile tools run --rm --no-deps trivy "$@"
}

run_trivy --version > reports/trivy-version.txt

docker image inspect "$APP_IMAGE" --format '{{.Id}}' > reports/scanned-image-id.txt

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln,secret \
    --image-config-scanners misconfig,secret \
    --format json \
    > reports/trivy-image.json

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --format cyclonedx \
    > reports/pens-web-1.0.cdx.json

run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/app \
    > reports/trivy-config.txt

run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/compose.yaml \
    >> reports/trivy-config.txt

run_trivy fs \
    --scanners secret \
    /workspace/app \
    > reports/trivy-secret.txt

set +e
run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --exit-code 1 \
    > reports/trivy-gate.txt
gate_status=$?
set -e

if [[ "$gate_status" -eq 0 ]]; then
    printf 'PASS\n' > reports/gate-status.txt
    echo "[PASS] Security gate lulus."
else
    printf 'BLOCKED\n' > reports/gate-status.txt
    echo "[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi." >&2
    echo "[INFO] Tinjau reports/trivy-gate.txt dan perbarui image." >&2
    exit 1
fi

docker image inspect "$APP_IMAGE" \
    --format '{{json .RepoDigests}}' \
    > reports/local-image-digests.json

sha256sum \
    reports/trivy-image.json \
    reports/pens-web-1.0.cdx.json \
    reports/trivy-config.txt \
    reports/trivy-secret.txt \
    reports/trivy-gate.txt \
    reports/gate-status.txt \
    reports/trivy-version.txt \
    reports/scanned-image-id.txt \
    > reports/SHA256SUMS

echo "[PASS] Laporan, SBOM, dan checksum berhasil dibuat."
```

**Penjelasan Baris per Baris:**

- Baris 1-15  Pengaturan bash strict mode, penentuan direktori kerja, pemuatan variabel lingkungan .env, dan validasi variabel APP_IMAGE.
- Baris 17-21  Menyiapkan folder reports/ dan mengekspor image kontainer pens-web:1.0 ke dalam arsip biner reports/pens-web-1.0.tar menggunakan docker image save.
- Baris 23-25 (`run_trivy()`)  Mendefinisikan fungsi helper untuk mengeksekusi container Trivy melalui Docker Compose profile tools tanpa dependensi service lain (--no-deps) dan otomatis membersihkan container setelah selesai (--rm).
- Baris 27-29  Mencatat versi scanner Trivy dan basis data kerentanan ke reports/trivy-version.txt, serta mengunci ID hash image Docker lokal ke file reports/scanned-image-id.txt.
- Baris 31-36  Menjalankan pemindaian penuh terhadap arsip tarball image untuk mendeteksi kerentanan CVE dan kebocoran secret, serta mengekspor hasilnya dalam format JSON ke reports/trivy-image.json.
- Baris 38-41  Menghasilkan Software Bill of Materials (SBOM) terstandarisasi format CycloneDX ke file reports/pens-web-1.0.cdx.json.
- Baris 43-51  Memindai miskonfigurasi keamanan (derajat MEDIUM, HIGH, CRITICAL) pada direktori app/ (Dockerfile) dan file compose.yaml, menyimpannya ke reports/trivy-config.txt.
- Baris 53-56  Menjalankan scanner secret pada filesystem direktori app/ untuk mendeteksi adanya kredensial tertanam, disimpan ke reports/trivy-secret.txt.
- Baris 58-66  Mengevaluasi kriteria Security Gate secara ketat menggunakan flag --ignore-unfixed --exit-code 1 untuk tingkat keparahan HIGH dan CRITICAL. Jika ditemukan kerentanan yang telah memiliki patch resmi, Trivy akan menghasilkan exit code 1.
- Baris 68-76  Mengevaluasi exit code gate. Jika 0, menulis status PASS pada gate-status.txt dan melanjutkan proses. Jika bukan 0, menulis status BLOCKED dan membatalkan proses dengan kode keluar 1.
- Baris 78-80  Mengekstrak metadata RepoDigests image lokal ke reports/local-image-digests.json.
- Baris 82-92  Menghitung checksum kriptografis SHA-256 untuk seluruh file laporan audit dan menyimpannya ke reports/SHA256SUMS guna menjamin data bukti bebas dari modifikasi.
- Baris 94  Menampilkan notifikasi konfirmasi bahwa seluruh laporan, SBOM, dan checksum berhasil diterbitkan.

## Lampiran 11: File `scripts/push-registry.sh` (Kotak Script 11)

File: `push-registry.sh`  
Lokasi: `~/docker-lab/bab-8/scripts/push-registry.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${APP_IMAGE:?APP_IMAGE belum diatur}"
: "${REGISTRY_HOST:?REGISTRY_HOST belum diatur}"
: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

if [[ ! -f reports/gate-status.txt ]] \
    || [[ "$(< reports/gate-status.txt)" != "PASS" ]]; then
    echo "[BLOCKED] Image belum lulus security gate." >&2
    exit 1
fi

current_id="$(docker image inspect "$APP_IMAGE" --format '{{.Id}}')"
scanned_id="$(cat reports/scanned-image-id.txt 2>/dev/null || true)"
if [[ "$current_id" != "$scanned_id" ]]; then
    echo "[BLOCKED] Image berubah sejak dipindai." >&2
    exit 1
fi

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker login "$REGISTRY_HOST" \
        --username "$REGISTRY_USER" \
        --password-stdin

remote_image="$REGISTRY_HOST/pens-web:1.0"

docker tag "$APP_IMAGE" "$remote_image"
docker push "$remote_image"

docker rmi "$remote_image" || true
docker pull "$remote_image"

curl --fail --silent --show-error \
    --cacert registry/certs/domain.crt \
    --user "$REGISTRY_USER:$REGISTRY_PASSWORD" \
    "https://$REGISTRY_HOST/v2/_catalog" \
    | tee reports/registry-catalog.json
echo ""

curl --fail --silent --show-error \
    --cacert registry/certs/domain.crt \
    --user "$REGISTRY_USER:$REGISTRY_PASSWORD" \
    "https://$REGISTRY_HOST/v2/pens-web/tags/list" \
    | tee reports/registry-tags.json
echo ""

docker image inspect "$remote_image" \
    --format '{{json .RepoDigests}}' \
    | tee reports/registry-digests.json
echo ""

docker logout "$REGISTRY_HOST"
echo "[PASS] Push, pull, katalog, tag, dan digest telah diverifikasi."
```

**Penjelasan Baris per Baris:**

- Baris 1-18  Menginisialisasi environment bash strict mode, memuat konfigurasi .env, dan memvalidasi ketersediaan variabel konfigurasi registry.
- Baris 20-24  Memeriksa keberadaan dan isi file reports/gate-status.txt. Jika status bukan PASS, script memblokir proses secara permanen dengan pesan BLOCKED.
- Baris 26-31  Memeriksa identitas SHA-256 image saat ini ($APP_IMAGE) dan mencocokkannya dengan ID yang tersimpan pada reports/scanned-image-id.txt. Jika terjadi perubahan image setelah proses scanning selesai, script membatalkan proses push untuk mencegah serangan pergantian biner (TOCTOU).
- Baris 33-36  Melakukan autentikasi Docker login ke registry host secara aman melalui standard input (--password-stdin) tanpa mengekspos kata sandi pada daftar proses sistem (ps).
- Baris 38 (`remote_image=...`)  Mendefinisikan tag target distribusi image pada private registry (localhost:5000/pens-web:1.0).
- Baris 40-41  Memberi tag remote pada image lokal dan mengunggahnya (push) ke private registry melalui kanal aman HTTPS.
- Baris 43-44  Menghapus tag lokal image remote (docker rmi) dan melakukan penarikan ulang (docker pull) langsung dari private registry untuk memverifikasi bahwa image dapat diunduh kembali secara utuh.
- Baris 46-50  Melakukan query terautentikasi terhadap endpoint API /v2/_catalog menggunakan sertifikat CA lokal (domain.crt) dan menyimpan daftar repositori ke reports/registry-catalog.json.
- Baris 53-57  Melakukan query terhadap endpoint API /v2/pens-web/tags/list untuk mencatat daftar tag yang tersedia ke reports/registry-tags.json.
- Baris 60-62  Mengekstrak digest hash kriptografis resmi dari image hasil pull dan menyimpannya ke reports/registry-digests.json.
- Baris 65-66  Menutup sesi login Docker ke registry (docker logout) untuk membersihkan kredensial dari config.json host dan mencetak pesan konfirmasi sukses.

## Lampiran 12: File `scripts/verify-hardening.sh` (Kotak Script 12)

File: `verify-hardening.sh`  
Lokasi: `~/docker-lab/bab-8/scripts/verify-hardening.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

pass_count=0

pass() {
    echo "[PASS] $1"
    pass_count=$((pass_count + 1))
}

fail() {
    echo "[FAIL] $1" >&2
    exit 1
}

uid="$(docker compose exec -T app id -u)"
[[ "$uid" == "10001" ]] \
    && pass "Proses aplikasi berjalan sebagai UID 10001." \
    || fail "UID aplikasi adalah $uid."

if docker compose exec -T app sh -c 'touch /unauthorized-write' 2>/dev/null; then
    fail "Filesystem root masih dapat ditulis."
else
    pass "Penulisan ke filesystem root ditolak."
fi

docker compose exec -T app sh -c 'touch /tmp/allowed-write && rm /tmp/allowed-write' \
    && pass "tmpfs /tmp dapat digunakan aplikasi." \
    || fail "tmpfs /tmp tidak dapat digunakan."

cap_eff="$(
    docker compose exec -T app sh -c \
        "awk '/CapEff/ {print \$2}' /proc/1/status"
)"
[[ "$cap_eff" == "0000000000000000" ]] \
    && pass "Seluruh Linux capability efektif telah dihapus." \
    || fail "Capability efektif masih tersedia: $cap_eff"

no_new_privs="$(
    docker compose exec -T app sh -c \
        "awk '/NoNewPrivs/ {print \$2}' /proc/1/status"
)"
[[ "$no_new_privs" == "1" ]] \
    && pass "NoNewPrivs aktif." \
    || fail "NoNewPrivs tidak aktif."

docker compose exec -T app test -r /run/secrets/app_secret \
    && pass "Secret tersedia sebagai file read-only." \
    || fail "Secret tidak dapat dibaca aplikasi."

if docker compose exec -T app env | grep -q '^APP_SECRET='; then
    fail "Secret ditemukan sebagai environment variable."
else
    pass "Secret tidak diekspos sebagai APP_SECRET."
fi

docker compose exec -T app test ! -S /var/run/docker.sock \
    && pass "Docker socket tidak tersedia di container aplikasi." \
    || fail "Docker socket terpasang ke container aplikasi."

container_id="$(docker compose ps -q app)"
read -r memory nano_cpus pids readonly_root <<<"$(
    docker inspect "$container_id" \
        --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}} {{.HostConfig.ReadonlyRootfs}}'
)"

if (( memory > 0 && nano_cpus > 0 && pids > 0 )) \
    && [[ "$readonly_root" == "true" ]]; then
    pass "Limit memory, CPU, PID, dan read-only rootfs aktif."
else
    fail "Runtime limit tidak lengkap."
fi

app_ready="false"
for attempt in {1..30}; do
    if curl --fail --silent --show-error \
        http://127.0.0.1:8088/health >/dev/null 2>&1; then
        app_ready="true"
        break
    fi
    sleep 2
done

[[ "$app_ready" == "true" ]] \
    && pass "Health endpoint aplikasi merespons sukses." \
    || fail "Health endpoint aplikasi gagal."

unauth_code=""
for attempt in {1..30}; do
    unauth_code="$(
        curl --silent \
            --output /dev/null \
            --write-out '%{http_code}' \
            --cacert registry/certs/domain.crt \
            https://localhost:5000/v2/ \
            || true
    )"
    [[ "$unauth_code" == "401" ]] && break
    sleep 2
done
[[ "$unauth_code" == "401" ]] \
    && pass "Registry menolak akses anonim dengan HTTP 401." \
    || fail "Registry memberi status anonim $unauth_code."

echo "[PASS] Total kontrol terverifikasi: $pass_count"
```

**Penjelasan Baris per Baris:**

- Baris 1-15  Pengaturan bash strict mode, inisialisasi variabel penghitung pass_count, serta definisi fungsi callback pass() dan fail().
- Baris 17-20  Mengeksekusi id -u di dalam container app dan memverifikasi bahwa proses berjalan dengan UID 10001 (non-root).
- Baris 22-26  Uji negatif read-only filesystem dengan mencoba membuat file pada /unauthorized-write. Pengujian dinyatakan lulus jika kernel menolak operasi penulisan tersebut.
- Baris 28-30  Memverifikasi bahwa direktori /tmp (tmpfs) berfungsi normal untuk kebutuhan tulis dan hapus file sementara aplikasi.
- Baris 32-38  Memeriksa nilai bitmap Linux Capabilities efektif pada /proc/1/status. Pengujian dinyatakan lulus jika nilai CapEff tepat bernilai 0000000000000000 (seluruh capabilities kernel dicabut).
- Baris 40-46  Memeriksa status flag NoNewPrivs pada status proses kernel dan memastikan nilainya aktif (1).
- Baris 48-50  Menguji ketersediaan file rahasia /run/secrets/app_secret dan memastikan izin bacanya terpenuhi.
- Baris 52-56  Uji negatif environment variable dengan memeriksa keluaran perintah env di dalam container, memastikan tidak ada variabel bernama APP_SECRET.
- Baris 58-60  Memverifikasi bahwa socket Docker host (/var/run/docker.sock) tidak terpasang ke dalam container aplikasi demi mencegah eksploitasi takeover host.
- Baris 62-72  Menginspeksi objek HostConfig container untuk memastikan limit alokasi memori RAM (Memory > 0), batas kuota CPU (NanoCpus > 0), batas proses simultan (PidsLimit > 0), dan flag ReadonlyRootfs bernilai true.
- Baris 74-85  Melakukan pengujian berkala (retry loop hingga 30 kali) terhadap endpoint aplikasi http://127.0.0.1:8088/health dan memastikan endpoint mengembalikan status HTTP 200 (OK).
- Baris 87-102  Melakukan uji negatif terhadap endpoint private registry https://localhost:5000/v2/ menggunakan sertifikat CA tanpa kredensial, memastikan registry menolak akses anonim dengan status HTTP 401.
- Baris 104  Menampilkan total jumlah kontrol keamanan yang berhasil diverifikasi secara empiris (total 11 kontrol terverifikasi).
