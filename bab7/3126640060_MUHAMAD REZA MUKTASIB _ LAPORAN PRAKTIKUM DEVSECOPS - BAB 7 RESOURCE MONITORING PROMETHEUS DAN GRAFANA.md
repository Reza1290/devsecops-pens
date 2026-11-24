# LAPORAN PRAKTIKUM DEVSECOPS BAB 7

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
- **BAB II DASAR TEORI**
- - 2.1 Arsitektur Resource Monitoring (Prometheus, Exporters, dan Grafana)
- - 2.2 Model Pull (Scrape) dan Time-Series Database (TSDB)
- - 2.3 PromQL, Recording Rules, dan Alerting Rules
- - 2.4 Peta Konsep Resource Monitoring
- **BAB III METODOLOGI DAN ARSITEKTUR SISTEM**
- - 3.1 Spesifikasi Lingkungan Laboratorium VPS Linux
- - 3.2 Struktur Direktori dan File Proyek Bab 7
- - 3.3 Rancangan Service Orchestration dan Keamanan Monitoring Stack
- **BAB IV HASIL IMPLEMENTASI EMPIRIS DAN ANALISIS PENGUJIAN**
- - 4.1 Validasi Konfigurasi, Promtool Check, dan Unit Testing Rules
- - 4.2 Deployment Monitoring Stack dan Eksekusi Script Verifikasi
- - 4.3 Pengujian Kueri PromQL Live pada Prometheus API
- - 4.4 Pengujian Beban Container dan Aktivasi Alert ContainerHighCPU
- - 4.5 Negative Testing Kegagalan Target dan Pemulihan TargetDown
- - 4.6 Validasi Provisioning Datasource dan Dashboard Grafana via API
- - 4.7 Graceful Teardown dan Pembersihan Container
- - 4.8 Checklist Verifikasi Bab 7
- **BAB V KESIMPULAN**
- **EVALUASI DAN LATIHAN MANDIRI**
- **DAFTAR PUSTAKA**
- **PERNYATAAN PENGGUNAAN GENERATIVE AI**
- **LAMPIRAN: FILE KONFIGURASI DAN SCRIPT OTOMASI**

---

# BAB I — PENDAHULUAN

## **1.1 Latar Belakang**

Ekosistem aplikasi berbasis container bersifat dinamis dan *ephemeral*, di mana puluhan container dapat berjalan secara bersamaan di atas satu server host dengan siklus hidup yang cepat. Tanpa sistem pemantauan sumber daya (*resource monitoring*) yang terstruktur, tim operasional tidak memiliki visibilitas terhadap saturasi CPU, konsumsi *working set memory*, kapasitas *filesystem*, maupun kondisi kegagalan layanan secara *real-time*. Ketidakmampuan mendeteksi lonjakan beban kerja atau kebocoran memori (*memory leak*) sejak dini berisiko menyebabkan penurunan performa hingga penghentian proses paksa oleh kernel Linux melalui mekanisme *Out-Of-Memory Killer* (OOMKilled).

Pendekatan DevSecOps modern mengadopsi paradigma *Monitoring-as-Code* menggunakan Prometheus sebagai mesin pengumpul *metrics* time-series (*Time-Series Database* / TSDB) dan Grafana sebagai platform visualisasi. Melalui integrasi *Node Exporter* untuk memantau perangkat keras host dan *cAdvisor* (*Container Advisor*) untuk memantau konsumsi cgroup tiap container, seluruh indikator kesehatan infrastruktur dapat direkam, dievaluasi menggunakan aturan PromQL (*recording rules* dan *alerting rules*), diuji secara deterministik menggunakan `promtool`, serta divisualisasikan otomatis melalui *provisioning* Grafana. Praktikum Bab 7 ini dilaksanakan secara mandiri pada server VPS Linux untuk membuktikan seluruh alur kerja monitoring dan alerting tersebut secara empiris.

## **1.2 Tujuan Praktikum**

Praktikum Bab 7 ini memiliki tujuan utama sebagai berikut:

1. Membangun *monitoring stack* terisolasi menggunakan Docker Compose yang mengintegrasikan Prometheus, Node Exporter, cAdvisor, dan Grafana.

2. Mengonfigurasi *scrape target* dan aturan PromQL (*recording rules* serta *alerting rules*) dalam format *Monitoring-as-Code* yang tervalidasi secara deterministik menggunakan `promtool`.

3. Melakukan kueri PromQL secara langsung melalui API HTTP Prometheus untuk mengukur utilisasi CPU host, utilisasi memori host, serta peringkat container dengan konsumsi CPU tertinggi.

