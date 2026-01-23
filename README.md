# NIST CSF risk assessment for a commercial bank

## 📌 Table of contents

1. [Project overview](#overview)
2. [Context and environment](#context)
3. [Risk register](#register)
4. [Risk evaluation](#matrix)
5. [Insights and lessons learned](#insight)

---

## 🧠 Project overview <a name="overview">

Studi kasus ini saya buat sebagai latihan cybersecurity dengan fokus ke proses risk assessment di lingkungan perbankan. Skenario menggambarkan kondisi operasional bank saat tim keamanan perlu memahami ancaman ke aset utama, terutama dana dan data, sebelum menentukan prioritas pengamanan yang masuk akal.

Latihan ini mengacu ke materi Google Cybersecurity Professional Certificate, khususnya course Assets, Threats, and Vulnerabilities. Pembahasan dimulai dengan mengidentifikasi aset kritikal, memetakan potensi threat dan vulnerability, lalu menilai tingkat risiko berdasarkan likelihood dan severity. Hasil penilaian dipakai sebagai dasar pengambilan keputusan keamanan yang lebih terarah dan realistis sesuai konteks bisnis.

---

## 🏢 Context and environment <a name="context">

Saya terlibat dalam tim keamanan siber di sebuah bank komersial yang sedang menjalankan penilaian risiko. Bank beroperasi di wilayah pesisir dengan tingkat kriminalitas yang relatif rendah. Aktivitas bisnis tetap cukup kompleks. Data dan sistem diakses oleh sekitar 100 karyawan on site dan 20 karyawan remote. Pola kerja ini membuat permukaan serangan jadi lebih luas, terutama lewat akses jarak jauh dan potensi human error.

Bank melayani sekitar 2.000 rekening individu dan 200 rekening bisnis. Layanan keuangan dipromosikan melalui tim olahraga profesional dan jaringan bisnis lokal. Tingkat eksposur publik cukup tinggi. Reputasi menjadi hal krusial dalam operasional sehari-hari. Bank juga berada di bawah regulasi keuangan yang ketat. Pengelolaan dana, perlindungan data, dan ketersediaan kas harian harus sesuai standar Federal Reserve. Setiap gangguan keamanan bisa langsung berdampak ke operasional dan kepatuhan hukum.

Aset utama yang jadi fokus dalam penilaian risiko ini ada dua, yaitu meliputi:

#### Funds

Dana menjadi aset paling kritis dalam operasional bank, baik berupa kas fisik maupun transaksi digital. Gangguan pada dana bisa langsung memengaruhi layanan nasabah, kepatuhan regulasi, dan kestabilan operasional harian.

#### Financial data

Data keuangan mencakup informasi nasabah, riwayat transaksi, dan database internal. Akses tidak sah atau perlindungan yang lemah berisiko memicu kebocoran data, penyalahgunaan dana, dan turunnya reputasi bank.

Kedua aset ini diprioritaskan karena saling bergantung dan berdampak langsung pada kepercayaan nasabah serta keberlangsungan bisnis bank.

---

## ⚠️ Risk register <a name="identification">

Penilaian risiko dilakukan untuk melihat seberapa rentan aset penting bank terhadap ancaman yang mungkin muncul. Kemungkinan (likelihood) menunjukkan seberapa besar peluang suatu risiko terjadi dalam operasi sehari-hari. Dampak (severity) menunjukkan seberapa besar kerugian finansial, reputasi, atau gangguan operasional jika risiko itu benar-benar terjadi. Prioritas (priority) dihitung dengan mengalikan likelihood dan severity supaya tim keamanan bisa fokus menanganinya mulai dari risiko paling kritikal.

| Aset  | Risiko                    | Deskripsi                                                                                                                                              | Kemungkinan | Dampak | Prioritas |
| ----- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------- | ------ | --------- |
| Funds | Business email compromise | Karyawan tertipu email palsu dan membocorkan informasi rahasia atau kredensial. Risiko ini bisa menyebabkan hilangnya dana dan eksposur data internal. | 3           | 3      | 9         |
| Funds | Compromised user database | Data nasabah disimpan dengan enkripsi lemah atau konfigurasi tidak aman sehingga pihak tak berwenang bisa mengakses.                                   | 2           | 3      | 6         |
| Funds | Financial records leak    | Server backup data keuangan bisa diakses publik karena konfigurasi salah atau kontrol akses kurang, menimbulkan risiko reputasi dan denda regulasi.    | 1           | 2      | 2         |
| Funds | Theft                     | Brankas atau tempat penyimpanan fisik dana tidak terkunci dengan baik, memungkinkan pencurian internal atau eksternal.                                 | 2           | 2      | 4         |
| Funds | Supply chain disruption   | Keterlambatan pengiriman uang tunai atau dokumen penting akibat bencana atau masalah logistik bisa mengganggu operasional harian.                      | 1           | 3      | 3         |

**Notes**

Risiko seperti pembobolan email bisnis dan basis data pengguna biasanya muncul karena human error atau konfigurasi sistem yang kurang tepat. Kebocoran catatan keuangan bisa terjadi kalau backup database tidak dijaga atau diisolasi dengan benar. Pencurian fisik tetap menjadi ancaman meskipun lingkungan cukup aman. Gangguan rantai pasok sering dipicu faktor alam, misalnya badai.

---

## 📊 Risk mtrix <a name="matrix">

Matriks risiko ini dibuat untuk memvisualisasikan prioritas risiko dari Risk Register. Skor dihitung dengan mengalikan kemungkinan terjadinya risiko (likelihood) dan tingkat keparahannya (severity). Cara ini membantu pembaca cepat melihat risiko mana yang paling butuh perhatian tanpa harus membaca seluruh tabel.

| Tingkat kemungkinan                     | Rendah 1 | Sedang 2 | Tinggi 3 |
| --------------------------------------- | -------- | -------- | -------- |
| Pasti 3                                 | 3        | 6        | 9        |
| Kemungkinan 2                           | 2        | 4        | 6        |
| Jarang 1                                | 1        | 2        | 3        |

Interpretasi:
- Skor rendah (1–2) menunjukkan risiko minor yang cukup dipantau secara rutin
- Skor sedang (3–6) menunjukkan risiko yang perlu diperhatikan dan dikendalikan supaya tidak meningkat
- Skor tinggi (9) menandakan risiko kritis yang harus ditangani segera untuk mengurangi potensi kerugian

---

## 💡 Insights and lessons learned <a name="insight">

Latihan penilaian risiko ini membuat saya sadar pentingnya memahami konteks operasional sebelum menilai risiko. Lingkungan bank, jumlah karyawan, lokasi cabang, dan regulasi keuangan langsung memengaruhi seberapa besar kemungkinan dan dampak risiko terhadap aset utama, yaitu dana dan data keuangan. Risiko seperti pembobolan email bisnis atau basis data pengguna yang lemah bisa berakibat serius kalau tidak diprioritaskan dengan tepat.

Pengalaman ini juga menegaskan pentingnya pakai risk register untuk mencatat risiko secara sistematis dan risk matrix untuk melihat prioritas dengan cepat. Penilaian risiko bukan cuma soal angka, interpretasi konteks menentukan keputusan keamanan yang efektif. Fokus pada aset kritis seperti dana dan data keuangan penting karena kerugiannya bisa besar. Risiko yang sering terjadi belum tentu berdampak besar, jadi perlu membedakan risiko tinggi dan moderat.

Risiko dengan skor tinggi harus jadi fokus tim keamanan untuk mitigasi cepat, sementara risiko rendah tetap dipantau. Risiko terkait kepatuhan bisa menimbulkan denda dan merusak reputasi, bukan cuma kerugian finansial langsung. Dokumentasi yang jelas mempermudah komunikasi, audit, dan perencanaan mitigasi. Latihan ini membuat pemahaman saya soal NIST CSF risk assessment makin kuat, mulai dari identifikasi aset dan risiko, menilai kemungkinan dan keparahan, sampai menetapkan prioritas mitigasi. Intinya, strategi keamanan yang efektif harus kontekstual, terukur, dan terdokumentasi dengan baik.
