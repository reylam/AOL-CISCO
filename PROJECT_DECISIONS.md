# Keputusan & Asumsi Desain Jaringan — AOL Computer Network

Dokumen ini merangkum seluruh keputusan dan asumsi desain arsitektur kelompok untuk proyek **AOL Computer Network (CPEN6247001)** — perancangan jaringan 3 lantai di **Binus Kampus Anggrek** menggunakan **Cisco Packet Tracer**.

---

## 1. Ruang Lingkup & Kriteria Penilaian

* **Lokasi:** Binus Kampus Anggrek — **Lantai 5, Lantai 6, dan Lantai 7**.
* **Catatan Denah:** Link lama pada `soalAOL.docx` (`onlinelearning.binus.ac.id`) sudah tidak aktif; link terbaru di `DENAH-KAMPUS-BINUS.docx` adalah `https://online.binus.ac.id/kampus-anggrek/`. Tata letak dan dimensi di bawah menggunakan asumsi realistis kelompok yang siap dicocokkan ulang terhadap denah pada link terbaru tersebut.
* **Bobot Rubrik AOL (`soalAOL.docx`):**
  1. Perangkat, jenis media, konektor, & perhitungan panjang kabel — **15%**
  2. IP Addressing & Subnetting (VLSM) — **40%**
  3. Routing (3 lantai + core) — **30%**
  4. Application Layer (Web/HTTP, Email/SMTP-POP3, DNS) — **15%**

---

## 2. Profil Ruangan & Asumsi Kebutuhan Host

**Asumsi Umum:**
* Setiap orang (mahasiswa, dosen, dan asisten lab) diasumsikan membawa **1 HP + 1 Laptop** (**2 perangkat wireless**) yang terhubung ke Access Point.
* **PC** menggunakan **Fixed (Static) IP**; perangkat wireless (HP & Laptop) mendapatkan IP dari **DHCP Pool** di router lantai masing-masing.

| Tipe Ruangan | Kapasitas Orang | Wireless Devices (2/orang) | Perangkat Kabel (Fixed IP) | Access Point | Estimasi Total Host / Ruangan | Catatan Ukuran Subnet VLSM |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Auditorium** | 600 orang | 1.200 | 5 PC | 6 AP (1 Switch khusus) | **1.205** *(+ 6 AP & 1 GW = 1.212)* | `/21` (2.046 usable host) |
| **Ruang Kelas** | 60 mhs + 1 dosen = **61** | 122 | 1 PC dosen | 1 AP | **123** *(+ 1 AP & 1 GW = 125)* | `/25` (126 usable host — **final**) |
| **Ruang Lab** | 39 mhs + 1 aslab + 1 dosen = **41** | 82 | 41 PC | 1 AP | **123** *(+ 1 AP & 1 GW = 125)* | `/25` (126 usable host — **final**) |
| **Ruang Server** | — | 0 | 3 Server (DNS, Email, Web) | 0 | **3** *(+ 1 GW = 4)* | `/29` (6 usable host — **final**) |

> **Keputusan Final:** Kelompok menetapkan **`/25`** (126 usable host) untuk seluruh Ruang Kelas & Ruang Lab dan **`/29`** untuk Ruang Server demi efisiensi VLSM optimal. Seluruh Access Point menggunakan **1 SSID seragam** dengan **MAC Address Filter per AP** agar tiap perangkat wireless terhubung ke AP/VLAN ruangannya sendiri.

---

## 3. Komposisi Lantai & Distribusi Zona

Kampus Anggrek memiliki panjang **> 200 meter**, sehingga tiap lantai dibagi menjadi **3 zona** (**Gedung Lama**, **Zona Tengah**, **Gedung Baru**) dengan masing-masing switch agar panjang kabel UTP tidak melebihi batas 100 meter.

### Asumsi Dimensi Gedung (untuk Perhitungan Panjang Kabel)
* **Panjang total gedung:** `200 meter` (Gedung Lama `~67 m` + Zona Tengah `~66 m` + Gedung Baru `~67 m`).
* **Lebar gedung:** `50 meter` (koridor di tengah, ruangan di sisi kiri & kanan).
* **Tinggi antar lantai:** `4 meter`.
* **Posisi Core & Router Lantai:** MLS Utama berada di ruang MDF **Zona Tengah Lantai 5** (dekat Ruang Server), sejajar vertikal dengan Router Lantai 5, 6, dan 7 di Zona Tengah tiap lantai.

### Pembagian Ruangan per Zona

| Lantai | Total Ruangan | Gedung Lama | Zona Tengah | Gedung Baru |
| :--- | :--- | :--- | :--- | :--- |
| **Lantai 5** | 1 Auditorium, 18 Kelas | 1 Auditorium, 2 Kelas | 8 Kelas *(+ Router Lt. 5)* | 8 Kelas |
| **Lantai 6** | 10 Lab, 14 Kelas | 4 Lab, 4 Kelas | 2 Lab, 6 Kelas *(+ Router Lt. 6)* | 4 Lab, 4 Kelas |
| **Lantai 7** | 10 Lab, 14 Kelas | 4 Lab, 4 Kelas | 2 Lab, 6 Kelas *(+ Router Lt. 7)* | 4 Lab, 4 Kelas |
| **Ruang Server** | 1 Ruang Server (fisik di Lt. 5) | — | Terhubung langsung ke **MLS Utama** *(di luar cluster Lt. 5 di Packet Tracer)* | — |