4. Menguji ketahanan sistem *alerting* secara empiris melalui simulasi lonjakan beban prosesor menggunakan container `load-generator` untuk memicu alarm `ContainerHighCPU`, serta *negative testing* penghentian `node-exporter` untuk memicu alarm `TargetDown`.

5. Memvalidasi otomatisasi *provisioning* *datasource* dan *dashboard* Grafana melalui REST API tanpa konfigurasi manual di interface web.

## **1.3 Ruang Lingkup dan Batasan Sistem**

Ruang lingkup pelaksanaan praktikum Bab 7 dibatasi pada aspek teknis berikut:

1. Lingkungan infrastruktur dijalankan pada server Virtual Private Server (VPS) Linux Ubuntu 22.04.5 LTS beralamat IP 43.173.2.7 dengan Docker Engine dan Docker Compose.

2. Layanan monitoring terdiri atas Prometheus versi `v3.14.0` pada port loopback `127.0.0.1:9090`, Grafana versi `13.1.4` pada port loopback `127.0.0.1:3000`, Node Exporter versi `v1.12.1`, cAdvisor versi `v0.60.5`, dan container beban `alpine:3.20` pada profil `load`.

3. Seluruh layanan terhubung dalam jaringan bridge internal `bab7-monitoring-net` dengan pembatasan port eksklusif pada interface `127.0.0.1`, pengaktifan `no-new-privileges`, serta pembatasan akses *read-only* pada volume konfigurasi.

---

# BAB II — DASAR TEORI

## **2.1 Arsitektur Resource Monitoring (Prometheus, Exporters, dan Grafana)**

Arsitektur *resource monitoring* pada praktikum ini memisahkan peran pengumpulan data, penyimpanan time-series, evaluasi peringatan, dan penyajian visual ke dalam komponen modular berikut:

1. **Prometheus Server** berperan sebagai komponen inti yang menarik *metrics* numerik secara berkala melalui protokol HTTP, menyimpannya ke dalam *Time-Series Database* (TSDB) lokal dengan masa retensi terkelola (`--storage.tsdb.retention.time=7d`), serta mengevaluasi ekspresi PromQL untuk menghasilkan *recording rules* dan *alerting rules*.

2. **Node Exporter** berperan sebagai agen pembaca statistik sistem operasi dan perangkat keras host Linux, meliputi waktu CPU per mode (`user`, `system`, `idle`, `iowait`), pemakaian RAM (`MemTotal`, `MemAvailable`), serta kapasitas disk pada partisi host yang di-*mount* secara *read-only* (`/:/host:ro,rslave`).

3. **cAdvisor (Container Advisor)** berperan membaca statistik pemakaian sumber daya di level cgroup kernel Linux untuk setiap container yang berjalan pada daemon Docker, termasuk utilisasi CPU per core, *working set memory*, serta lalu lintas jaringan container.

4. **Grafana** berperan sebagai interface visualisasi dan *observability* yang membaca data dari Prometheus (serta *datasource* pendukung) untuk menampilkannya dalam bentuk panel *stat* dan *timeseries* yang terprovisi otomatis melalui file YAML dan JSON.

## **2.2 Model Pull (Scrape) dan Time-Series Database (TSDB)**

Prometheus mengadopsi model *pull* (*scrape model*), di mana server Prometheus secara aktif melakukan permintaan HTTP GET ke endpoint `/metrics` pada setiap target dalam interval tetap (`scrape_interval: 15s`, `scrape_timeout: 10s`). Model ini memiliki keunggulan krusial dibandingkan model *push* murni:

1. Deteksi ketersediaan target secara instan melalui *metrics* sintetis `up`, di mana kegagalan koneksi HTTP langsung menghasilkan nilai `0` dan memicu evaluasi alarm ketersediaan (`TargetDown`).

2. Perlindungan terhadap lonjakan trafik berlebih pada server monitoring karena frekuensi scraping dikendalikan penuh oleh server Prometheus.

3. Penyederhanaan konfigurasi layanan target yang cukup mengekspos endpoint metrik tanpa perlu mengelola agen pengiriman (*push agent*) eksternal.

Setiap sampel data disimpan dalam TSDB sebagai rangkaian pasangan *timestamp* dan nilai *float64* yang diidentifikasi secara unik oleh nama *metric* serta himpunan pasangan *key-value* label.

## **2.3 PromQL, Recording Rules, dan Alerting Rules**

*Prometheus Query Language* (PromQL) merupakan bahasa kueri fungsional untuk mengolah data time-series. Untuk tipe data *Counter* yang nilainya terus meningkat secara kumulatif (seperti `node_cpu_seconds_total` dan `container_cpu_usage_seconds_total`), penggunaan fungsi `rate(...[1m])` atau `rate(...[5m])` wajib diterapkan guna menghitung laju perubahan per detik sekaligus menangani kondisi *counter reset* saat sistem dimulai ulang.

