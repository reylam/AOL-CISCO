# Keputusan & Asumsi Desain Jaringan — AOL Computer Network

Dokumen ini merangkum seluruh keputusan dan asumsi desain arsitektur kelompok untuk proyek **AOL Computer Network (CPEN6247001)** — perancangan jaringan 3 lantai di **BINUS University Kampus Anggrek** menggunakan **Cisco Packet Tracer**, yang telah **diselaraskan penuh terhadap denah resmi** (`denah/lantai5_anggrek.png`, `denah/lantai6_anggrek.png`, dan `denah/lantai7_anggrek.png`).

---

## 1. Ruang Lingkup, Referensi Denah, & Kriteria Penilaian

* **Lokasi:** BINUS University Kampus Anggrek — **Lantai 5, Lantai 6, dan Lantai 7** (**Gedung Lama di sisi kiri**, **Zona Tengah di tengah**, **Gedung Baru di sisi kanan**).
* **Referensi Denah Resmi:**
  * `denah/lantai5_anggrek.png` — Lantai 5 (Gedung Lama `501–510`, Zona Tengah `512–515` & `SAC`, Gedung Baru `521–529` & `Auditorium`).
  * `denah/lantai6_anggrek.png` — Lantai 6 (Gedung Lama `601–604` Kelas & `605–610` Lab, Zona Tengah `Software Laboratory Center (SLC)` & `Server SLC`, Gedung Baru `621–631` Lab).
  * `denah/lantai7_anggrek.png` — Lantai 7 (Gedung Lama `701–710` Lab, Zona Tengah `BNLC`, `Software Laboratory Center (SLC)`, & 3 Lab kecil `711A/711B/711C`, Gedung Baru `721–723, 725, 727, 729` Lab Standar + Lab Besar `724` + Lab Bahasa Besar `730`).
  * Sumber portal: `DENAH-KAMPUS-BINUS.docx` (`https://online.binus.ac.id/kampus-anggrek/`).
* **Bobot Rubrik AOL (`soalAOL.docx`):**
  1. Perangkat, jenis media, konektor, & perhitungan panjang kabel — **15%**
  2. IP Addressing & Subnetting (VLSM) — **40%**
  3. Routing (3 lantai + core) — **30%**
  4. Application Layer (Web/HTTP, Email/SMTP-POP3, DNS) — **15%**

---

## 2. Profil Ruangan & Asumsi Kebutuhan Host

**Asumsi Umum:**
* Setiap orang (mahasiswa, dosen, asisten lab, dan staf) diasumsikan membawa **1 HP + 1 Laptop** (**2 perangkat wireless**) yang terhubung ke Access Point.
* **PC** (serta **Server**) menggunakan **Fixed (Static) IP**; perangkat wireless (HP & Laptop) mendapatkan IP otomatis dari **DHCP Pool** di router lantai masing-masing.
* Ruang utilitas non-jaringan pada denah (**WC**, **Elevator**, **Escalator**, dan ruang tangga) tidak dialokasikan subnet.

