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

> **Keputusan Final VLSM:** Ukuran subnet disesuaikan secara proporsional terhadap luas dan fungsi ruangan pada denah resmi: **`/21`** (Auditorium), **`/23`** (Lab Besar `724`), **`/24`** (Lab Bahasa `730`), **`/25`** (seluruh Kelas Standar, Lab Standar, & `SLC Lt. 6`), **`/26`** (`SAC`, `BNLC`, `SLC Lt. 7`, Lab Kecil `711A/B/C`), **`/29`** (`Server SLC`), dan **`/30`** (link P2P Core↔Router Lantai). Seluruh Access Point menggunakan **1 SSID seragam** (`Default`) dengan **MAC Address Filter per AP** agar tiap perangkat wireless terhubung ke AP/VLAN ruangannya sendiri.

---

## 3. Komposisi Lantai & Distribusi Zona (Sesuai Denah Resmi)

Kampus Anggrek memiliki panjang **> 200 meter**, sehingga tiap lantai dibagi menjadi **3 zona** sesuai struktur fisik pada denah (**Gedung Lama / Sayap Kiri**, **Zona Tengah / Area Elevator**, dan **Gedung Baru / Sayap Kanan**) dengan masing-masing switch agar seluruh tarikan kabel UTP Cat6 tetap berada di bawah batas 100 meter.

### Asumsi Dimensi Gedung (untuk Perhitungan Panjang Kabel)
* **Panjang total gedung:** `200 meter` (Gedung Lama `~67 m` + Zona Tengah `~66 m` + Gedung Baru `~67 m`).
* **Lebar gedung:** `50 meter` (koridor & atrium di tengah, deretan ruangan di sisi atas dan bawah).
* **Tinggi antar lantai:** `4 meter`.
* **Posisi Core & Ruang Server (`Server SLC`):** Sesuai `denah/lantai6_anggrek.png`, **`Server SLC`** berada di **Zona Tengah Lantai 6** (lantai tengah di antara Lt. 5 dan Lt. 7). Penempatan **MLS Utama (`MLS-Core`)** di ruang MDF / `Server SLC` sejajar vertikal dengan `Router-L5`, `Router-L6`, dan `Router-L7` di Zona Tengah tiap lantai meminimalkan panjang kabel backbone vertikal.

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

### Topologi Hierarkis
1. **Core Layer:** **Multilayer Switch (`MLS-Core`, `3650-24PS`)** di MDF / `Server SLC` sebagai core router utama Kampus Anggrek.
2. **Distribution Layer (per Lantai):** 1 **Router (`2911`)** di Zona Tengah tiap lantai (`Router-L5`, `Router-L6`, `Router-L7`) terhubung ke `MLS-Core` melalui routed point-to-point link (`/30`).
3. **Access Layer (per Zona):** 3 Switch Zona (`SW-L<x>-Lama`, `SW-L<x>-Tengah`, `SW-L<x>-Baru`, model `2960-24TT`) per lantai:
   * `Router-L<x>` (`Gig0/2`) terhubung ke `SW-L<x>-Tengah` (`Gig0/1`) sebagai **802.1Q Trunk**.
   * `SW-L<x>-Tengah` meneruskan trunk ke `SW-L<x>-Lama` (`Gig0/2` ↔ `Gig0/1`) dan `SW-L<x>-Baru` (`Fa0/24` ↔ `Gig0/1`).
   * Pada Lantai 5, `SW-L5-Baru` (`Gig0/2`) meneruskan trunk ke **`SW-Auditorium`** (`Gig0/1`) karena Auditorium berada di ujung **Gedung Baru (Sayap Kanan)** sesuai `denah/lantai5_anggrek.png`.
   * Seluruh kebutuhan port akses di simulasi terpenuhi aman pada `2960-24TT` (maksimal `22/24` port FastEthernet pada `SW-L6-Baru`).
4. **Ruang Server (`Server SLC`):** Terhubung langsung ke **`MLS-Core` (`Gig1/0/5`, routed port `10.0.43.1/29`)** melalui `SW-Server` (`Gig0/1`, access `VLAN 99`), ditempatkan di level Core (di luar cluster lantai pada Packet Tracer) agar dapat diakses setara dari seluruh lantai.