Agar kueri yang kompleks tetap efisien, Prometheus mendukung dua jenis aturan evaluasi:

1. **Recording Rules** melakukan precompute ekspresi PromQL secara periodik (misalnya `instance:node_cpu_utilisation:ratio_rate5m` dan `container:cpu_usage_cores:rate1m`) dan menyimpan hasilnya sebagai *metrics* baru di TSDB agar panel *dashboard* dapat dimuat cepat.

2. **Alerting Rules** mengevaluasi kondisi ambang batas secara kontinu dan menuntut konsistensi kondisi selama durasi `for` (misalnya `for: 1m` pada `TargetDown` dan `ContainerHighCPU`) sebelum mengubah status dari `pending` menjadi `firing`, sehingga mencegah alarm palsu akibat fluktuasi sesaat.

## **2.4 Peta Konsep Resource Monitoring**

Alur kerja menyeluruh dari pengumpulan metrik oleh *exporter*, penyimpanan TSDB Prometheus, evaluasi aturan, hingga visualisasi pada *dashboard* Grafana dirangkum pada Gambar 2.1.

![](images/peta_konsep_monitoring.png)

---

# BAB III — METODOLOGI DAN ARSITEKTUR SISTEM

## **3.1 Spesifikasi Lingkungan Laboratorium VPS Linux**

Seluruh tahapan praktikum Bab 7 dijalankan secara langsung pada server VPS Linux dengan spesifikasi sistem berikut:

- Sistem Operasi Linux Ubuntu 22.04.5 LTS kernel x86_64 5.15.0-134-generic
- Alamat IP Server Host 43.173.2.7
- Akun Eksekusi ubuntu (UID 1000, GID 1000) dengan hak sudo
- Platform Container Docker Engine Community dan Docker Compose
- Layanan Monitoring `prom/prometheus:v3.14.0`, `grafana/grafana:13.1.4`, `prom/node-exporter:v1.12.1`, `ghcr.io/google/cadvisor:v0.60.5`, dan `alpine:3.20`
- Direktori Kerja Utama `/home/ubuntu/docker-lab/bab-7`

## **3.2 Struktur Direktori dan File Proyek Bab 7**

Struktur file laboratorium pada `/home/ubuntu/docker-lab/bab-7` memisahkan file orchestration, konfigurasi Prometheus, aturan evaluasi, skenario *unit test*, *provisioning* Grafana, dan *script* verifikasi.

![](images/step1_structure.png)
Hierarki komponen utama pada proyek Bab 7 meliputi:

1. File root proyek terdiri atas `compose.yaml`, `.env`, `.env.example`, dan `.gitignore`.

2. Direktori `prometheus/` memuat `prometheus.yml`, subdirektori `rules/` (`recording-rules.yml` dan `alert-rules.yml`), serta subdirektori `tests/` (`rules.test.yml`).

3. Direktori `grafana/` memuat `provisioning/datasources/datasources.yml`, `provisioning/dashboards/provider.yml`, serta template *dashboard* `dashboards/bab-7-overview.json`.

4. Direktori `scripts/` memuat `verify-stack.sh` untuk validasi otomatis kesehatan *stack* monitoring.

## **3.3 Rancangan Service Orchestration dan Keamanan Monitoring Stack**

Orkestrasi layanan pada `compose.yaml` menerapkan beberapa kontrol keamanan dan keandalan operasional:

1. **Isolasi Jaringan dan Port Loopback** di mana seluruh container berkomunikasi lewat jaringan internal `bab7-monitoring-net`, sementara interface web Prometheus (`9090`) dan Grafana (`3000`) hanya diekspos pada alamat `127.0.0.1` agar tidak terekspos ke internet publik.

2. **Pembatasan Hak Akses Runtime** dengan mengaktifkan `security_opt: no-new-privileges:true` pada layanan Prometheus, Grafana, Node Exporter, dan `load-generator`, serta `read_only: true` pada Node Exporter dan `load-generator`.

3. **Isolasi Beban Uji via Docker Profile** di mana layanan `load-generator` menggunakan `profiles: ["load"]` dengan pembatasan `cpus: 0.50` dan `mem_limit: 64m` sehingga tidak berjalan secara default sebelum pengujian beban dieksekusi.

---

# BAB IV — HASIL IMPLEMENTASI EMPIRIS DAN ANALISIS PENGUJIAN

## **4.1 Validasi Konfigurasi, Promtool Check, dan Unit Testing Rules**