**Total Ruangan:** 1 Auditorium + 46 Ruang Kelas + 20 Ruang Lab + 1 Ruang Server = **68 ruangan**.

---

## 4. Arsitektur Jaringan, Routing, & DHCP

### Topologi Hierarkis
1. **Core Layer:** **Multilayer Switch (MLS)** sebagai router utama Kampus Anggrek.
2. **Distribution Layer (per Lantai):** 1 **Router** di Zona Tengah tiap lantai (Lt. 5, Lt. 6, Lt. 7) yang terhubung ke MLS utama via routed link (`/30`).
3. **Access Layer (per Zona):** Switch di **Gedung Lama**, **Zona Tengah**, dan **Gedung Baru** pada tiap lantai — Router Lantai (`Gig0/2`) terhubung ke `SW-Tengah`, lalu `SW-Tengah` meneruskan link trunk ke `SW-Lama` dan `SW-Baru` — ditambah **1 Switch khusus** di Auditorium dan **1 Switch** di Ruang Server.
4. **Ruang Server:** Terhubung langsung ke **MLS Utama** (bukan ke Router Lantai 5) dan ditempatkan di luar cluster Lantai 5 pada Cisco Packet Tracer.

### Keputusan Routing & DHCP
* **Routing Protocol:** **OSPF** (Single-Area `Area 0`) antar MLS Utama dan Router Lantai 5, 6, 7.
* **DHCP:** Menggunakan **DHCP Pool** langsung di masing-masing **Router Lantai** (`ip dhcp pool`).
* **Pemisahan Fixed IP vs DHCP dalam 1 Subnet Ruangan:**
  * Gunakan `ip dhcp excluded-address` pada setiap pool untuk mencadangkan alamat **Default Gateway** dan **Fixed IP PC** (misal: `.1` untuk gateway, `.2–.6` untuk 5 PC Auditorium, `.2` untuk PC dosen di Kelas, `.2–.42` untuk 41 PC Lab).
  * Sisa alamat di subnet otomatis dibagikan oleh DHCP kepada perangkat wireless (HP & Laptop) melalui Access Point.

---

## 5. IP Addressing, VLSM, & Struktur VLAN

* **Base Network:** `10.0.0.0/8` (IP Private Kelas A).
* **Granularitas Subnet:** **Setiap ruangan memiliki subnet VLSM sendiri** (disesuaikan dengan kebutuhan host ruangan tersebut), ditambah subnet `/30` untuk link point-to-point (Router Lantai ↔ MLS) dan subnet khusus Ruang Server.

### Desain VLAN (1 Ruangan = 1 VLAN = 1 Subnet)
Setiap ruangan menggunakan **1 VLAN dan 1 Subnet tersendiri**, dengan **konvensi penomoran VLAN dikelompokkan per lantai**:

| Lantai / Area | Rentang VLAN ID | Pembagian |
| :--- | :---: | :--- |
| **Ruang Server** | `VLAN 99` | 1 VLAN khusus DNS, Email, dan Web Server |
| **Lantai 5** | `VLAN 500 – 518` | `500` = Auditorium; `501–518` = Ruang Kelas 501–518 |
| **Lantai 6** | `VLAN 601 – 624` | `601–610` = Lab 601–610; `611–624` = Ruang Kelas 611–624 |
| **Lantai 7** | `VLAN 701 – 724` | `701–710` = Lab 701–710; `711–724` = Ruang Kelas 711–724 |

* **Inter-VLAN Routing:** Dikonfigurasi di **Router Lantai** menggunakan **Router-on-a-Stick** (subinterface `Gig0/2.<VLAN_ID>` dengan enkapsulasi `dot1Q`).
* **Link Switch Zona ↔ Router Lantai:** Router Lantai (`Gig0/2`) terhubung ke `SW-Tengah` sebagai **Trunk Port** (802.1Q), kemudian `SW-Tengah` meneruskan link trunk ke `SW-Lama` dan `SW-Baru` agar seluruh VLAN ruangan pada ketiga zona dapat lewat ke Router Lantai.
* **Strategi Wireless:** Seluruh AP menggunakan **1 SSID seragam** di seluruh kampus dan dilengkapi **MAC Filter per AP** agar perangkat wireless setiap ruangan hanya berasosiasi ke AP/VLAN ruangannya (tidak melompat ke AP ruangan lain di simulasi).

### Tabel Alokasi IP VLSM Aktual (`10.0.0.0/21` s/d `10.0.41.16/30`)