| Tipe Ruangan | Contoh di Denah | Kapasitas Orang | Wireless (2/orang) | Perangkat Kabel (Fixed IP) | Access Point | Estimasi Total Host / Ruangan | Ukuran Subnet VLSM |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Auditorium** | `Auditorium` (Lt. 5, Gedung Baru) | 600 orang | 1.200 | 5 PC | 6 AP *(1 Switch khusus)* | **1.205** *(+6 AP & 1 GW = 1.212)* | **`/21`** (2.046 usable) |
| **Lab Komputer Besar** *(3× ruang standar)* | `724` (Lt. 7, Gedung Baru) | 120 mhs + 2 aslab + 1 dosen = **123** | 246 | 123 PC | 2 AP | **369** *(+2 AP & 1 GW = 372)* | **`/23`** (510 usable) |
| **Lab Bahasa Besar** *(2× ruang 630/631)* | `730` (Lt. 7, Gedung Baru) | 60 mhs + 1 aslab + 1 dosen = **62** | 124 | 62 PC | 2 AP | **186** *(+2 AP & 1 GW = 189)* | **`/24`** (254 usable) |
| **Ruang Kelas Standar** | `501–510`, `512–515`, `521–529`, `601–604` | 60 mhs + 1 dosen = **61** | 122 | 1 PC dosen | 1 AP | **123** *(+1 AP & 1 GW = 125)* | **`/25`** (126 usable) |
| **Lab Komputer Standar** | `605–610`, `621–631`, `701–710`, `721–723`, `725`, `727`, `729` | 39 mhs + 1 aslab + 1 dosen = **41** | 82 | 41 PC | 1 AP | **123** *(+1 AP & 1 GW = 125)* | **`/25`** (126 usable) |
| **SLC Lantai 6** *(ruang operasional besar)* | `Software Laboratory Center` (Lt. 6, Tengah) | 35 aslab/staf | 70 | 35 PC | 1 AP | **105** *(+1 AP & 1 GW = 107)* | **`/25`** (126 usable) |
| **Lab Kecil (`711A/B/C`)** | `711A`, `711B`, `711C` (Lt. 7, Tengah) | 15 orang (13 mhs + 1 aslab + 1 dosen) | 30 | 15 PC | 1 AP | **45** *(+1 AP & 1 GW = 47)* | **`/26`** (62 usable) |
| **Ruang Layanan / Kantor** | `SAC` (Lt. 5), `BNLC` & `SLC Lt. 7` (Lt. 7) | 18–20 orang | 36–40 | 10–18 PC | 1 AP | **46–54** *(+1 AP & 1 GW = 48–56)* | **`/26`** (62 usable) |
| **Ruang Server (`Server SLC`)** | `Server SLC` (Core / Lt. 6 Tengah) | — | 0 | 3 Server (DNS, Web, Email) | 0 | **3** *(+1 GW = 4)* | **`/29`** (6 usable) |

> **Keputusan Final VLSM (Revisi Review Dosen):** Untuk menghindari kompleksitas dan beban berlebih dari 70+ VLAN per ruangan, jaringan menggunakan **subnetting VLSM langsung per zona** (**tanpa VLAN** dan **tanpa trunking**): 3 switch zona pada tiap lantai terhubung langsung ke 3 port routed GigabitEthernet (`Gig0/0`, `Gig0/1`, `Gig0/2`) di router lantai masing-masing, menghasilkan total hanya **13 subnet VLSM kontigu** (`1 × /20`, `5 × /21`, `1 × /22`, `1 × /24`, `1 × /25`, `1 × /29`, `3 × /30`). Core menggunakan **Router biasa (`2911`)**, bukan MLS Core. Seluruh Access Point menggunakan **1 SSID seragam (`Default`)** dengan **MAC Address Filter per AP** agar tiap perangkat wireless tetap terhubung ke AP ruangannya sendiri.

---

## 3. Komposisi Lantai & Distribusi Zona (Sesuai Denah Resmi)

Kampus Anggrek memiliki panjang **> 200 meter**, sehingga tiap lantai dibagi menjadi **3 zona** sesuai struktur fisik pada denah (**Gedung Lama / Sayap Kiri**, **Zona Tengah / Area Elevator**, dan **Gedung Baru / Sayap Kanan**) dengan masing-masing switch agar seluruh tarikan kabel UTP Cat6 tetap berada di bawah batas 100 meter.