Sebelum meluncurkan seluruh layanan monitoring ke latar belakang, integritas konfigurasi `compose.yaml`, validitas sintaks JSON *dashboard* Grafana, konfigurasi Prometheus, serta logika *alerting rules* diuji secara statis dan deterministik.

Perintah eksekusi validasi pada Langkah 1:

```bash
cd ~/docker-lab/bab-7
docker compose config --quiet && python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null && echo '[PASS] compose.yaml & dashboard JSON valid'
docker compose run -T --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose run -T --rm --no-deps --entrypoint /bin/promtool prometheus test rules /etc/prometheus/tests/rules.test.yml
```

![](images/step2_promtool.png)
Analisis hasil pengujian Langkah 1:

1. Validasi `docker compose config --quiet` dan `python3 -m json.tool` mengembalikan status `[PASS] compose.yaml & dashboard JSON valid`, memastikan tidak ada kesalahan sintaks YAML maupun JSON pada template *dashboard*.

2. Perintah `promtool check config /etc/prometheus/prometheus.yml` mengonfirmasi konfigurasi utama valid dan menemukan 2 file aturan (`recording-rules.yml` dengan 5 *rules* dan `alert-rules.yml` dengan 5 *rules*) berstatus `SUCCESS`.

3. Perintah `promtool test rules /etc/prometheus/tests/rules.test.yml` mengeksekusi simulasi time-series `up=1 0 0 0` dan memverifikasi bahwa aturan `TargetDown` aktif tepat pada menit evaluasi ke-2 (`eval_time: 2m`) dengan keluaran `SUCCESS`.

## **4.2 Deployment Monitoring Stack dan Eksekusi Script Verifikasi**

Setelah seluruh validasi statis dinyatakan lulus, *stack* monitoring diluncurkan menggunakan Docker Compose dan diverifikasi menggunakan *script* `scripts/verify-stack.sh`.

Perintah eksekusi deployment dan verifikasi:

```bash
cd ~/docker-lab/bab-7
docker compose up -d
sleep 20
docker compose ps
./scripts/verify-stack.sh
```

![](images/step3_deploy_verify.png)
Hasil observasi deployment membuktikan:

1. Keempat layanan utama (`bab-7-prometheus-1`, `bab-7-grafana-1`, `bab-7-node-exporter-1`, dan `bab-7-cadvisor-1`) berstatus `Up`, dengan `cadvisor` berstatus `healthy`.

2. *Script* `./scripts/verify-stack.sh` mengonfirmasi kesiapan endpoint `http://127.0.0.1:9090/-/ready` (Prometheus) dan `http://127.0.0.1:3000/api/health` (Grafana).

3. Minimal tiga target *scrape* tercatat berstatus `up`, seluruh 4 kueri PromQL dasar mengembalikan status `success`, dan verifikasi ulang aturan oleh `promtool` di dalam container aktif berjalan tanpa galat (`[PASS] Verifikasi dasar stack selesai.`).

## **4.3 Pengujian Kueri PromQL Live pada Prometheus API**

Setelah Prometheus menyelesaikan beberapa siklus scraping (`scrape_interval: 15s`), pengujian kueri PromQL secara langsung dilakukan melalui endpoint HTTP API `/api/v1/query` pada port `9090`.

![](images/step4_promql.png)
Analisis keluaran kueri PromQL riil dari server VPS:

1. Kueri `up` membuktikan ketiga target (`cadvisor:8080`, `node-exporter:9100`, dan `prometheus:9090`) berada pada status `up=1`.

2. Kueri `instance:node_cpu_utilisation:ratio_rate5m * 100` mencatat utilisasi CPU host aktual pada VPS sebesar `41.25%`.

3. Kueri `instance:node_memory_utilisation:ratio * 100` mencatat utilisasi memori host aktual pada VPS sebesar `67.66%`.

4. Kueri `topk(3, container:cpu_usage_cores:rate1m)` menampilkan tiga container dengan konsumsi CPU tertinggi saat kondisi normal, yakni `trekour-production-rabbitmq-1` (`0.0703 cores`), `bab-7-cadvisor-1` (`0.0599 cores`), dan `bab-7-prometheus-1` (`0.0155 cores`).

Selain melalui API CLI, visualisasi kueri PromQL `instance:node_cpu_utilisation:ratio_rate5m * 100` juga diverifikasi pada antarmuka web **Prometheus Graph UI** (`http://127.0.0.1:9090`):

![](images/ui_prometheus_graph.png)
## **4.4 Pengujian Beban Container dan Aktivasi Alert ContainerHighCPU**

Pengujian saturasi CPU dan pemicuan *alert* dilakukan dengan mengaktifkan container `load-generator` melalui profil `load` (`cpus: 0.50`) yang menjalankan *infinite loop* selama kurang lebih dua menit agar melewati ambang batas `> 0.30` selama durasi stabilisasi `for: 1m`.