| Blok / Area | VLAN ID | Jumlah Subnet | Rentang Subnet VLSM | Subnet Mask | Usable Host / Subnet |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **Auditorium (Lt. 5)** | `500` | 1 | `10.0.0.0/21` | `255.255.248.0` | 2.046 |
| **Ruang Kelas Lt. 5 (18 kelas)** | `501 – 518` | 18 | `10.0.8.0/25` – `10.0.16.128/25` | `255.255.255.128` | 126 |
| **Ruang Lab Lt. 6 (10 lab)** | `601 – 610` | 10 | `10.0.17.0/25` – `10.0.21.128/25` | `255.255.255.128` | 126 |
| **Ruang Kelas Lt. 6 (14 kelas)** | `611 – 624` | 14 | `10.0.22.0/25` – `10.0.28.128/25` | `255.255.255.128` | 126 |
| **Ruang Lab Lt. 7 (10 lab)** | `701 – 710` | 10 | `10.0.29.0/25` – `10.0.33.128/25` | `255.255.255.128` | 126 |
| **Ruang Kelas Lt. 7 (14 kelas)** | `711 – 724` | 14 | `10.0.34.0/25` – `10.0.40.128/25` | `255.255.255.128` | 126 |
| **Ruang Server** | `99` | 1 | `10.0.41.0/29` | `255.255.255.248` | 6 |
| **P2P MLS ↔ Router Lt. 5** | — | 1 | `10.0.41.8/30` | `255.255.255.252` | 2 |
| **P2P MLS ↔ Router Lt. 6** | — | 1 | `10.0.41.12/30` | `255.255.255.252` | 2 |
| **P2P MLS ↔ Router Lt. 7** | — | 1 | `10.0.41.16/30` | `255.255.255.252` | 2 |

> **Catatan:** Total alokasi menggunakan **71 subnet** (`1 × /21`, `66 × /25`, `1 × /29`, `3 × /30`) secara kontigu mulai `10.0.0.0/21` hingga `10.0.41.16/30`. Detail IP spesifik per host/server akan diverifikasi langsung terhadap `AOLCompNet.pkt`.

<details>
<summary><strong>Rincian Lengkap 71 Subnet VLSM (Klik untuk buka/tutup)</strong></summary>