### Asumsi Dimensi Gedung (untuk Perhitungan Panjang Kabel)
* **Panjang total gedung:** `200 meter` (Gedung Lama `~67 m` + Zona Tengah `~66 m` + Gedung Baru `~67 m`).
* **Lebar gedung:** `50 meter` (koridor & atrium di tengah, deretan ruangan di sisi atas dan bawah).
* **Tinggi antar lantai:** `4 meter`.
* **Posisi Core & Ruang Server (`Server SLC`):** Sesuai `denah/lantai6_anggrek.png`, **`Server SLC`** berada di **Zona Tengah Lantai 6** (lantai tengah di antara Lt. 5 dan Lt. 7). Penempatan **`Core-Router` (`2911`)** di ruang MDF / `Server SLC` sejajar vertikal dengan `Router-L5`, `Router-L6`, dan `Router-L7` di Zona Tengah tiap lantai meminimalkan panjang kabel backbone vertikal.

### Inventaris Ruangan Aktual per Lantai & Zona (Total 71 Ruangan)

| Lantai | Total Ruangan | Gedung Lama *(Sayap Kiri)* | Zona Tengah *(Area Elevator)* | Gedung Baru *(Sayap Kanan)* |
| :--- | :--- | :--- | :--- | :--- |
| **Lantai 5** | **1 Auditorium, 23 Kelas, 1 SAC** *(25 ruangan)* | **10 Kelas:** `501, 502, 503, 504, 505, 506, 507, 508, 509, 510` | **4 Kelas:** `512, 513, 514, 515` + **1 `SAC`** *(+ Router Lt. 5)* | **9 Kelas:** `521, 522, 523, 524, 525, 526, 527, 528, 529` + **1 `Auditorium`** *(+ SW-Auditorium)* |
| **Lantai 6** | **17 Lab, 4 Kelas, `SLC Lt. 6`, `Server SLC`** *(23 ruangan)* | **4 Kelas:** `601, 602, 603, 604` + **6 Lab:** `605, 606, 607, 608, 609, 610` | **`SLC Lt. 6`** *(+ Router Lt. 6)* & **`Server SLC`** *(Ruang Server — langsung ke `MLS-Core`)* | **11 Lab:** `621, 622, 623, 624, 625, 626, 627, 628, 629, 630, 631` |
| **Lantai 7** | **21 Lab, `BNLC`, `SLC Lt. 7`** *(23 ruangan)* | **10 Lab:** `701, 702, 703, 704, 705, 706, 707, 708, 709, 710` | **`BNLC`**, **`SLC Lt. 7`**, + **3 Lab Kecil:** `711A, 711B, 711C` *(+ Router Lt. 7)* | **8 Lab:** `721, 722, 723, 725, 727, 729` (6 Lab Std) + `724` (Lab Besar) + `730` (Lab Bahasa) |

**Ringkasan Total Ruangan:**
* **1** Auditorium (`500`)
* **27** Ruang Kelas Standar (`23` di Lt. 5 + `4` di Lt. 6 `601–604`)
* **33** Ruang Lab Komputer Standar (`17` di Lt. 6 + `16` di Lt. 7)
* **1** Lab Komputer Besar (`724` Lt. 7) & **1** Lab Bahasa Besar (`730` Lt. 7)
* **3** Ruang Lab Kecil (`711A, 711B, 711C` Lt. 7)
* **4** Ruang Pusat Layanan / Operasional (`SAC` Lt. 5, `SLC Lt. 6`, `BNLC` Lt. 7, `SLC Lt. 7`)
* **1** Ruang Server (`Server SLC` pada level Core, terhubung langsung ke `MLS-Core`)
* **Total = 71 ruangan** (70 ruangan end-user pada 3 router lantai + 1 Ruang Server pada Core).

---

## 4. Arsitektur Jaringan, Routing, & DHCP