![](images/step5_load_alert.png)
Analisis hasil pengujian beban:

1. Layanan `bab-7-load-generator-1` terkonfirmasi aktif pada profil `load` dan langsung menduduki peringkat pertama pada kueri `topk(3, container:cpu_usage_cores:rate1m)` dengan konsumsi CPU aktual sebesar `0.4928 cores` (mendekati batas kuota cgroup `0.50` core).

2. Kueri `ALERTS{alertname="ContainerHighCPU"}` mengonfirmasi status alarm bertransisi aktif menjadi `ContainerHighCPU [firing] container=bab-7-load-generator-1`.

3. Setelah bukti tertangkap, container `load-generator` dihentikan dan dihapus (`docker compose --profile load stop load-generator && docker compose --profile load rm -f load-generator`) agar beban CPU host kembali normal.

## **4.5 Negative Testing Kegagalan Target dan Pemulihan TargetDown**

Pengujian skenario kegagalan (*negative testing*) dilakukan dengan menghentikan layanan `node-exporter` secara sengaja untuk memverifikasi respons deteksi dini `TargetDown`, kemudian menyalakannya kembali untuk membuktikan pemulihan otomatis (*self-recovery*).

![](images/step6_negative_test.png)
Hasil pengujian *negative testing* membuktikan:

1. Setelah `docker compose stop node-exporter` dijalankan dan melewati masa evaluasi `1m`, kueri `up{job="node-exporter"}` langsung berubah menjadi `0`.

2. Kueri `ALERTS{alertname="TargetDown"}` mengembalikan status aktif `TargetDown [firing] job=node-exporter`.

3. Setelah `docker compose start node-exporter` dieksekusi dan melewati satu siklus *scrape* berikutnya, kueri `up{job="node-exporter"}` kembali pulih menjadi `up=1` secara otomatis.

## **4.6 Validasi Provisioning Datasource dan Dashboard Grafana via API**

Integrasi *provisioning* Grafana diverifikasi secara terprogram melalui REST API pada port `127.0.0.1:3000` menggunakan kredensial admin pada file `.env`.

![](images/step7_grafana.png)
Hasil verifikasi API Grafana mengonfirmasi:

1. Endpoint `/api/health` merespons status database `ok` dengan versi `Grafana 13.1.4`.

2. Endpoint `/api/datasources` mengonfirmasi dua *datasource* terprovisi otomatis: `Prometheus Bab 7` (`type=prometheus`, `default=True`) dan `PostgreSQL Logs Bab 6` (`type=grafana-postgresql-datasource`, `default=False`).

3. Endpoint `/api/dashboards/uid/bab7-resource-monitoring` mengonfirmasi *dashboard* berjudul **Bab 7 - Resource Monitoring** telah terpasang beserta lima panel utamanya: Panel 1 (`Jumlah Target Up [stat]`), Panel 2 (`Utilisasi CPU Host [timeseries]`), Panel 3 (`Utilisasi Memori Host [timeseries]`), Panel 4 (`Top 5 CPU Container [timeseries]`), dan Panel 5 (`Top 5 Memori Container [timeseries]`).

Tampilan langsung *dashboard* **Bab 7 - Resource Monitoring** pada antarmuka web **Grafana** (`http://127.0.0.1:3000`) setelah login menggunakan kredensial admin pada `.env` disajikan pada tangkapan layar berikut:

![](images/ui_grafana_dashboard.png)
## **4.7 Graceful Teardown dan Pembersihan Container**

Pada tahap akhir praktikum, status seluruh container diperiksa ulang sebelum dilakukan penghentian dan pembersihan seluruh layanan beserta jaringan virtual `bab7-monitoring-net` secara tertib agar tidak membebani memori RAM server VPS.

![](images/step8_teardown.png)
Perintah `docker compose --profile load down --remove-orphans` berhasil menghentikan serta menghapus seluruh container praktikum Bab 7 (`cadvisor`, `node-exporter`, `grafana`, `prometheus`) dan jaringan `bab7-monitoring-net` dengan bersih.

## **4.8 Checklist Verifikasi Bab 7**

Seluruh kriteria kelulusan praktikum Bab 7 terverifikasi terpenuhi sebagaimana dirangkum pada Tabel 4.1.