| Ruangan / Link | VLAN | Network / Prefix | Subnet Mask | Gateway | Fixed IP (Excluded) | DHCP Pool (Wireless) | Broadcast |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| Auditorium Lt. 5 | `500` | `10.0.0.0/21` | `255.255.248.0` | `10.0.0.1` | `10.0.0.2`–`10.0.0.6` | `10.0.0.7`–`10.0.7.254` | `10.0.7.255` |
| Kelas 501 (Lt. 5) | `501` | `10.0.8.0/25` | `255.255.255.128` | `10.0.8.1` | `10.0.8.2` | `10.0.8.3`–`10.0.8.126` | `10.0.8.127` |
| Kelas 502 (Lt. 5) | `502` | `10.0.8.128/25` | `255.255.255.128` | `10.0.8.129` | `10.0.8.130` | `10.0.8.131`–`10.0.8.254` | `10.0.8.255` |
| Kelas 503 (Lt. 5) | `503` | `10.0.9.0/25` | `255.255.255.128` | `10.0.9.1` | `10.0.9.2` | `10.0.9.3`–`10.0.9.126` | `10.0.9.127` |
| Kelas 504 (Lt. 5) | `504` | `10.0.9.128/25` | `255.255.255.128` | `10.0.9.129` | `10.0.9.130` | `10.0.9.131`–`10.0.9.254` | `10.0.9.255` |
| Kelas 505 (Lt. 5) | `505` | `10.0.10.0/25` | `255.255.255.128` | `10.0.10.1` | `10.0.10.2` | `10.0.10.3`–`10.0.10.126` | `10.0.10.127` |
| Kelas 506 (Lt. 5) | `506` | `10.0.10.128/25` | `255.255.255.128` | `10.0.10.129` | `10.0.10.130` | `10.0.10.131`–`10.0.10.254` | `10.0.10.255` |
| Kelas 507 (Lt. 5) | `507` | `10.0.11.0/25` | `255.255.255.128` | `10.0.11.1` | `10.0.11.2` | `10.0.11.3`–`10.0.11.126` | `10.0.11.127` |
| Kelas 508 (Lt. 5) | `508` | `10.0.11.128/25` | `255.255.255.128` | `10.0.11.129` | `10.0.11.130` | `10.0.11.131`–`10.0.11.254` | `10.0.11.255` |
| Kelas 509 (Lt. 5) | `509` | `10.0.12.0/25` | `255.255.255.128` | `10.0.12.1` | `10.0.12.2` | `10.0.12.3`–`10.0.12.126` | `10.0.12.127` |
| Kelas 510 (Lt. 5) | `510` | `10.0.12.128/25` | `255.255.255.128` | `10.0.12.129` | `10.0.12.130` | `10.0.12.131`–`10.0.12.254` | `10.0.12.255` |
| Kelas 511 (Lt. 5) | `511` | `10.0.13.0/25` | `255.255.255.128` | `10.0.13.1` | `10.0.13.2` | `10.0.13.3`–`10.0.13.126` | `10.0.13.127` |
| Kelas 512 (Lt. 5) | `512` | `10.0.13.128/25` | `255.255.255.128` | `10.0.13.129` | `10.0.13.130` | `10.0.13.131`–`10.0.13.254` | `10.0.13.255` |
| Kelas 513 (Lt. 5) | `513` | `10.0.14.0/25` | `255.255.255.128` | `10.0.14.1` | `10.0.14.2` | `10.0.14.3`–`10.0.14.126` | `10.0.14.127` |
| Kelas 514 (Lt. 5) | `514` | `10.0.14.128/25` | `255.255.255.128` | `10.0.14.129` | `10.0.14.130` | `10.0.14.131`–`10.0.14.254` | `10.0.14.255` |
| Kelas 515 (Lt. 5) | `515` | `10.0.15.0/25` | `255.255.255.128` | `10.0.15.1` | `10.0.15.2` | `10.0.15.3`–`10.0.15.126` | `10.0.15.127` |
| Kelas 516 (Lt. 5) | `516` | `10.0.15.128/25` | `255.255.255.128` | `10.0.15.129` | `10.0.15.130` | `10.0.15.131`–`10.0.15.254` | `10.0.15.255` |
| Kelas 517 (Lt. 5) | `517` | `10.0.16.0/25` | `255.255.255.128` | `10.0.16.1` | `10.0.16.2` | `10.0.16.3`–`10.0.16.126` | `10.0.16.127` |
| Kelas 518 (Lt. 5) | `518` | `10.0.16.128/25` | `255.255.255.128` | `10.0.16.129` | `10.0.16.130` | `10.0.16.131`–`10.0.16.254` | `10.0.16.255` |
| Lab 601 (Lt. 6) | `601` | `10.0.17.0/25` | `255.255.255.128` | `10.0.17.1` | `10.0.17.2`–`10.0.17.42` | `10.0.17.43`–`10.0.17.126` | `10.0.17.127` |
| Lab 602 (Lt. 6) | `602` | `10.0.17.128/25` | `255.255.255.128` | `10.0.17.129` | `10.0.17.130`–`10.0.17.170` | `10.0.17.171`–`10.0.17.254` | `10.0.17.255` |
| Lab 603 (Lt. 6) | `603` | `10.0.18.0/25` | `255.255.255.128` | `10.0.18.1` | `10.0.18.2`–`10.0.18.42` | `10.0.18.43`–`10.0.18.126` | `10.0.18.127` |
| Lab 604 (Lt. 6) | `604` | `10.0.18.128/25` | `255.255.255.128` | `10.0.18.129` | `10.0.18.130`–`10.0.18.170` | `10.0.18.171`–`10.0.18.254` | `10.0.18.255` |
| Lab 605 (Lt. 6) | `605` | `10.0.19.0/25` | `255.255.255.128` | `10.0.19.1` | `10.0.19.2`–`10.0.19.42` | `10.0.19.43`–`10.0.19.126` | `10.0.19.127` |
| Lab 606 (Lt. 6) | `606` | `10.0.19.128/25` | `255.255.255.128` | `10.0.19.129` | `10.0.19.130`–`10.0.19.170` | `10.0.19.171`–`10.0.19.254` | `10.0.19.255` |
| Lab 607 (Lt. 6) | `607` | `10.0.20.0/25` | `255.255.255.128` | `10.0.20.1` | `10.0.20.2`–`10.0.20.42` | `10.0.20.43`–`10.0.20.126` | `10.0.20.127` |
| Lab 608 (Lt. 6) | `608` | `10.0.20.128/25` | `255.255.255.128` | `10.0.20.129` | `10.0.20.130`–`10.0.20.170` | `10.0.20.171`–`10.0.20.254` | `10.0.20.255` |
| Lab 609 (Lt. 6) | `609` | `10.0.21.0/25` | `255.255.255.128` | `10.0.21.1` | `10.0.21.2`–`10.0.21.42` | `10.0.21.43`–`10.0.21.126` | `10.0.21.127` |
| Lab 610 (Lt. 6) | `610` | `10.0.21.128/25` | `255.255.255.128` | `10.0.21.129` | `10.0.21.130`–`10.0.21.170` | `10.0.21.171`–`10.0.21.254` | `10.0.21.255` |
| Kelas 611 (Lt. 6) | `611` | `10.0.22.0/25` | `255.255.255.128` | `10.0.22.1` | `10.0.22.2` | `10.0.22.3`–`10.0.22.126` | `10.0.22.127` |
| Kelas 612 (Lt. 6) | `612` | `10.0.22.128/25` | `255.255.255.128` | `10.0.22.129` | `10.0.22.130` | `10.0.22.131`–`10.0.22.254` | `10.0.22.255` |
| Kelas 613 (Lt. 6) | `613` | `10.0.23.0/25` | `255.255.255.128` | `10.0.23.1` | `10.0.23.2` | `10.0.23.3`–`10.0.23.126` | `10.0.23.127` |
| Kelas 614 (Lt. 6) | `614` | `10.0.23.128/25` | `255.255.255.128` | `10.0.23.129` | `10.0.23.130` | `10.0.23.131`–`10.0.23.254` | `10.0.23.255` |
| Kelas 615 (Lt. 6) | `615` | `10.0.24.0/25` | `255.255.255.128` | `10.0.24.1` | `10.0.24.2` | `10.0.24.3`–`10.0.24.126` | `10.0.24.127` |
| Kelas 616 (Lt. 6) | `616` | `10.0.24.128/25` | `255.255.255.128` | `10.0.24.129` | `10.0.24.130` | `10.0.24.131`–`10.0.24.254` | `10.0.24.255` |
| Kelas 617 (Lt. 6) | `617` | `10.0.25.0/25` | `255.255.255.128` | `10.0.25.1` | `10.0.25.2` | `10.0.25.3`–`10.0.25.126` | `10.0.25.127` |
| Kelas 618 (Lt. 6) | `618` | `10.0.25.128/25` | `255.255.255.128` | `10.0.25.129` | `10.0.25.130` | `10.0.25.131`–`10.0.25.254` | `10.0.25.255` |
| Kelas 619 (Lt. 6) | `619` | `10.0.26.0/25` | `255.255.255.128` | `10.0.26.1` | `10.0.26.2` | `10.0.26.3`–`10.0.26.126` | `10.0.26.127` |
| Kelas 620 (Lt. 6) | `620` | `10.0.26.128/25` | `255.255.255.128` | `10.0.26.129` | `10.0.26.130` | `10.0.26.131`–`10.0.26.254` | `10.0.26.255` |
| Kelas 621 (Lt. 6) | `621` | `10.0.27.0/25` | `255.255.255.128` | `10.0.27.1` | `10.0.27.2` | `10.0.27.3`–`10.0.27.126` | `10.0.27.127` |
| Kelas 622 (Lt. 6) | `622` | `10.0.27.128/25` | `255.255.255.128` | `10.0.27.129` | `10.0.27.130` | `10.0.27.131`–`10.0.27.254` | `10.0.27.255` |
| Kelas 623 (Lt. 6) | `623` | `10.0.28.0/25` | `255.255.255.128` | `10.0.28.1` | `10.0.28.2` | `10.0.28.3`–`10.0.28.126` | `10.0.28.127` |
| Kelas 624 (Lt. 6) | `624` | `10.0.28.128/25` | `255.255.255.128` | `10.0.28.129` | `10.0.28.130` | `10.0.28.131`–`10.0.28.254` | `10.0.28.255` |
| Lab 701 (Lt. 7) | `701` | `10.0.29.0/25` | `255.255.255.128` | `10.0.29.1` | `10.0.29.2`–`10.0.29.42` | `10.0.29.43`–`10.0.29.126` | `10.0.29.127` |
| Lab 702 (Lt. 7) | `702` | `10.0.29.128/25` | `255.255.255.128` | `10.0.29.129` | `10.0.29.130`–`10.0.29.170` | `10.0.29.171`–`10.0.29.254` | `10.0.29.255` |
| Lab 703 (Lt. 7) | `703` | `10.0.30.0/25` | `255.255.255.128` | `10.0.30.1` | `10.0.30.2`–`10.0.30.42` | `10.0.30.43`–`10.0.30.126` | `10.0.30.127` |
| Lab 704 (Lt. 7) | `704` | `10.0.30.128/25` | `255.255.255.128` | `10.0.30.129` | `10.0.30.130`–`10.0.30.170` | `10.0.30.171`–`10.0.30.254` | `10.0.30.255` |
| Lab 705 (Lt. 7) | `705` | `10.0.31.0/25` | `255.255.255.128` | `10.0.31.1` | `10.0.31.2`–`10.0.31.42` | `10.0.31.43`–`10.0.31.126` | `10.0.31.127` |
| Lab 706 (Lt. 7) | `706` | `10.0.31.128/25` | `255.255.255.128` | `10.0.31.129` | `10.0.31.130`–`10.0.31.170` | `10.0.31.171`–`10.0.31.254` | `10.0.31.255` |
| Lab 707 (Lt. 7) | `707` | `10.0.32.0/25` | `255.255.255.128` | `10.0.32.1` | `10.0.32.2`–`10.0.32.42` | `10.0.32.43`–`10.0.32.126` | `10.0.32.127` |
| Lab 708 (Lt. 7) | `708` | `10.0.32.128/25` | `255.255.255.128` | `10.0.32.129` | `10.0.32.130`–`10.0.32.170` | `10.0.32.171`–`10.0.32.254` | `10.0.32.255` |
| Lab 709 (Lt. 7) | `709` | `10.0.33.0/25` | `255.255.255.128` | `10.0.33.1` | `10.0.33.2`–`10.0.33.42` | `10.0.33.43`–`10.0.33.126` | `10.0.33.127` |
| Lab 710 (Lt. 7) | `710` | `10.0.33.128/25` | `255.255.255.128` | `10.0.33.129` | `10.0.33.130`–`10.0.33.170` | `10.0.33.171`–`10.0.33.254` | `10.0.33.255` |
| Kelas 711 (Lt. 7) | `711` | `10.0.34.0/25` | `255.255.255.128` | `10.0.34.1` | `10.0.34.2` | `10.0.34.3`–`10.0.34.126` | `10.0.34.127` |
| Kelas 712 (Lt. 7) | `712` | `10.0.34.128/25` | `255.255.255.128` | `10.0.34.129` | `10.0.34.130` | `10.0.34.131`–`10.0.34.254` | `10.0.34.255` |
| Kelas 713 (Lt. 7) | `713` | `10.0.35.0/25` | `255.255.255.128` | `10.0.35.1` | `10.0.35.2` | `10.0.35.3`–`10.0.35.126` | `10.0.35.127` |
| Kelas 714 (Lt. 7) | `714` | `10.0.35.128/25` | `255.255.255.128` | `10.0.35.129` | `10.0.35.130` | `10.0.35.131`–`10.0.35.254` | `10.0.35.255` |
| Kelas 715 (Lt. 7) | `715` | `10.0.36.0/25` | `255.255.255.128` | `10.0.36.1` | `10.0.36.2` | `10.0.36.3`–`10.0.36.126` | `10.0.36.127` |
| Kelas 716 (Lt. 7) | `716` | `10.0.36.128/25` | `255.255.255.128` | `10.0.36.129` | `10.0.36.130` | `10.0.36.131`–`10.0.36.254` | `10.0.36.255` |
| Kelas 717 (Lt. 7) | `717` | `10.0.37.0/25` | `255.255.255.128` | `10.0.37.1` | `10.0.37.2` | `10.0.37.3`–`10.0.37.126` | `10.0.37.127` |
| Kelas 718 (Lt. 7) | `718` | `10.0.37.128/25` | `255.255.255.128` | `10.0.37.129` | `10.0.37.130` | `10.0.37.131`–`10.0.37.254` | `10.0.37.255` |
| Kelas 719 (Lt. 7) | `719` | `10.0.38.0/25` | `255.255.255.128` | `10.0.38.1` | `10.0.38.2` | `10.0.38.3`–`10.0.38.126` | `10.0.38.127` |
| Kelas 720 (Lt. 7) | `720` | `10.0.38.128/25` | `255.255.255.128` | `10.0.38.129` | `10.0.38.130` | `10.0.38.131`–`10.0.38.254` | `10.0.38.255` |
| Kelas 721 (Lt. 7) | `721` | `10.0.39.0/25` | `255.255.255.128` | `10.0.39.1` | `10.0.39.2` | `10.0.39.3`–`10.0.39.126` | `10.0.39.127` |
| Kelas 722 (Lt. 7) | `722` | `10.0.39.128/25` | `255.255.255.128` | `10.0.39.129` | `10.0.39.130` | `10.0.39.131`–`10.0.39.254` | `10.0.39.255` |
| Kelas 723 (Lt. 7) | `723` | `10.0.40.0/25` | `255.255.255.128` | `10.0.40.1` | `10.0.40.2` | `10.0.40.3`–`10.0.40.126` | `10.0.40.127` |
| Kelas 724 (Lt. 7) | `724` | `10.0.40.128/25` | `255.255.255.128` | `10.0.40.129` | `10.0.40.130` | `10.0.40.131`–`10.0.40.254` | `10.0.40.255` |
| Ruang Server | `99` | `10.0.41.0/29` | `255.255.255.248` | `10.0.41.1` | `10.0.41.2`–`10.0.41.4` | — | `10.0.41.7` |
| P2P MLS ↔ Router Lt. 5 | — | `10.0.41.8/30` | `255.255.255.252` | — | `10.0.41.9` (MLS), `10.0.41.10` (Router) | — | `10.0.41.11` |
| P2P MLS ↔ Router Lt. 6 | — | `10.0.41.12/30` | `255.255.255.252` | — | `10.0.41.13` (MLS), `10.0.41.14` (Router) | — | `10.0.41.15` |
| P2P MLS ↔ Router Lt. 7 | — | `10.0.41.16/30` | `255.255.255.252` | — | `10.0.41.17` (MLS), `10.0.41.18` (Router) | — | `10.0.41.19` |