### Keputusan Routing & DHCP
* **Routing Protocol:** **OSPF** (Single-Area `Area 0`, process ID `1`) antar `MLS-Core` (`router-id 1.1.1.1`) dan `Router-L5` (`5.5.5.5`), `Router-L6` (`6.6.6.6`), `Router-L7` (`7.7.7.7`).
* **DHCP:** Dikonfigurasi langsung di masing-masing **Router Lantai** (`ip dhcp pool`) untuk seluruh ruangan di lantai tersebut, dengan `dns-server 10.0.43.2`.
* **Pemisahan Fixed IP vs DHCP dalam 1 Subnet Ruangan:**
  * Setiap pool menggunakan `ip dhcp excluded-address` untuk mencadangkan **Default Gateway (`+1`)** dan seluruh **Fixed IP PC** (`+2..+6` Auditorium, `+2` Kelas Standar, `+2..+42` Lab Standar, `+2..+124` Lab Besar `724`, `+2..+63` Lab Bahasa `730`, `+2..+36` `SLC Lt. 6`, `+2..+16` Lab Kecil `711A/B/C`, `+2..+11` `SAC`/`BNLC`, `+2..+19` `SLC Lt. 7`).
  * Sisa rentang alamat pada subnet otomatis dibagikan oleh DHCP ke perangkat wireless (HP & Laptop) melalui Access Point ruangan.

---

## 5. IP Addressing, VLSM, & Struktur VLAN

* **Base Network:** `10.0.0.0/8` (IP Private Kelas A).
* **Metode VLSM:** Pengalokasian dilakukan **berurutan dari blok terbesar ke terkecil** (`/21` → `/23` → `/24` → `/25` → `/26` → `/29` → `/30`) secara **kontigu tanpa celah alamat (0% fragmentation)** dan selaras pada batas pangkat 2 (natural CIDR boundary).

### Desain VLAN (1 Ruangan = 1 VLAN = 1 Subnet)
Konvensi ID VLAN mengikuti **nomor ruangan asli pada denah**:

| Lantai / Area | Rentang VLAN ID | Pemetaan Ruangan |
| :--- | :---: | :--- |
| **Server SLC (Core)** | `VLAN 99` | Ruang Server (`DNS-Server`, `Web-Server`, `Email-Server`) |
| **Lantai 5** | `500`, `501–510`, `512–515`, `521–529`, `550` | `500` = Auditorium; `501–510`, `512–515`, `521–529` = 23 Ruang Kelas; `550` = `SAC` |
| **Lantai 6** | `601–610`, `621–631`, `650` | `601–604` = 4 Ruang Kelas; `605–610` & `621–631` = 17 Lab Komputer; `650` = `SLC Lt. 6` |
| **Lantai 7** | `701–710`, `711–713`, `721–725`, `727`, `729`, `730`, `750`, `751` | `701–710` & `721–723, 725, 727, 729` = 16 Lab Std; `711/712/713` = 3 Lab Kecil `711A/B/C`; `724` = Lab Besar; `730` = Lab Bahasa; `750` = `BNLC`; `751` = `SLC Lt. 7` |

* **Inter-VLAN Routing:** Router-on-a-Stick pada `GigabitEthernet0/2.<VLAN_ID>` (enkapsulasi `dot1Q`) di masing-masing Router Lantai.

### Ringkasan Alokasi IP VLSM Aktual (`10.0.0.0/21` s/d `10.0.43.16/30`)

| Urutan Blok VLSM | VLAN ID | Jumlah Subnet | Rentang Subnet VLSM | Subnet Mask | Usable Host / Subnet |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **1. Auditorium (Lt. 5 — Gedung Baru)** | `500` | 1 | `10.0.0.0/21` | `255.255.248.0` | 2.046 |
| **2. Lab Komputer Besar `724` (Lt. 7)** | `724` | 1 | `10.0.8.0/23` | `255.255.254.0` | 510 |
| **3. Lab Bahasa Besar `730` (Lt. 7)** | `730` | 1 | `10.0.10.0/24` | `255.255.255.0` | 254 |
| **4a. Ruang Kelas Lt. 5 (23 kelas)** | `501–510`, `512–515`, `521–529` | 23 | `10.0.11.0/25` – `10.0.22.0/25` | `255.255.255.128` | 126 |
| **4b. Kelas, Lab, & SLC Lt. 6 (4 kelas + 17 lab + SLC)** | `601–610`, `650`, `621–631` | 22 | `10.0.22.128/25` – `10.0.33.0/25` | `255.255.255.128` | 126 |
| **4c. Lab Standar Lt. 7 (16 lab)** | `701–710`, `721–723`, `725`, `727`, `729` | 16 | `10.0.33.128/25` – `10.0.41.0/25` | `255.255.255.128` | 126 |
| **5. Ruang Layanan & Lab Kecil (6 ruang)** | `550`, `750`, `751`, `711–713` | 6 | `10.0.41.128/26` – `10.0.42.192/26` | `255.255.255.192` | 62 |
| **6. Ruang Server (`Server SLC`)** | `99` | 1 | `10.0.43.0/29` | `255.255.255.248` | 6 |
| **7a. P2P `MLS-Core` ↔ `Router-L5`** | — | 1 | `10.0.43.8/30` | `255.255.255.252` | 2 |
| **7b. P2P `MLS-Core` ↔ `Router-L6`** | — | 1 | `10.0.43.12/30` | `255.255.255.252` | 2 |
| **7c. P2P `MLS-Core` ↔ `Router-L7`** | — | 1 | `10.0.43.16/30` | `255.255.255.252` | 2 |