| No | Komponen Verifikasi | Hasil Pengujian Aktual pada VPS | Status |
|:--:|:--------------------|:--------------------------------|:------:|
| 1 | Validasi Config & Dashboard JSON | `compose.yaml` dan `bab-7-overview.json` lolos validasi sintaks tanpa error | **PASS** |
| 2 | Unit Testing Promtool | `check config` (10 rules) dan `test rules` (`TargetDown`) berstatus `SUCCESS` | **PASS** |
| 3 | Target Scrape Prometheus | Ketiga target (`prometheus`, `node-exporter`, `cadvisor`) berstatus `up=1` | **PASS** |
| 4 | Kueri PromQL Live | CPU Host `41.25%`, Mem Host `67.66%`, dan `topk(3)` container terbaca valid | **PASS** |
| 5 | Uji Beban & Alert `ContainerHighCPU` | `load-generator` memakai `0.4928 cores` dan memicu status `firing` | **PASS** |
| 6 | Negative Testing `TargetDown` | Penghentian `node-exporter` memicu `up=0` serta `TargetDown [firing]`, lalu pulih `up=1` | **PASS** |
| 7 | Provisioning Grafana API | Grafana `13.1.4` memuat 2 *datasource* dan 5 panel *dashboard* otomatis | **PASS** |

---

# BAB V — KESIMPULAN

Berdasarkan pelaksanaan praktikum Bab 7 secara mandiri dan pengujian empiris pada server VPS Linux, dapat disimpulkan beberapa hal utama sebagai berikut:

1. Implementasi arsitektur *Monitoring-as-Code* menggunakan Prometheus `v3.14.0`, Node Exporter `v1.12.1`, cAdvisor `v0.60.5`, dan Grafana `13.1.4` berhasil menyediakan visibilitas penuh terhadap utilisasi CPU host (`41.25%`), memori host (`67.66%`), serta konsumsi CPU dan memori per container secara terisolasi di balik alamat loopback `127.0.0.1`.

2. Penggunaan `promtool check config` dan `promtool test rules` terbukti efektif memvalidasi sintaks konfigurasi serta logika 5 *recording rules* dan 5 *alerting rules* secara deterministik sebelum stack dijalankan.

3. Pengujian empiris membuktikan bahwa aturan evaluasi peringatan berfungsi akurat pada kondisi nyata: lonjakan beban CPU container `load-generator` hingga `0.4928 cores` memicu alarm `ContainerHighCPU [firing]`, sedangkan penghentian layanan `node-exporter` memicu alarm `TargetDown [firing]` yang otomatis pulih (`up=1`) setelah layanan dijalankan kembali.

4. Mekanisme *provisioning* otomatis Grafana berhasil menyediakan *datasource* default `Prometheus Bab 7` dan *dashboard* 5 panel `Bab 7 - Resource Monitoring` secara konsisten tanpa konfigurasi manual.

---

# EVALUASI DAN LATIHAN MANDIRI

Berikut adalah analisis dan jawaban teknis atas lima pertanyaan evaluasi praktikum Bab 7:

1. **Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**  
   *Scrape model* (pull) memberikan kendali penuh kepada server Prometheus atas waktu dan frekuensi scraping *metrics*, sehingga Prometheus dapat mendeteksi target yang mati secara instan ketika endpoint HTTP gagal dijangkau (`up == 0`). Model ini juga melindungi server monitoring dari banjir trafik (*overwhelmed*) akibat ribuan container mengirim data serentak, serta menyederhanakan arsitektur karena target cukup mengekspos endpoint `/metrics`.

2. **Apa dampak `scrape_interval` terlalu kecil terhadap storage dan network?**  
   Pengaturan `scrape_interval` yang terlampau kecil (misalnya `1s` dibanding `15s`) meningkatkan frekuensi permintaan HTTP hingga 15 kali lipat, membebani *bandwidth* jaringan internal serta konsumsi CPU target. Pada sisi penyimpanan TSDB, jumlah sampel yang masuk meningkat drastis sehingga mempercepat pemakaian RAM (*head block*) dan kapasitas disk, serta memperlambat eksekusi kueri agregasi rentang panjang.

3. **Mengapa fungsi `rate` diperlukan untuk counter seperti `node_cpu_seconds_total`?**  
   Karena tipe data *Counter* nilainya selalu bertambah secara kumulatif sejak sistem menyala, sehingga menampilkan nilai mentah hanya menghasilkan grafik garis naik tanpa makna performa aktual. Fungsi `rate(node_cpu_seconds_total[5m])` menghitung laju perubahan per detik dalam jendela waktu tertentu sekaligus otomatis menangani kondisi *counter reset* ketika host atau container mengalami *reboot*.

4. **Apa indikator awal container mengalami memory pressure?**  
   Indikator awal yang paling akurat adalah naiknya metrik `container_memory_working_set_bytes` mendekati batas `mem_limit` cgroup container, karena *working set memory* mencerminkan memori fisik aktif yang tidak dapat dilepas oleh kernel seperti *page cache*. Kenaikan stabil tanpa pelepasan menandakan potensi *memory leak* yang disertai peningkatan *page faults* dan *CPU throttling* sebelum container dimatikan paksa oleh *OOMKiller*.