</details>

---

## 6. Application Layer (Ruang Server — `VLAN 99`, `10.0.41.0/29`)

Seluruh layanan dijalankan pada **3 server terpisah** di Ruang Server (IP Static, Gateway `10.0.41.1` pada `MLS` SVI `Vlan99`):

| Server | Target IP Static | Subnet Mask | Gateway | Layanan & Konfigurasi Packet Tracer |
| :--- | :--- | :--- | :--- | :--- |
| **DNS Server** | `10.0.41.2` | `255.255.255.248` | `10.0.41.1` | DNS **On** — A-Record: `binus.ac.id` → `10.0.41.3`, `www.binus.ac.id` → `10.0.41.3`, `mail.binus.ac.id` → `10.0.41.4` |
| **Web Server** | `10.0.41.3` | `255.255.255.248` | `10.0.41.1` | HTTP **On** & HTTPS **On** — hosting halaman portal `binus.ac.id` (`index.html`) |
| **Email Server** | `10.0.41.4` | `255.255.255.248` | `10.0.41.1` | SMTP **On** & POP3 **On** — Domain Name `binus.ac.id` + akun user uji (mis. `dosen` & `mahasiswa`) |

* **Distribusi DNS ke Client:** Pastikan seluruh DHCP pool di Router Lantai 5, 6, dan 7 menyertakan `dns-server 10.0.41.2` (serta PC Fixed IP mengisi DNS Server = `10.0.41.2`) agar seluruh perangkat di 3 lantai dapat mengakses `binus.ac.id` dan `mail.binus.ac.id`.
* **Checklist Pengujian di Packet Tracer (`AOLCompNet.pkt`):**
  1. `nslookup binus.ac.id` dan `nslookup mail.binus.ac.id` dari PC/Laptop di Lt. 5, Lt. 6, dan Lt. 7 mengarah ke IP Web & Email Server.
  2. Buka `http://binus.ac.id` dan `https://www.binus.ac.id` dari **Web Browser** client → tampil halaman portal BINUS.
  3. Kirim & terima email antar-lantai via **Email Client** (`dosen@binus.ac.id` ↔ `mahasiswa@binus.ac.id`, Incoming/Outgoing Server: `mail.binus.ac.id`).

