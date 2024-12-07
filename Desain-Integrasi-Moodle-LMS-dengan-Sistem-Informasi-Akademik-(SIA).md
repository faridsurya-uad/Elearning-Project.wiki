# Desain Integrasi Moodle LMS dengan Sistem Informasi Akademik (SIA)

*Written by Farid Suryanto*
farid.suryanto@is.uad.ac.id

### BridgingApp

BridgingApp adalah aplikasi yang dibuat memanfaatkan API Moodle untuk memudahkan dosen mengelola nilai di Moodle. Aplikasi ini memungkinkan untuk dikembangkan sedemikian rupa untuk menyerderhanakan kompleksitas Moodle.
<div style="page-break-before:always"></div>

### Menghubungkan Moodle dan SIA

```mermaid
sequenceDiagram
	Teacher ->> SIA: Login, copy integration code
	Teacher ->> BridgingApp: Login
	BridgingApp ->> SIA: Send integration code and Moodle userid
    SIA ->> SIA: Pairing Moodle userid & SIAid
    SIA -->> BridgingApp: Send authentication token
    BridgingApp ->> BridgingApp: Save auth token 
    
```

**Point penting:**
1. SIA generate kode integrasi untuk dosen. Kode tersebut digunakan untuk melakukan pairing antara id pengguna Moodle dengan id SIA.
2. Melalui BridgingApp, dosen melakukan integrasi dengan memasukkan kode integrasi. Proses ini akan mengirimkan data userid dosen di Moodle ke SIA. Kode integrasi memungkinan SIA melakukan pairing userid Moodle dengan id SIA.
3. Jika SIA sukses melakukan pairing, SIA generate token yang dikirimkan kembali ke BridgingApp. Token digunakan untuk authentication BridgingApp dengan SIA. Token dapat diperbarui saat dosen login ke BridgingApp.

<div style="page-break-before:always"></div>

### Menghubungkan kelas SIA dan Moodle

```mermaid
sequenceDiagram
	Teacher ->> BridgingApp: Login
    Teacher ->> BridgingApp: Open courses
    BridgingApp ->> SIA: Request SIA courses
    SIA -->> BridgingApp: Send SIA courses
    Teacher ->> BridgingApp: Pair Moodle course with SIA courses
    BridgingApp ->> SIA: Send pairing data
    SIA ->> SIA: Save pairing data
    
```
**Poin penting:**
1. SIA menyediakan endpoint untuk memberikan data kelas yang dimiliki oleh dosen di SIA kepada BridgingApp berdasarkan userid Moodle.
2. Dosen melakukan pairing kelas-kelas di SIA dengan kursus di Moodle. Satu kursus Moodle dapat digunakan di beberapa kelas SIA.
3. BridgingApp mengirimkan data pairing ke SIA untuk disimpan.
4. Pada request berikutnya, BridgingApp akan memperoleh daftar kelas SIA yang sudah pairing dengan course Moodle jika melakukan request (point 1).

<div style="page-break-before:always"></div>

### Menghubungkan Evaluasi OBE SIA dengan Kategori Nilai Moodle

```mermaid
sequenceDiagram
	Teacher ->> BridgingApp: Login
    BridgingApp -->> Teacher: Display menu
    Teacher ->> BridgingApp: Open course page
    BridgingApp -->> Teacher: Display course page
    Teacher ->> BridgingApp: Open course grade categories
    BridgingApp ->> SIA: Request OBE evaluation data
    SIA -->> BridgingApp: Send OBE evaluation data
    Teacher ->> BridgingApp: Pairing Moodle grade catogy and OBE category
    BridgingApp ->> SIA: Send pairing data
    SIA ->> SIA: Save pairing
    SIA --> BridgingApp: Send confirmation
```

Poin penting:
1. Dosen harus membuat kategori nilai di Moodle untuk dapat melukan sinkronisasi nilai.
2. SIA menyediakan endpoint untuk memberikan data kategori nilai pada sistem evaluasi OBE. Data tersebut berisi daftar sub-cpmk dan daftar penilaian sebuah kelas di SIA.
3. BridgingApp mengirimkan request berisi course id untuk memperoleh daftar sub-cpmk.
4. Dosen melakukan pairing kategori nilai Moodle dengan sub-cpmk SIA.
5. BridgingApp mengirimkan data pairing ke SIA. SIA menyimpan data pairing.

<div style="page-break-before:always"></div>

### Sinkronisasi Nilai Elarning dengan Evaluasi OBE SIA

```mermaid
sequenceDiagram
	Teacher ->> BridgingApp: Login, open grading page
	BridgingApp ->> SIA: Request SIA classes related with Moodle course
	SIA -->> BridgingApp: Send classes data
	Teacher ->> BridgingApp: Choose SIA class
	BridgingApp ->> SIA: Request students by classid
	SIA -->> BridgingApp: Send students data
	Teacher ->> BridgingApp: Review data
    Teacher->> BridgingApp: Click synchronization button
    BridgingApp ->> SIA: Send grading data
    SIA->> SIA: Save grading data
    SIA -->> BridgingApp: Send confirmation
```

**Poin penting:**
1. BridgingApp mengirimkan courseid ke SIA untuk memperoleh daftar kelas di SIA yang terhubung dengan sebuah course di Moodle.
2. Dosen memilih sebuah kelas yang akan disinkronisasi.
3. BridgingApp meminta daftar mahasiswa berdasarkan id kelas.
4. SIA memberikan daftar mahasiswa. Identifikasi mahasiswa menggunakan email. BridgingApp akan mengindentifikasi data nilai di Moodle yang bersesuaian dengan data mahasiswa yang diberikan SIA.
5. Dosen melakukan review terhadap nilai yang akan dikirim ke SIA.
6. Dosen melakukan sinkronisasi. Proses ini akan menyimpan nilai Moodle ke evaluasi OBE di SIA.