5. **Bagaimana menghubungkan alert metrics dengan pencarian log?**  
   Korelasi dilakukan dengan mencocokkan jendela waktu kejadian (*timestamp*) dan label metadata seperti nama container (`container_name` atau `tag`) dari peringatan Prometheus yang berstatus `firing` ke sistem pencarian log terpusat pada rentang waktu yang sama, sehingga akar penyebab teks kesalahan di balik lonjakan metrik dapat ditemukan dengan cepat.

---

# DAFTAR PUSTAKA

1. Prometheus Authors. (2026). *Prometheus Documentation: Overview, Configuration, Querying (PromQL), and Recording/Alerting Rules*. Cloud Native Computing Foundation (CNCF). https://prometheus.io/docs/

2. Grafana Labs. (2026). *Grafana Documentation: Provisioning Datasources and Dashboards*. Grafana Labs. https://grafana.com/docs/grafana/latest/administration/provisioning/

3. Google & CNCF. (2025). *cAdvisor (Container Advisor) Resource Usage and Performance Analysis*. GitHub Repository. https://github.com/google/cadvisor

4. Docker Documentation. (2026). *Docker Compose File Reference and Resource Constraints*. Docker Inc. https://docs.docker.com/compose/

---

# PERNYATAAN PENGGUNAAN GENERATIVE AI

Dalam penyusunan laporan praktikum ini, penulis memanfaatkan teknologi Generative AI semata-mata sebagai alat bantu untuk memeriksa tata bahasa, memperbaiki suku kata, dan menyempurnakan penulisan kalimat agar sesuai dengan kaidah penulisan akademik yang baik dan benar. Seluruh materi teknis, konfigurasi sistem, pelaksanaan pengujian langsung pada server VPS Linux, serta analisis data dan kesimpulan disusun dan dipertanggungjawabkan sepenuhnya oleh penulis.

---

# LAMPIRAN — FILE KONFIGURASI DAN SCRIPT OTOMASI BAB 7

## **Lampiran 1: File `compose.yaml`**

Lokasi: `~/docker-lab/bab-7/compose.yaml`

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
      - --web.console.libraries=/usr/share/prometheus/console_libraries
      - --web.console.templates=/usr/share/prometheus/consoles
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks:
      - monitoring-net
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
      GRAFANA_DB_USER: ${GRAFANA_DB_USER}
      GRAFANA_DB_PASSWORD: ${GRAFANA_DB_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - monitoring-net
    depends_on:
      - prometheus
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.12.1
    command:
      - --path.rootfs=/host
      - --collector.filesystem.mount-points-exclude=^/(dev|proc|sys|var/lib/docker/.+|var/lib/containers/storage/.+)($|/)
    pid: host
    volumes:
      - /:/host:ro,rslave
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks:
      - monitoring-net
    restart: unless-stopped

  load-generator:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - while :; do :; done
    cpus: 0.50
    mem_limit: 64m
    profiles:
      - load
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true

volumes:
  prom-data:
  grafana-data:

networks:
  monitoring-net:
    name: bab7-monitoring-net
    driver: bridge
```

## **Lampiran 2: File `prometheus/prometheus.yml`**

Lokasi: `~/docker-lab/bab-7/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"

rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100

  - job_name: cadvisor
    static_configs:
      - targets:
          - cadvisor:8080
```

## **Lampiran 3: File `prometheus/rules/recording-rules.yml`**

Lokasi: `~/docker-lab/bab-7/prometheus/rules/recording-rules.yml`

```yaml
groups:
  - name: bab7-resource-recording
    interval: 15s
    rules:
      - record: instance:node_cpu_utilisation:ratio_rate5m
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )

      - record: instance:node_memory_utilisation:ratio
        expr: |
          1 - (
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          )

      - record: instance:node_filesystem_avail:ratio
        expr: |
          node_filesystem_avail_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }
          /
          node_filesystem_size_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }

      - record: container:cpu_usage_cores:rate1m
        expr: |
          sum by (name) (
            rate(container_cpu_usage_seconds_total{name!=""}[1m])
          )

      - record: container:memory_working_set_bytes:sum
        expr: |
          sum by (name) (
            container_memory_working_set_bytes{name!=""}
          )
