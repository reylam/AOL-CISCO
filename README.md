# AOL-CISCO 

Perancangan dan simulasi jaringan komputer 3 lantai **BINUS University Kampus Anggrek (Lantai 5, 6, dan 7)** untuk proyek AOL Computer Network (`CPEN6247001`) menggunakan Cisco Packet Tracer 9.0.1.

## Isi Repositori

* `AOLCompNet.pkt` — Topologi simulasi 71 ruangan sesuai denah resmi yang telah disederhanakan sesuai review dosen: **tanpa VLAN**, **tanpa trunking** (3 switch tiap lantai langsung ke router lantai), **Core Router `2911`** (tanpa MLS), **13 subnet VLSM per zona** (`10.0.0.0/20`–`10.0.61.144/30`), OSPF Area 0, DHCP wireless per zona, DNS (`10.0.61.130`), Web `binus.ac.id` & `binusmaya.binus.ac.id` (`10.0.61.131`), dan Email `@binus.ac.id` (`10.0.61.132`).
* `docs/PROJECT_DECISIONS.md` — Dokumentasi desain arsitektur, media UTP Cat6, perhitungan panjang kabel, dan tabel VLSM lengkap.
* `denah/` — Denah referensi Lantai 5, 6, dan 7 BINUS Kampus Anggrek.
* `screenshots/` — Bukti pengujian topologi, DHCP wireless, ping lintas lantai, DNS `nslookup`, dan Web Browser `http://binus.ac.id`.
* `docs/soalAOL.docx` & `docs/DENAH-KAMPUS-BINUS.docx` — Dokumen referensi rubrik dan link denah kampus.
