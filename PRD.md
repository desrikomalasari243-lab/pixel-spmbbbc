# PRODUCT REQUIREMENT DOCUMENT (PRD)
## Sistem Penerimaan Murid Baru (SPMB) - SMK Budi Bakti Ciwidey

---

## 1. Kontrol Dokumen (Document Control)
*   **Nama Produk:** Aplikasi Web SPMB SMK Budi Bakti Ciwidey
*   **Versi:** 1.0.0
*   **Tanggal Rilis:** 25 Mei 2026
*   **Status:** Selesai (Sisi Klien)
*   **Developer:** Desi Komala Sari

---

## 2. Ringkasan Eksekutif & Tujuan (Executive Summary)
### 2.1 Latar Belakang
Menyediakan portal informasi pendaftaran digital yang interaktif untuk calon siswa/siswi baru dan orang tua murid agar proses pra-pendaftaran di SMK Budi Bakti Ciwidey menjadi lebih transparan, modern, dan efisien.

### 2.2 Tujuan Utama (Core Objectives)
*   Membangun platform informasi satu pintu yang memuat profil jurusan, keunggulan sekolah, dan validasi data statistik.
*   Menyediakan navigasi intuitif serta komponen pendaftaran yang ramah pengguna.
*   Mengoptimalkan kecepatan muat halaman (*fast loading*) di bawah 3 detik agar nyaman diakses dari jaringan seluler daerah Ciwidey dan sekitarnya.

---

## 3. Ruang Lingkup Fitur & Antarmuka (Product Scope)

### 3.1 Komponen Navigasi (Header)
*   **Elemen:** Logo teks "SPMB", tautan menu (Beranda, Informasi, Jalur Pendaftaran, FAQ).
*   **Aksi Utama:** Tombol penentu tindakan (Call to Action) berwarna biru kontras bertuliskan **"Daftar/Masuk"**.

### 3.2 Komponen Informasi Utama (Hero & Jurusan)
*   **Identitas Instansi:** Judul utama "Sistem Penerimaan Murid Baru SMK Budi Bakti Ciwidey (SPMB)" lengkap dengan logo resmi sekolah.
*   **Katalog Kompetensi Keahlian:** Menampilkan 3 kartu informasi jurusan utama (dilengkapi tombol selengkapnya):
    1.  *Pemasaran Broadcasting & Perfilman* (Fokus: produksi media & berpilman).
    2.  *Rekayasa Perangkat Lunak* (Fokus: pengembangan aplikasi & sistem).
    3.  *Desain Komunikasi Visual* (Fokus: kreativitas & desain grafis).

### 3.3 Komponen Edukasi & Reputasi (Mengapa Bergabung & Statistik)
*   **Keunggulan Sekolah:** 3 pilar utama (Pendidikan Berkualitas, Fasilitas Lengkap, Pengembangan Diri).
*   **Validasi Data (Statistik Tahun Ini):** Menampilkan metrik pencapaian sekolah berupa:
    *   Jumlah Pendaftar: 300+
    *   Jumlah Diterima: 300+
    *   Tingkat Penerimaan: 95%
    *   Sekolah Mitra: 60%
*   **Testimoni & Penutup:** Bagian pembuktian sosial dari pengguna lama serta tombol penutup **"Daftar Sekarang"**.

---

## 4. Kebutuhan Non-Fungsional (Non-Functional Requirements)
*   **Arsitektur Gaya (Styling):** Menggunakan utilitas kelas dari *Tailwind CSS* untuk fleksibilitas tata letak (grid dan flexbox) tanpa membebani ukuran file CSS.
*   **Responsivitas Perangkat:** Antarmuka harus lolos uji responsif menggunakan skema *mobile-first design* agar tampilan otomatis rapi saat dibuka melalui smartphone.
*   **Tipografi:** Memakai rumpun font Sans-serif (Poppins) untuk mempertahankan kesan modern dan profesional yang konsisten.
*