### Topologi Hierarkis (Sederhana — Tanpa MLS, Tanpa VLAN, Tanpa Trunking)
1. **Core Layer:** **Core Router (`Core-Router`, Cisco `2911` + `3× HWIC-1GE-SFP` + `GLC-LH-SMD`)** di MDF / `Server SLC` sebagai router utama Kampus Anggrek (menggantikan MLS Core agar lebih ringan sesuai skala jaringan).
2. **Distribution Layer (per Lantai):** 1 **Router (`2911` + `1× HWIC-1GE-SFP` + `GLC-LH-SMD`)** di Zona Tengah tiap lantai (`Router-L5`, `Router-L6`, `Router-L7`) terhubung ke `Core-Router` melalui link point-to-point **Fiber Optic 1 Gbps** (`/30`).
3. **Access Layer (per Zona — Direct ke Router Lantai):** 3 Switch Zona (`SW-L<x>-Lama`, `SW-L<x>-Tengah`, `SW-L<x>-Baru`, model `2960-24TT`) per lantai terhubung **langsung** ke port routed router lantainya (**tanpa trunking dan tanpa VLAN**):
   * `Router-L<x>` `GigabitEthernet0/0` ↔ `SW-L<x>-Lama` (`Gig0/1`)
   * `Router-L<x>` `GigabitEthernet0/1` ↔ `SW-L<x>-Tengah` (`Gig0/1`)
   * `Router-L<x>` `GigabitEthernet0/2` ↔ `SW-L<x>-Baru` (`Gig0/1`)
   * Pada Lantai 5, `SW-L5-Baru` (`Gig0/2`) terhubung ke **`SW-Auditorium`** (`Gig0/1`) sebagai switch akses biasa (VLAN 1 default) karena Auditorium berada di ujung **Gedung Baru (Sayap Kanan)**.
4. **Ruang Server (`Server SLC`):** Terhubung langsung ke **`Core-Router` (`GigabitEthernet0/0`, `10.0.61.129/29`)** melalui `SW-Server` (`Gig0/1`, access default VLAN 1), ditempatkan di level Core (di luar cluster lantai pada Packet Tracer).

### Keputusan Routing & DHCP
* **Routing Protocol:** **OSPF** (Single-Area `Area 0`, process ID `1`) antar `Core-Router` (`router-id 1.1.1.1`) dan `Router-L5` (`5.5.5.5`), `Router-L6` (`6.6.6.6`), `Router-L7` (`7.7.7.7`).
* **DHCP:** Dikonfigurasi langsung di masing-masing **Router Lantai** (`ip dhcp pool`) — cukup **3 pool per lantai** (1 pool per zona: `POOL_L<x>_LAMA`, `POOL_L<x>_TENGAH`, `POOL_L<x>_BARU`), seluruhnya membagikan `dns-server 10.0.61.130`.
* **Pemisahan Fixed IP vs DHCP dalam 1 Subnet Zona:**
  * Setiap pool menggunakan `ip dhcp excluded-address` untuk mencadangkan **Default Gateway (`.1`)** dan seluruh **Fixed IP PC** di zona tersebut.
  * Sisa rentang alamat pada subnet zona otomatis dibagikan oleh DHCP ke perangkat wireless (HP & Laptop) melalui Access Point.

---

## 5. IP Addressing & VLSM per Zona (Tanpa VLAN)

* **Base Network:** `10.0.0.0/8` (IP Private Kelas A).
* **Metode VLSM:** Pengalokasian dilakukan **berurutan dari blok terbesar ke terkecil** (`/20` → `/21` → `/22` → `/24` → `/25` → `/29` → `/30`) secara **kontigu tanpa celah alamat (0% fragmentation)** — total hanya **13 subnet** (turun drastis dari 74 subnet sebelumnya).

### Tabel Lengkap 13 Subnet VLSM (`10.0.0.0/20` s/d `10.0.61.144/30`)