> **Catatan Verifikasi:** Urutan IP `.2/.3/.4` di atas akan dicocokkan langsung dengan konfigurasi aktual server di `AOLCompNet.pkt` begitu Packet Tracer + MCP terhubung.

---

## 7. Media Jaringan, Konektor, & Perangkat Cisco Packet Tracer

### Media & Konektor
| Segmen Koneksi | Media | Konektor | Alasan |
| :--- | :--- | :--- | :--- |
| **MLS Utama ↔ Router Lt. 5, 6, 7** | UTP Cat6 (Straight-Through) | RJ45 | Jarak vertikal antar-lantai 5–14 m (< 100 m), sesuai port RJ45 bawaan `3650-24PS` & `2911` |
| **MLS Utama ↔ Switch Ruang Server** | UTP Cat6 (Straight-Through) | RJ45 | Jarak ~15 m di lantai yang sama (< 100 m), terverifikasi di `.pkt` (`Gig1/0/5` ↔ `Gig0/1`) |
| **Router Lantai (`Gig0/2`) ↔ SW-Tengah** | UTP Cat6 (Straight-Through) | RJ45 | Berada di zona/rak yang sama (~5 m), link trunk Router-on-a-Stick |
| **SW-Tengah ↔ SW-Lama & SW-Baru** | UTP Cat6 (Cross-Over) | RJ45 | Jarak antar-zona ~75 m (di bawah batas 100 m Cat6 `1000BASE-T`); diteruskan lewat `SW-Tengah` karena `2911` memiliki 3 port Gigabit bawaan |
| **Switch Zona ↔ Switch Auditorium / PC / AP / Server** | UTP Cat6 (Cross-Over untuk Switch↔Switch; Straight-Through untuk End Device/AP) | RJ45 | Koneksi akses jarak < 100 m, mendukung 1 Gbps |