> **Catatan:** Total alokasi menggunakan **74 subnet** (`1 × /21`, `1 × /23`, `1 × /24`, `61 × /25`, `6 × /26`, `1 × /29`, `3 × /30`) secara kontigu mulai `10.0.0.0/21` hingga `10.0.43.16/30` (alamat terakhir `10.0.43.19`) dengan **0 alamat terbuang antar-blok**.

<details>
<summary><strong>Rincian Lengkap 74 Subnet VLSM Sesuai Denah (Klik untuk buka/tutup)</strong></summary>

| No | Ruangan / Link | Lantai & Zona | VLAN | Network / Prefix | Subnet Mask | Gateway | Fixed IP (Excluded) | DHCP Pool (Wireless) | Broadcast |
| :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Auditorium (Lt. 5) | Lt. 5 — Gedung Baru | `500` | `10.0.0.0/21` | `255.255.248.0` | `10.0.0.1` | `10.0.0.2–10.0.0.6` | `10.0.0.7–10.0.7.254` | `10.0.7.255` |
| 2 | Lab Besar 724 (Lt. 7) | Lt. 7 — Gedung Baru | `724` | `10.0.8.0/23` | `255.255.254.0` | `10.0.8.1` | `10.0.8.2–10.0.8.124` | `10.0.8.125–10.0.9.254` | `10.0.9.255` |
| 3 | Lab Bahasa 730 (Lt. 7) | Lt. 7 — Gedung Baru | `730` | `10.0.10.0/24` | `255.255.255.0` | `10.0.10.1` | `10.0.10.2–10.0.10.63` | `10.0.10.64–10.0.10.254` | `10.0.10.255` |
| 4 | Kelas 501 (Lt. 5) | Lt. 5 — Gedung Lama | `501` | `10.0.11.0/25` | `255.255.255.128` | `10.0.11.1` | `10.0.11.2` | `10.0.11.3–10.0.11.126` | `10.0.11.127` |
| 5 | Kelas 502 (Lt. 5) | Lt. 5 — Gedung Lama | `502` | `10.0.11.128/25` | `255.255.255.128` | `10.0.11.129` | `10.0.11.130` | `10.0.11.131–10.0.11.254` | `10.0.11.255` |
| 6 | Kelas 503 (Lt. 5) | Lt. 5 — Gedung Lama | `503` | `10.0.12.0/25` | `255.255.255.128` | `10.0.12.1` | `10.0.12.2` | `10.0.12.3–10.0.12.126` | `10.0.12.127` |
| 7 | Kelas 504 (Lt. 5) | Lt. 5 — Gedung Lama | `504` | `10.0.12.128/25` | `255.255.255.128` | `10.0.12.129` | `10.0.12.130` | `10.0.12.131–10.0.12.254` | `10.0.12.255` |
| 8 | Kelas 505 (Lt. 5) | Lt. 5 — Gedung Lama | `505` | `10.0.13.0/25` | `255.255.255.128` | `10.0.13.1` | `10.0.13.2` | `10.0.13.3–10.0.13.126` | `10.0.13.127` |
| 9 | Kelas 506 (Lt. 5) | Lt. 5 — Gedung Lama | `506` | `10.0.13.128/25` | `255.255.255.128` | `10.0.13.129` | `10.0.13.130` | `10.0.13.131–10.0.13.254` | `10.0.13.255` |
| 10 | Kelas 507 (Lt. 5) | Lt. 5 — Gedung Lama | `507` | `10.0.14.0/25` | `255.255.255.128` | `10.0.14.1` | `10.0.14.2` | `10.0.14.3–10.0.14.126` | `10.0.14.127` |
| 11 | Kelas 508 (Lt. 5) | Lt. 5 — Gedung Lama | `508` | `10.0.14.128/25` | `255.255.255.128` | `10.0.14.129` | `10.0.14.130` | `10.0.14.131–10.0.14.254` | `10.0.14.255` |
| 12 | Kelas 509 (Lt. 5) | Lt. 5 — Gedung Lama | `509` | `10.0.15.0/25` | `255.255.255.128` | `10.0.15.1` | `10.0.15.2` | `10.0.15.3–10.0.15.126` | `10.0.15.127` |
| 13 | Kelas 510 (Lt. 5) | Lt. 5 — Gedung Lama | `510` | `10.0.15.128/25` | `255.255.255.128` | `10.0.15.129` | `10.0.15.130` | `10.0.15.131–10.0.15.254` | `10.0.15.255` |
| 14 | Kelas 512 (Lt. 5) | Lt. 5 — Zona Tengah | `512` | `10.0.16.0/25` | `255.255.255.128` | `10.0.16.1` | `10.0.16.2` | `10.0.16.3–10.0.16.126` | `10.0.16.127` |
| 15 | Kelas 513 (Lt. 5) | Lt. 5 — Zona Tengah | `513` | `10.0.16.128/25` | `255.255.255.128` | `10.0.16.129` | `10.0.16.130` | `10.0.16.131–10.0.16.254` | `10.0.16.255` |
| 16 | Kelas 514 (Lt. 5) | Lt. 5 — Zona Tengah | `514` | `10.0.17.0/25` | `255.255.255.128` | `10.0.17.1` | `10.0.17.2` | `10.0.17.3–10.0.17.126` | `10.0.17.127` |
| 17 | Kelas 515 (Lt. 5) | Lt. 5 — Zona Tengah | `515` | `10.0.17.128/25` | `255.255.255.128` | `10.0.17.129` | `10.0.17.130` | `10.0.17.131–10.0.17.254` | `10.0.17.255` |
| 18 | Kelas 521 (Lt. 5) | Lt. 5 — Gedung Baru | `521` | `10.0.18.0/25` | `255.255.255.128` | `10.0.18.1` | `10.0.18.2` | `10.0.18.3–10.0.18.126` | `10.0.18.127` |
| 19 | Kelas 522 (Lt. 5) | Lt. 5 — Gedung Baru | `522` | `10.0.18.128/25` | `255.255.255.128` | `10.0.18.129` | `10.0.18.130` | `10.0.18.131–10.0.18.254` | `10.0.18.255` |
| 20 | Kelas 523 (Lt. 5) | Lt. 5 — Gedung Baru | `523` | `10.0.19.0/25` | `255.255.255.128` | `10.0.19.1` | `10.0.19.2` | `10.0.19.3–10.0.19.126` | `10.0.19.127` |
| 21 | Kelas 524 (Lt. 5) | Lt. 5 — Gedung Baru | `524` | `10.0.19.128/25` | `255.255.255.128` | `10.0.19.129` | `10.0.19.130` | `10.0.19.131–10.0.19.254` | `10.0.19.255` |
| 22 | Kelas 525 (Lt. 5) | Lt. 5 — Gedung Baru | `525` | `10.0.20.0/25` | `255.255.255.128` | `10.0.20.1` | `10.0.20.2` | `10.0.20.3–10.0.20.126` | `10.0.20.127` |
| 23 | Kelas 526 (Lt. 5) | Lt. 5 — Gedung Baru | `526` | `10.0.20.128/25` | `255.255.255.128` | `10.0.20.129` | `10.0.20.130` | `10.0.20.131–10.0.20.254` | `10.0.20.255` |
| 24 | Kelas 527 (Lt. 5) | Lt. 5 — Gedung Baru | `527` | `10.0.21.0/25` | `255.255.255.128` | `10.0.21.1` | `10.0.21.2` | `10.0.21.3–10.0.21.126` | `10.0.21.127` |
| 25 | Kelas 528 (Lt. 5) | Lt. 5 — Gedung Baru | `528` | `10.0.21.128/25` | `255.255.255.128` | `10.0.21.129` | `10.0.21.130` | `10.0.21.131–10.0.21.254` | `10.0.21.255` |
| 26 | Kelas 529 (Lt. 5) | Lt. 5 — Gedung Baru | `529` | `10.0.22.0/25` | `255.255.255.128` | `10.0.22.1` | `10.0.22.2` | `10.0.22.3–10.0.22.126` | `10.0.22.127` |
| 27 | Kelas 601 (Lt. 6) | Lt. 6 — Gedung Lama | `601` | `10.0.22.128/25` | `255.255.255.128` | `10.0.22.129` | `10.0.22.130` | `10.0.22.131–10.0.22.254` | `10.0.22.255` |
| 28 | Kelas 602 (Lt. 6) | Lt. 6 — Gedung Lama | `602` | `10.0.23.0/25` | `255.255.255.128` | `10.0.23.1` | `10.0.23.2` | `10.0.23.3–10.0.23.126` | `10.0.23.127` |
| 29 | Kelas 603 (Lt. 6) | Lt. 6 — Gedung Lama | `603` | `10.0.23.128/25` | `255.255.255.128` | `10.0.23.129` | `10.0.23.130` | `10.0.23.131–10.0.23.254` | `10.0.23.255` |
| 30 | Kelas 604 (Lt. 6) | Lt. 6 — Gedung Lama | `604` | `10.0.24.0/25` | `255.255.255.128` | `10.0.24.1` | `10.0.24.2` | `10.0.24.3–10.0.24.126` | `10.0.24.127` |
| 31 | Lab 605 (Lt. 6) | Lt. 6 — Gedung Lama | `605` | `10.0.24.128/25` | `255.255.255.128` | `10.0.24.129` | `10.0.24.130–10.0.24.170` | `10.0.24.171–10.0.24.254` | `10.0.24.255` |
| 32 | Lab 606 (Lt. 6) | Lt. 6 — Gedung Lama | `606` | `10.0.25.0/25` | `255.255.255.128` | `10.0.25.1` | `10.0.25.2–10.0.25.42` | `10.0.25.43–10.0.25.126` | `10.0.25.127` |
| 33 | Lab 607 (Lt. 6) | Lt. 6 — Gedung Lama | `607` | `10.0.25.128/25` | `255.255.255.128` | `10.0.25.129` | `10.0.25.130–10.0.25.170` | `10.0.25.171–10.0.25.254` | `10.0.25.255` |
| 34 | Lab 608 (Lt. 6) | Lt. 6 — Gedung Lama | `608` | `10.0.26.0/25` | `255.255.255.128` | `10.0.26.1` | `10.0.26.2–10.0.26.42` | `10.0.26.43–10.0.26.126` | `10.0.26.127` |
| 35 | Lab 609 (Lt. 6) | Lt. 6 — Gedung Lama | `609` | `10.0.26.128/25` | `255.255.255.128` | `10.0.26.129` | `10.0.26.130–10.0.26.170` | `10.0.26.171–10.0.26.254` | `10.0.26.255` |
| 36 | Lab 610 (Lt. 6) | Lt. 6 — Gedung Lama | `610` | `10.0.27.0/25` | `255.255.255.128` | `10.0.27.1` | `10.0.27.2–10.0.27.42` | `10.0.27.43–10.0.27.126` | `10.0.27.127` |
| 37 | SLC Lt. 6 (Software Lab Center) | Lt. 6 — Zona Tengah | `650` | `10.0.27.128/25` | `255.255.255.128` | `10.0.27.129` | `10.0.27.130–10.0.27.164` | `10.0.27.165–10.0.27.254` | `10.0.27.255` |
| 38 | Lab 621 (Lt. 6) | Lt. 6 — Gedung Baru | `621` | `10.0.28.0/25` | `255.255.255.128` | `10.0.28.1` | `10.0.28.2–10.0.28.42` | `10.0.28.43–10.0.28.126` | `10.0.28.127` |
| 39 | Lab 622 (Lt. 6) | Lt. 6 — Gedung Baru | `622` | `10.0.28.128/25` | `255.255.255.128` | `10.0.28.129` | `10.0.28.130–10.0.28.170` | `10.0.28.171–10.0.28.254` | `10.0.28.255` |
| 40 | Lab 623 (Lt. 6) | Lt. 6 — Gedung Baru | `623` | `10.0.29.0/25` | `255.255.255.128` | `10.0.29.1` | `10.0.29.2–10.0.29.42` | `10.0.29.43–10.0.29.126` | `10.0.29.127` |
| 41 | Lab 624 (Lt. 6) | Lt. 6 — Gedung Baru | `624` | `10.0.29.128/25` | `255.255.255.128` | `10.0.29.129` | `10.0.29.130–10.0.29.170` | `10.0.29.171–10.0.29.254` | `10.0.29.255` |
| 42 | Lab 625 (Lt. 6) | Lt. 6 — Gedung Baru | `625` | `10.0.30.0/25` | `255.255.255.128` | `10.0.30.1` | `10.0.30.2–10.0.30.42` | `10.0.30.43–10.0.30.126` | `10.0.30.127` |
| 43 | Lab 626 (Lt. 6) | Lt. 6 — Gedung Baru | `626` | `10.0.30.128/25` | `255.255.255.128` | `10.0.30.129` | `10.0.30.130–10.0.30.170` | `10.0.30.171–10.0.30.254` | `10.0.30.255` |
| 44 | Lab 627 (Lt. 6) | Lt. 6 — Gedung Baru | `627` | `10.0.31.0/25` | `255.255.255.128` | `10.0.31.1` | `10.0.31.2–10.0.31.42` | `10.0.31.43–10.0.31.126` | `10.0.31.127` |
| 45 | Lab 628 (Lt. 6) | Lt. 6 — Gedung Baru | `628` | `10.0.31.128/25` | `255.255.255.128` | `10.0.31.129` | `10.0.31.130–10.0.31.170` | `10.0.31.171–10.0.31.254` | `10.0.31.255` |
| 46 | Lab 629 (Lt. 6) | Lt. 6 — Gedung Baru | `629` | `10.0.32.0/25` | `255.255.255.128` | `10.0.32.1` | `10.0.32.2–10.0.32.42` | `10.0.32.43–10.0.32.126` | `10.0.32.127` |
| 47 | Lab 630 (Lt. 6) | Lt. 6 — Gedung Baru | `630` | `10.0.32.128/25` | `255.255.255.128` | `10.0.32.129` | `10.0.32.130–10.0.32.170` | `10.0.32.171–10.0.32.254` | `10.0.32.255` |
| 48 | Lab 631 (Lt. 6) | Lt. 6 — Gedung Baru | `631` | `10.0.33.0/25` | `255.255.255.128` | `10.0.33.1` | `10.0.33.2–10.0.33.42` | `10.0.33.43–10.0.33.126` | `10.0.33.127` |
| 49 | Lab 701 (Lt. 7) | Lt. 7 — Gedung Lama | `701` | `10.0.33.128/25` | `255.255.255.128` | `10.0.33.129` | `10.0.33.130–10.0.33.170` | `10.0.33.171–10.0.33.254` | `10.0.33.255` |
| 50 | Lab 702 (Lt. 7) | Lt. 7 — Gedung Lama | `702` | `10.0.34.0/25` | `255.255.255.128` | `10.0.34.1` | `10.0.34.2–10.0.34.42` | `10.0.34.43–10.0.34.126` | `10.0.34.127` |
| 51 | Lab 703 (Lt. 7) | Lt. 7 — Gedung Lama | `703` | `10.0.34.128/25` | `255.255.255.128` | `10.0.34.129` | `10.0.34.130–10.0.34.170` | `10.0.34.171–10.0.34.254` | `10.0.34.255` |
| 52 | Lab 704 (Lt. 7) | Lt. 7 — Gedung Lama | `704` | `10.0.35.0/25` | `255.255.255.128` | `10.0.35.1` | `10.0.35.2–10.0.35.42` | `10.0.35.43–10.0.35.126` | `10.0.35.127` |
| 53 | Lab 705 (Lt. 7) | Lt. 7 — Gedung Lama | `705` | `10.0.35.128/25` | `255.255.255.128` | `10.0.35.129` | `10.0.35.130–10.0.35.170` | `10.0.35.171–10.0.35.254` | `10.0.35.255` |
| 54 | Lab 706 (Lt. 7) | Lt. 7 — Gedung Lama | `706` | `10.0.36.0/25` | `255.255.255.128` | `10.0.36.1` | `10.0.36.2–10.0.36.42` | `10.0.36.43–10.0.36.126` | `10.0.36.127` |
| 55 | Lab 707 (Lt. 7) | Lt. 7 — Gedung Lama | `707` | `10.0.36.128/25` | `255.255.255.128` | `10.0.36.129` | `10.0.36.130–10.0.36.170` | `10.0.36.171–10.0.36.254` | `10.0.36.255` |
| 56 | Lab 708 (Lt. 7) | Lt. 7 — Gedung Lama | `708` | `10.0.37.0/25` | `255.255.255.128` | `10.0.37.1` | `10.0.37.2–10.0.37.42` | `10.0.37.43–10.0.37.126` | `10.0.37.127` |
| 57 | Lab 709 (Lt. 7) | Lt. 7 — Gedung Lama | `709` | `10.0.37.128/25` | `255.255.255.128` | `10.0.37.129` | `10.0.37.130–10.0.37.170` | `10.0.37.171–10.0.37.254` | `10.0.37.255` |
| 58 | Lab 710 (Lt. 7) | Lt. 7 — Gedung Lama | `710` | `10.0.38.0/25` | `255.255.255.128` | `10.0.38.1` | `10.0.38.2–10.0.38.42` | `10.0.38.43–10.0.38.126` | `10.0.38.127` |
| 59 | Lab 721 (Lt. 7) | Lt. 7 — Gedung Baru | `721` | `10.0.38.128/25` | `255.255.255.128` | `10.0.38.129` | `10.0.38.130–10.0.38.170` | `10.0.38.171–10.0.38.254` | `10.0.38.255` |
| 60 | Lab 722 (Lt. 7) | Lt. 7 — Gedung Baru | `722` | `10.0.39.0/25` | `255.255.255.128` | `10.0.39.1` | `10.0.39.2–10.0.39.42` | `10.0.39.43–10.0.39.126` | `10.0.39.127` |
| 61 | Lab 723 (Lt. 7) | Lt. 7 — Gedung Baru | `723` | `10.0.39.128/25` | `255.255.255.128` | `10.0.39.129` | `10.0.39.130–10.0.39.170` | `10.0.39.171–10.0.39.254` | `10.0.39.255` |
| 62 | Lab 725 (Lt. 7) | Lt. 7 — Gedung Baru | `725` | `10.0.40.0/25` | `255.255.255.128` | `10.0.40.1` | `10.0.40.2–10.0.40.42` | `10.0.40.43–10.0.40.126` | `10.0.40.127` |
| 63 | Lab 727 (Lt. 7) | Lt. 7 — Gedung Baru | `727` | `10.0.40.128/25` | `255.255.255.128` | `10.0.40.129` | `10.0.40.130–10.0.40.170` | `10.0.40.171–10.0.40.254` | `10.0.40.255` |
| 64 | Lab 729 (Lt. 7) | Lt. 7 — Gedung Baru | `729` | `10.0.41.0/25` | `255.255.255.128` | `10.0.41.1` | `10.0.41.2–10.0.41.42` | `10.0.41.43–10.0.41.126` | `10.0.41.127` |
| 65 | SAC - Student Advisory Center (Lt. 5) | Lt. 5 — Zona Tengah | `550` | `10.0.41.128/26` | `255.255.255.192` | `10.0.41.129` | `10.0.41.130–10.0.41.139` | `10.0.41.140–10.0.41.190` | `10.0.41.191` |
| 66 | BNLC - BINUS Language Center (Lt. 7) | Lt. 7 — Zona Tengah | `750` | `10.0.41.192/26` | `255.255.255.192` | `10.0.41.193` | `10.0.41.194–10.0.41.203` | `10.0.41.204–10.0.41.254` | `10.0.41.255` |
| 67 | SLC Lt. 7 (Software Lab Center) | Lt. 7 — Zona Tengah | `751` | `10.0.42.0/26` | `255.255.255.192` | `10.0.42.1` | `10.0.42.2–10.0.42.19` | `10.0.42.20–10.0.42.62` | `10.0.42.63` |
| 68 | Lab 711A (Lt. 7) | Lt. 7 — Zona Tengah | `711` | `10.0.42.64/26` | `255.255.255.192` | `10.0.42.65` | `10.0.42.66–10.0.42.80` | `10.0.42.81–10.0.42.126` | `10.0.42.127` |
| 69 | Lab 711B (Lt. 7) | Lt. 7 — Zona Tengah | `712` | `10.0.42.128/26` | `255.255.255.192` | `10.0.42.129` | `10.0.42.130–10.0.42.144` | `10.0.42.145–10.0.42.190` | `10.0.42.191` |
| 70 | Lab 711C (Lt. 7) | Lt. 7 — Zona Tengah | `713` | `10.0.42.192/26` | `255.255.255.192` | `10.0.42.193` | `10.0.42.194–10.0.42.208` | `10.0.42.209–10.0.42.254` | `10.0.42.255` |
| 71 | Server SLC (Ruang Server - Core) | Lt. 6 — Zona Tengah (Core) | `99` | `10.0.43.0/29` | `255.255.255.248` | `10.0.43.1` | `10.0.43.2–10.0.43.4` | — | `10.0.43.7` |
| 72 | P2P MLS <-> Router Lt. 5 | Core (P2P) | — | `10.0.43.8/30` | `255.255.255.252` | — | 10.0.43.9 (MLS), 10.0.43.10 (Router) | — | `10.0.43.11` |
| 73 | P2P MLS <-> Router Lt. 6 | Core (P2P) | — | `10.0.43.12/30` | `255.255.255.252` | — | 10.0.43.13 (MLS), 10.0.43.14 (Router) | — | `10.0.43.15` |
| 74 | P2P MLS <-> Router Lt. 7 | Core (P2P) | — | `10.0.43.16/30` | `255.255.255.252` | — | 10.0.43.17 (MLS), 10.0.43.18 (Router) | — | `10.0.43.19` |