| No | Zona / Link | Interface Router | Kebutuhan Host | Network / Prefix | Subnet Mask | Gateway | Excluded (GW + PC Static) | DHCP Pool (Wireless) | Broadcast |
| :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Lt. 5 — Gedung Baru** *(9 Kelas + Auditorium)* | `Router-L5 Gig0/2` | 2.328 | `10.0.0.0/20` | `255.255.240.0` | `10.0.0.1` | `10.0.0.1–10.0.0.50` | `10.0.0.51–10.0.15.254` | `10.0.15.255` |
| 2 | **Lt. 6 — Gedung Baru** *(11 Lab Std)* | `Router-L6 Gig0/2` | 1.365 | `10.0.16.0/21` | `255.255.248.0` | `10.0.16.1` | `10.0.16.1–10.0.17.254` | `10.0.18.0–10.0.23.254` | `10.0.23.255` |
| 3 | **Lt. 7 — Gedung Baru** *(6 Lab + Lab 724 + 730)* | `Router-L7 Gig0/2` | 1.304 | `10.0.24.0/21` | `255.255.248.0` | `10.0.24.1` | `10.0.24.1–10.0.25.254` | `10.0.26.0–10.0.31.254` | `10.0.31.255` |
| 4 | **Lt. 5 — Gedung Lama** *(10 Kelas Std)* | `Router-L5 Gig0/0` | 1.241 | `10.0.32.0/21` | `255.255.248.0` | `10.0.32.1` | `10.0.32.1–10.0.32.50` | `10.0.32.51–10.0.39.254` | `10.0.39.255` |
| 5 | **Lt. 6 — Gedung Lama** *(4 Kelas + 6 Lab)* | `Router-L6 Gig0/0` | 1.241 | `10.0.40.0/21` | `255.255.248.0` | `10.0.40.1` | `10.0.40.1–10.0.40.254` | `10.0.41.0–10.0.47.254` | `10.0.47.255` |
| 6 | **Lt. 7 — Gedung Lama** *(10 Lab Std)* | `Router-L7 Gig0/0` | 1.241 | `10.0.48.0/21` | `255.255.248.0` | `10.0.48.1` | `10.0.48.1–10.0.49.254` | `10.0.50.0–10.0.55.254` | `10.0.55.255` |
| 7 | **Lt. 5 — Zona Tengah** *(4 Kelas + SAC)* | `Router-L5 Gig0/1` | 544 | `10.0.56.0/22` | `255.255.252.0` | `10.0.56.1` | `10.0.56.1–10.0.56.50` | `10.0.56.51–10.0.59.254` | `10.0.59.255` |
| 8 | **Lt. 7 — Zona Tengah** *(BNLC + SLC7 + 711A/B/C)* | `Router-L7 Gig0/1` | 241 | `10.0.60.0/24` | `255.255.255.0` | `10.0.60.1` | `10.0.60.1–10.0.60.80` | `10.0.60.81–10.0.60.254` | `10.0.60.255` |
| 9 | **Lt. 6 — Zona Tengah** *(SLC Lt. 6)* | `Router-L6 Gig0/1` | 107 | `10.0.61.0/25` | `255.255.255.128` | `10.0.61.1` | `10.0.61.1–10.0.61.40` | `10.0.61.41–10.0.61.126` | `10.0.61.127` |
| 10 | **Ruang Server (`Server SLC`)** | `Core-Router Gig0/0` | 4 | `10.0.61.128/29` | `255.255.255.248` | `10.0.61.129` | `10.0.61.130–10.0.61.132` | — | `10.0.61.135` |
| 11 | **P2P `Core-Router` ↔ `Router-L5`** | `Gig0/0/0 ↔ Gig0/0/0 (FO)` | 2 | `10.0.61.136/30` | `255.255.255.252` | — | `.137` (Core), `.138` (L5) | — | `10.0.61.139` |
| 12 | **P2P `Core-Router` ↔ `Router-L6`** | `Gig0/1/0 ↔ Gig0/0/0 (FO)` | 2 | `10.0.61.140/30` | `255.255.255.252` | — | `.141` (Core), `.142` (L6) | — | `10.0.61.143` |
| 13 | **P2P `Core-Router` ↔ `Router-L7`** | `Gig0/2/0 ↔ Gig0/0/0 (FO)` | 2 | `10.0.61.144/30` | `255.255.255.252` | — | `.145` (Core), `.146` (L7) | — | `10.0.61.147` |