### Perkiraan Total Panjang Kabel

Asumsi penarikan kabel berdasarkan dimensi gedung **200 m × 50 m** (3 zona @ ~67 m, tinggi antar lantai 4 m):
* **Jarak antar-zona (`SW-Tengah` ↔ `SW-Lama` / `SW-Baru`):** jarak pusat-ke-pusat `66,5 m` + jalur plafon/belokan ≈ **`75 m`** per link (masih aman di bawah batas 100 m UTP Cat6).
* **Rata-rata jarak Switch Zona ↔ Ruang Kelas / Lab:** radius zona `~33,5 m` + jarak ke dalam ruangan dari lebar 50 m + naik-turun plafon ≈ **`35 m`** per tarikan kabel.
* **Slack / Cadangan:** ditambahkan **10%** untuk belokan, terminasi, dan perawatan.

#### A. UTP Cat6 — Backbone & Distribusi Antar-Lantai / Antar-Zona
| Segmen Koneksi | Jenis Kabel | Jumlah Link | Estimasi / Link | Subtotal |
| :--- | :--- | :---: | :---: | :---: |
| MLS Utama (Lt. 5) ↔ Router Lt. 5 | Straight-Through | 1 | 5 m | 5 m |
| MLS Utama (Lt. 5) ↔ Router Lt. 6 *(naik 1 lantai + slack)* | Straight-Through | 1 | 10 m | 10 m |
| MLS Utama (Lt. 5) ↔ Router Lt. 7 *(naik 2 lantai + slack)* | Straight-Through | 1 | 14 m | 14 m |
| MLS Utama (Lt. 5) ↔ Switch Ruang Server | Straight-Through | 1 | 15 m | 15 m |
| Router Lantai (`Gig0/2`) ↔ SW-Tengah *(3 lantai)* | Straight-Through | 3 | 5 m | 15 m |
| SW-Tengah ↔ SW-Lama & SW-Baru *(2 link × 3 lantai)* | Cross-Over | 6 | 75 m | 450 m |
| **Subtotal Backbone & Distribusi (tanpa cadangan)** | — | **13** | — | **509 m** |