```

## **Lampiran 4: File `prometheus/rules/alert-rules.yml`**

Lokasi: `~/docker-lab/bab-7/prometheus/rules/alert-rules.yml`

```yaml
groups:
  - name: bab7-resource-alerts
    interval: 15s
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
          category: availability
        annotations:
          summary: "Target {{ $labels.instance }} tidak dapat discrape"
          description: "Job {{ $labels.job }} gagal discrape selama sedikitnya satu menit."

      - alert: HostHighCPU
        expr: instance:node_cpu_utilisation:ratio_rate5m > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Utilisasi CPU host melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: HostLowAvailableMemory
        expr: instance:node_memory_utilisation:ratio > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Memori host yang digunakan melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: ContainerHighCPU
        expr: container:cpu_usage_cores:rate1m > 0.30
        for: 1m
        labels:
          severity: info
          category: saturation
        annotations:
          summary: "Container {{ $labels.name }} memakai CPU tinggi"
          description: "Rata-rata satu menit adalah {{ $value }} core CPU."

      - alert: PrometheusRuleEvaluationFailure
        expr: increase(prometheus_rule_evaluation_failures_total[5m]) > 0
        for: 1m
        labels:
          severity: warning
          category: monitoring
        annotations:
          summary: "Evaluasi rule Prometheus mengalami kegagalan"
          description: "Periksa status rule, ekspresi PromQL, dan log Prometheus."
```

## **Lampiran 5: File `prometheus/tests/rules.test.yml`**

Lokasi: `~/docker-lab/bab-7/prometheus/tests/rules.test.yml`

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'

    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
        exp_alerts:
          - exp_labels:
              job: node-exporter
              instance: node-exporter:9100
              severity: warning
              category: availability
            exp_annotations:
              summary: "Target node-exporter:9100 tidak dapat discrape"
              description: "Job node-exporter gagal discrape selama sedikitnya satu menit."
```

## **Lampiran 6: File Provisioning Grafana (`datasources.yml` dan `provider.yml`)**

Lokasi: `~/docker-lab/bab-7/grafana/provisioning/datasources/datasources.yml`

```yaml
apiVersion: 1

deleteDatasources:
  - name: Prometheus Bab 7
    orgId: 1
  - name: PostgreSQL Logs Bab 6
    orgId: 1

datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      timeInterval: 15s

  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    access: proxy
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    editable: false
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
    jsonData:
      database: ${POSTGRES_DB}
      sslmode: disable
      postgresVersion: 1600
      timescaledb: false
```

Lokasi: `~/docker-lab/bab-7/grafana/provisioning/dashboards/provider.yml`

```yaml
apiVersion: 1

providers:
  - name: DevSecOps Lab
    orgId: 1
    folder: DevSecOps Lab
    type: file
    disableDeletion: false
    allowUiUpdates: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: false
```

## **Lampiran 7: File `scripts/verify-stack.sh`**

Lokasi: `~/docker-lab/bab-7/scripts/verify-stack.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

wait_http() {
    local name="$1"
    local url="$2"

    for attempt in {1..30}; do
        if curl -fsS "$url" >/dev/null; then
            echo "[PASS] $name siap: $url"
            return 0
        fi
        sleep 2
    done

    echo "[FAIL] $name tidak siap: $url" >&2
    return 1
}

wait_http "Prometheus" "http://127.0.0.1:9090/-/ready"
wait_http "Grafana" "http://127.0.0.1:3000/api/health"

targets="$(curl -fsS http://127.0.0.1:9090/api/v1/targets)"
up_count="$(grep -o '"health":"up"' <<<"$targets" | wc -l | tr -d ' ' || true)"
down_count="$(grep -o '"health":"down"' <<<"$targets" | wc -l | tr -d ' ' || true)"

if (( up_count >= 3 && down_count == 0 )); then
    echo "[PASS] Sedikitnya tiga target berstatus up."
else
    echo "[FAIL] Target up=$up_count, down=$down_count." >&2
    exit 1
fi

for expression in \
    'up' \
    'instance:node_cpu_utilisation:ratio_rate5m' \
    'instance:node_memory_utilisation:ratio' \
    'container_memory_working_set_bytes'; do
    response="$(
        curl -fsS --get \
            --data-urlencode "query=$expression" \
            http://127.0.0.1:9090/api/v1/query
    )"

    if [[ "$response" == *'"status":"success"'* ]]; then
        echo "[PASS] PromQL valid: $expression"
    else
        echo "[FAIL] PromQL gagal: $expression" >&2
        exit 1
    fi
done

docker compose exec -T prometheus \
    promtool check config /etc/prometheus/prometheus.yml

docker compose exec -T prometheus \
    promtool check rules \
    /etc/prometheus/rules/recording-rules.yml \
    /etc/prometheus/rules/alert-rules.yml

echo "[PASS] Verifikasi dasar stack selesai."
```