---

## 6. Application Layer (`Server SLC` — `10.0.61.128/29`)

Seluruh layanan dijalankan pada **3 server terpisah** di Ruang **`Server SLC`** (IP Static, Gateway `10.0.61.129` pada `Core-Router` `Gig0/0`):

| Server | IP Static | Subnet Mask | Gateway | Layanan & Konfigurasi Packet Tracer |
| :--- | :--- | :--- | :--- | :--- |
| **DNS Server (`DNS-Server`)** | `10.0.61.130` | `255.255.255.248` | `10.0.61.129` | DNS **On** — A-Record: `binus.ac.id` → `10.0.61.131`, `www.binus.ac.id` → `10.0.61.131`, `binusmaya.binus.ac.id` → `10.0.61.131`, `mail.binus.ac.id` → `10.0.61.132` |
| **Web Server (`Web-Server`)** | `10.0.61.131` | `255.255.255.248` | `10.0.61.129` | HTTP **On** & HTTPS **On** — hosting halaman portal BINUS University (`index.html`) |
| **Email Server (`Email-Server`)** | `10.0.61.132` | `255.255.255.248` | `10.0.61.129` | SMTP **On** & POP3 **On** — Domain Name `binus.ac.id` + akun user uji (`auditorium`, `dosen`, `mahasiswa`, password `binus123`) |

* **Distribusi DNS ke Client:** Seluruh DHCP pool di `Router-L5`, `Router-L6`, dan `Router-L7` menyertakan `dns-server 10.0.61.130`, serta seluruh 70 PC Fixed IP mengisi DNS Server = `10.0.61.130`.

---

## 7. Media Jaringan, Konektor, & Perhitungan Panjang Kabel

### Media & Konektor
| Segmen Koneksi | Media | Konektor | Alasan |
| :--- | :--- | :--- | :--- |
| **`Core-Router` ↔ `Router-L5`, `Router-L6`, `Router-L7`** | Fiber Optic (`HWIC-1GE-SFP` + `GLC-LH-SMD`) | LC (1000BASE-LX/LH) | Backbone vertikal antar-lantai 1 Gbps, bebas interferensi elektromagnetik |
| **`Core-Router` ↔ `SW-Server` (`Server SLC`)** | UTP Cat6 (Straight-Through) | RJ45 | Berada di ruang server/MDF yang sama (~5 m), `Gig0/0` ↔ `Gig0/1` |
| **`Router-L<x>` (`Gig0/0–0/2`) ↔ `SW-L<x>-Lama`, `Tengah`, `Baru`** | UTP Cat6 (Straight-Through) | RJ45 | 3 Switch zona terhubung langsung ke Router lantai tanpa trunking (~5 m Tengah, ~75 m Lama/Baru) |
| **`SW-L5-Baru` ↔ `SW-Auditorium`** | UTP Cat6 (Cross-Over) | RJ45 | Switch-to-Switch ke ujung kanan Gedung Baru Lt. 5 (~25 m) |
| **Switch Zona / Auditorium / Server ↔ PC / AP / Server** | UTP Cat6 (Straight-Through) | RJ45 | Koneksi akses jarak < 100 m, mendukung 100 Mbps–1 Gbps |

### Perhitungan Total Panjang Kabel (Sesuai Inventaris 71 Ruangan Denah)