</details>

---

## 6. Application Layer (`Server SLC` — `VLAN 99`, `10.0.43.0/29`)

Seluruh layanan dijalankan pada **3 server terpisah** di Ruang **`Server SLC`** (IP Static, Gateway `10.0.43.1` pada `MLS-Core` `Gig1/0/5`):

| Server | IP Static | Subnet Mask | Gateway | Layanan & Konfigurasi Packet Tracer |
| :--- | :--- | :--- | :--- | :--- |
| **DNS Server (`DNS-Server`)** | `10.0.43.2` | `255.255.255.248` | `10.0.43.1` | DNS **On** — A-Record: `binus.ac.id` → `10.0.43.3`, `www.binus.ac.id` → `10.0.43.3`, `mail.binus.ac.id` → `10.0.43.4` |
| **Web Server (`Web-Server`)** | `10.0.43.3` | `255.255.255.248` | `10.0.43.1` | HTTP **On** & HTTPS **On** — hosting halaman portal BINUS University (`index.html`) |
| **Email Server (`Email-Server`)** | `10.0.43.4` | `255.255.255.248` | `10.0.43.1` | SMTP **On** & POP3 **On** — Domain Name `binus.ac.id` + akun user uji (`dosen` & `mahasiswa`, password `binus123`) |

* **Distribusi DNS ke Client:** Seluruh DHCP pool di `Router-L5`, `Router-L6`, dan `Router-L7` menyertakan `dns-server 10.0.43.2`, serta seluruh PC Fixed IP mengisi DNS Server = `10.0.43.2`.