#### B. UTP Cat6 — Akses Lokal
| Segmen Koneksi | Jenis Kabel | Jumlah Kabel | Estimasi / Kabel | Subtotal |
| :--- | :--- | :---: | :---: | :---: |
| SW-Lama Lt. 5 ↔ Switch Auditorium | Cross-Over | 1 | 25 m | 25 m |
| Switch Auditorium ↔ 5 PC Auditorium | Straight-Through | 5 | 15 m | 75 m |
| Switch Auditorium ↔ 6 Access Point Auditorium | Straight-Through | 6 | 30 m | 180 m |
| Switch Zona ↔ 46 Ruang Kelas *(1 PC Dosen + 1 AP = 2 kabel/kelas)* | Straight-Through | 92 | 35 m | 3.220 m |
| Switch Zona ↔ 20 Ruang Lab *(41 PC + 1 AP = 42 kabel/lab)* | Straight-Through | 840 | 35 m | 29.400 m |
| Switch Server ↔ 3 Server *(DNS, Web, Email)* | Straight-Through | 3 | 3 m | 9 m |
| **Subtotal Akses Lokal (tanpa cadangan)** | — | **947** | — | **32.909 m** |

#### Ringkasan Total Media
* **Total Kabel UTP Cat6 Murni:** **960 kabel** — **33.418 m** (509 m backbone/distribusi + 32.909 m akses lokal)
* **Total UTP Cat6 (+10% cadangan):** **~36.765 m** *(≈ 36,8 km / ≈ 121 box @ 305 m)*

> **Catatan Optimasi Ruang Lab:** Angka `29.400 m` pada Ruang Lab mengasumsikan seluruh 41 PC + 1 AP ditarik langsung ke Switch Zona. Jika tiap Ruang Lab diberi **1 switch lokal** di dalam ruangan (1 uplink `35 m` dari Switch Zona + 42 kabel pendek `@ 10 m` di dalam lab), kebutuhan kabel Lab turun drastis menjadi **9.100 m** (total UTP keseluruhan menjadi **~14.430 m** termasuk 10% cadangan, ≈ 48 box @ 305 m).

### Model Perangkat di Cisco Packet Tracer
| Peran | Model PT | Catatan |
| :--- | :--- | :--- |
| **Router Utama (Core)** | `3650-24PS` *(Multilayer Switch)* | Mendukung Layer 3 routing (`ip routing`), OSPF, dan port Gigabit RJ45 (`Gig1/0/2–5`) |
| **Router Lantai (Lt. 5, 6, 7)** | `2911` | 3 port Gigabit RJ45 bawaan; mendukung subinterface 802.1Q (Router-on-a-Stick), OSPF, dan DHCP Pool |
| **Switch Zona, Auditorium, & Server** | `2960-24TT` | 24 port FastEthernet + 2 port Gigabit RJ45; mendukung VLAN & Trunking 802.1Q |
| **Access Point** | `AP-PT` *(Access Point Layer 2)* | 1 SSID seragam + MAC Filter per AP; **jangan pakai Wireless Router** agar tidak double-NAT |
| **Server** | `Server-PT` × 3 | 1 DNS, 1 Web, 1 Email |
| **End Devices (Representatif)** | `PC-PT`, `Laptop-PT`, `Smartphone-PT` | Minimal 1 dari setiap jenis end device yang ada di ruangan tersebut (poin 14) |

---

## 8. Status Implementasi & Langkah Selanjutnya

- [x] Asumsi dimensi gedung ditetapkan (**200 m × 50 m**, tinggi antar lantai **4 m**) dan perkiraan panjang kabel UTP Cat6 sudah dihitung.
- [x] Desain **VLAN per ruangan/lantai** (`500–518`, `601–624`, `701–724`, `99`) disetujui.
- [x] Keputusan ukuran subnet ditetapkan: **`/25`** untuk seluruh Ruang Kelas & Lab, **`/21`** untuk Auditorium, **`/29`** untuk Ruang Server, dan **`/30`** untuk link point-to-point.
- [x] Media backbone (UTP Cat6), topologi trunk antar-zona via `SW-Tengah`, strategi wireless (1 SSID seragam + MAC Filter per AP), dan tabel alokasi VLSM (`10.0.0.0/21` s/d `10.0.41.16/30`) diselaraskan dengan `AOLCompNet.pkt`.
- [x] Implementasi topologi & konfigurasi utama di `AOLCompNet.pkt`.
- [x] Verifikasi & pengujian konektivitas end-to-end di Cisco Packet Tracer 9.0.1 selesai (OSPF FULL 4 router / 0 convergence gap, 100% wireless DHCP aktif termasuk perbaikan `HP-KLS503`/`HP-KLS513`/`HP-LAB706`, ping lintas 3 lantai 4/4, `nslookup binus.ac.id`/`mail.binus.ac.id`, Web HTTP/HTTPS `binus.ac.id`, dan Email `@binus.ac.id`).