#### A. UTP Cat6 — Backbone & Distribusi Antar-Lantai / Antar-Zona
| Segmen Koneksi | Jenis Kabel | Jumlah Link | Estimasi / Link | Subtotal |
| :--- | :--- | :---: | :---: | :---: |
| `MLS-Core` (`Server SLC` Lt. 6) ↔ `Router-L5` *(turun 1 lantai + slack)* | Straight-Through | 1 | 10 m | 10 m |
| `MLS-Core` (`Server SLC` Lt. 6) ↔ `Router-L6` *(lantai sama)* | Straight-Through | 1 | 5 m | 5 m |
| `MLS-Core` (`Server SLC` Lt. 6) ↔ `Router-L7` *(naik 1 lantai + slack)* | Straight-Through | 1 | 10 m | 10 m |
| `MLS-Core` (`Server SLC` Lt. 6) ↔ `SW-Server` (`Server SLC`) | Straight-Through | 1 | 5 m | 5 m |
| `Router-L<x>` (`Gig0/2`) ↔ `SW-L<x>-Tengah` *(3 lantai)* | Straight-Through | 3 | 5 m | 15 m |
| `SW-L<x>-Tengah` ↔ `SW-L<x>-Lama` & `SW-L<x>-Baru` *(2 link × 3 lantai)* | Cross-Over | 6 | 75 m | 450 m |
| **Subtotal Backbone & Distribusi (tanpa cadangan)** | — | **13** | — | **495 m** |

#### B. UTP Cat6 — Akses Lokal (Tarikan Langsung ke Switch Zona)
| Segmen Koneksi | Jenis Kabel | Jumlah Kabel | Estimasi / Kabel | Subtotal |
| :--- | :--- | :---: | :---: | :---: |
| `SW-L5-Baru` ↔ `SW-Auditorium` | Cross-Over | 1 | 25 m | 25 m |
| `SW-Auditorium` ↔ 5 PC Auditorium | Straight-Through | 5 | 15 m | 75 m |
| `SW-Auditorium` ↔ 6 Access Point Auditorium | Straight-Through | 6 | 30 m | 180 m |
| Switch Zona ↔ 27 Ruang Kelas Standar *(23 Lt. 5 + 4 Lt. 6 `601–604`; 2 kabel/ruang)* | Straight-Through | 54 | 35 m | 1.890 m |
| Switch Zona ↔ 33 Ruang Lab Standar *(17 Lt. 6 + 16 Lt. 7; 41 PC + 1 AP = 42 kabel/lab)* | Straight-Through | 1.386 | 35 m | 48.510 m |
| `SW-L7-Baru` ↔ Lab Besar `724` *(123 PC + 2 AP = 125 kabel)* | Straight-Through | 125 | 35 m | 4.375 m |
| `SW-L7-Baru` ↔ Lab Bahasa Besar `730` *(62 PC + 2 AP = 64 kabel)* | Straight-Through | 64 | 35 m | 2.240 m |
| `SW-L6-Tengah` ↔ `SLC Lt. 6` *(35 PC + 1 AP = 36 kabel)* | Straight-Through | 36 | 20 m | 720 m |
| `SW-L5-Tengah` ↔ `SAC Lt. 5` *(10 PC + 1 AP = 11 kabel)* | Straight-Through | 11 | 20 m | 220 m |
| `SW-L7-Tengah` ↔ `BNLC Lt. 7` *(10 PC + 1 AP = 11 kabel)* | Straight-Through | 11 | 20 m | 220 m |
| `SW-L7-Tengah` ↔ `SLC Lt. 7` *(18 PC + 1 AP = 19 kabel)* | Straight-Through | 19 | 20 m | 380 m |
| `SW-L7-Tengah` ↔ 3 Lab Kecil `711A`, `711B`, `711C` *(15 PC + 1 AP = 16 kabel × 3)* | Straight-Through | 48 | 20 m | 960 m |
| `SW-Server` ↔ 3 Server (`DNS`, `Web`, `Email`) | Straight-Through | 3 | 3 m | 9 m |
| **Subtotal Akses Lokal (tanpa cadangan)** | — | **1.769** | — | **59.804 m** |