---

## 7. Media Jaringan, Konektor, & Perhitungan Panjang Kabel

### Media & Konektor
| Segmen Koneksi | Media | Konektor | Alasan |
| :--- | :--- | :--- | :--- |
| **`MLS-Core` ↔ `Router-L5`, `Router-L6`, `Router-L7`** | UTP Cat6 (Straight-Through) | RJ45 | Jarak vertikal antar-lantai 5–10 m (< 100 m), sesuai port RJ45 bawaan `3650-24PS` & `2911` |
| **`MLS-Core` ↔ `SW-Server` (`Server SLC`)** | UTP Cat6 (Straight-Through) | RJ45 | Berada di ruang server/MDF yang sama (~5 m), `Gig1/0/5` ↔ `Gig0/1` |
| **`Router-L<x>` (`Gig0/2`) ↔ `SW-L<x>-Tengah`** | UTP Cat6 (Straight-Through) | RJ45 | Berada di rak Zona Tengah yang sama (~5 m), link trunk Router-on-a-Stick |
| **`SW-L<x>-Tengah` ↔ `SW-L<x>-Lama` & `SW-L<x>-Baru`** | UTP Cat6 (Cross-Over) | RJ45 | Jarak antar-zona ~75 m (di bawah batas 100 m Cat6 `1000BASE-T`) |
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
| **Core Router / MLS** | `3650-24PS` *(Multilayer Switch)* | 1 | Layer 3 routing (`ip routing`), OSPF Area 0, routed ports `Gig1/0/2–5` |
| **Router Lantai (Lt. 5, 6, 7)** | `2911` | 3 | 3 port Gigabit RJ45; subinterface 802.1Q (Router-on-a-Stick), OSPF, DHCP Pool |
| **Switch Zona, Auditorium, & Server** | `2960-24TT` | 11 | 9 Switch Zona (`3/lantai`) + 1 `SW-Auditorium` + 1 `SW-Server` |
| **Access Point** | `AccessPoint-PT` *(Layer 2)* | 77 | 6 AP Auditorium + 2 AP Lab `724` + 2 AP Lab `730` + 67 AP ruangan lain; 1 SSID seragam + MAC Filter |
| **Server (`Server SLC`)** | `Server-PT` | 3 | `DNS-Server` (`10.0.43.2`), `Web-Server` (`10.0.43.3`), `Email-Server` (`10.0.43.4`) |
| **End Devices (Representatif)** | `PC-PT`, `Laptop-PT`, `SMARTPHONE-PT` | 210 | 1 PC Fixed IP + 1 Laptop DHCP + 1 Smartphone DHCP per ruangan (70 ruangan user) |

---

## 8. Status Implementasi & Checklist

- [x] Inventaris 71 ruangan diselaraskan penuh terhadap denah resmi & pembagian kelompok (Lt. 5: 1 Auditorium + 23 Kelas + SAC; Lt. 6: 4 Kelas `601–604` + 17 Lab `605–610, 621–631` + `SLC Lt. 6` + `Server SLC`; Lt. 7: 21 Lab `701–710, 711A-C, 721–730` + `BNLC` + `SLC Lt. 7`).
- [x] Desain **VLAN per ruangan** (`99`, `500–550`, `601–650`, `701–751`) dan tabel **74 subnet VLSM kontigu** (`10.0.0.0/21` s/d `10.0.43.16/30`) diverifikasi bebas celah & tumpang tindih.
- [x] Perhitungan media UTP Cat6 & panjang kabel diperbarui untuk seluruh 71 ruangan (tarikan langsung & optimasi switch lokal).
- [x] Pembaruan topologi, konfigurasi OSPF/VLAN/DHCP/DNS/Web/Email, dan verifikasi end-to-end pada `AOLCompNet.pkt` di Cisco Packet Tracer 9.0.1 selesai (OSPF FULL 4 router / 0 gap, 140/140 wireless DHCP aktif, ping lintas 3 lantai 4/4, `nslookup`, Web HTTP/HTTPS `binus.ac.id`, dan Email `@binus.ac.id`).