#### Ringkasan Total Media
* **Total Kabel UTP Cat6 Murni (Tarikan Langsung):** **1.782 kabel** — **60.299 m** (`495 m` backbone/distribusi + `59.804 m` akses lokal)
* **Total UTP Cat6 (+10% cadangan):** **66.329 m** *(≈ 66.3 km / ≈ **218 box** @ 305 m)*

> **Catatan Optimasi Ruang Lab & SLC (Rekomendasi Implementasi Fisik):** Jika seluruh ruang lab & SLC (33 Lab Standar, Lab `724`, Lab `730`, `SLC Lt. 6`, dan 3 Lab Kecil `711A/B/C`) dilengkapi **switch akses lokal** di dalam ruangan (1 uplink `20–35 m` ke Switch Zona + kabel patch pendek `@ 10 m` di dalam ruangan), kebutuhan kabel area lab turun dari `56.805 m` menjadi **`17.895 m`** — sehingga total kabel UTP Cat6 kampus turun menjadi **21.389 m murni** (**23.528 m** termasuk 10% cadangan, ≈ **78 box** @ 305 m).

### Model Perangkat di Cisco Packet Tracer
| Peran | Model PT | Jumlah di Simulasi | Catatan |
| :--- | :--- | :---: | :--- |
| **Core Router** | `2911` + `3× HWIC-1GE-SFP` (`GLC-LH-SMD`) | 1 | Router biasa (tanpa MLS Core); OSPF Area 0, `Gig0/0` ke Server SLC, `Gig0/0/0–0/2/0` Fiber 1 Gbps ke Router Lantai |
| **Router Lantai (Lt. 5, 6, 7)** | `2911` + `1× HWIC-1GE-SFP` (`GLC-LH-SMD`) | 3 | 3 port Gigabit UTP langsung ke 3 Switch Zona + 1 port Fiber 1 Gbps ke Core (tanpa VLAN/trunking), OSPF, 3 DHCP Pool/lantai |
| **Switch Zona, Auditorium, & Server** | `2960-24TT` | 11 | 9 Switch Zona (`3/lantai`) + 1 `SW-Auditorium` + 1 `SW-Server` (semua Layer 2 biasa, tanpa trunk) |
| **Access Point** | `AccessPoint-PT` *(Layer 2)* | 77 | 6 AP Auditorium + 2 AP Lab `724` + 2 AP Lab `730` + 67 AP ruangan lain; 1 SSID seragam (`Default`) + MAC Filter |
| **Server (`Server SLC`)** | `Server-PT` | 3 | `DNS-Server` (`10.0.61.130`), `Web-Server` (`10.0.61.131`), `Email-Server` (`10.0.61.132`) |
| **End Devices (Representatif)** | `PC-PT`, `Laptop-PT`, `SMARTPHONE-PT` | 210 | 1 PC Fixed IP + 1 Laptop DHCP + 1 Smartphone DHCP per ruangan (70 ruangan user) |

---

## 8. Status Implementasi & Checklist

- [x] Revisi review dosen diterapkan penuh: **tanpa VLAN per ruangan**, **tanpa trunking** (3 switch tiap lantai langsung ke `Gig0/0–0/2` Router lantai), dan **tanpa MLS Core** (diganti `Core-Router` `2911`).
- [x] Tabel **13 subnet VLSM kontigu** (`10.0.0.0/20` s/d `10.0.61.144/30`) untuk 9 zona + Ruang Server + 3 link P2P diverifikasi bebas celah & tumpang tindih.
- [x] Pengujian live end-to-end di Cisco Packet Tracer 9.0.1 lulus 100%: OSPF `FULL` (4 router / 6 neighbor), ping lintas 3 lantai & ke seluruh 3 server OK, DHCP wireless aktif (`10.0.32.51/21`, dll.), `nslookup binus.ac.id` → `10.0.61.131`, Web Browser `http://binus.ac.id` & `http://binusmaya.binus.ac.id` tampil penuh (25 KB), dan Email Server `@binus.ac.id` (SMTP/POP3) aktif.
