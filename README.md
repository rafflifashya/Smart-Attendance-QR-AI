# Smart Attendance System with QR Code & AI Insights

[cite_start]Sistem presensi digital berbasis **FastAPI** yang mengintegrasikan autentikasi **JWT (JSON Web Token)** untuk validasi kehadiran mahasiswa secara real-time dan analisis pola kehadiran menggunakan **AI Insights**[cite: 3, 4].

## Deskripsi Proyek
Proyek ini dikembangkan untuk memenuhi tugas UAS mata kuliah Pemrograman Berorientasi Objek. [cite_start]Sistem ini memungkinkan dosen men-generate QR Code dinamis yang harus di-scan oleh mahasiswa dengan validasi waktu, lokasi, dan status pendaftaran mata kuliah[cite: 3].

## Fitur Utama
* [cite_start]**QR Generation Service (30%)**: Dosen men-generate QR dengan token unik per sesi (prevent replay attack) yang valid selama 15 menit[cite: 9, 10, 11].
* [cite_start]**Attendance Recording (30%)**: Validasi otomatis terhadap jadwal kuliah, enrollment mahasiswa, dan window waktu (Hadir/Terlambat)[cite: 12, 13, 14, 15, 16, 17].
* [cite_start]**Attendance Report (20%)**: Laporan persentase kehadiran per MK dan identifikasi mahasiswa dengan kehadiran <75%[cite: 18, 19, 20].
* [cite_start]**AI Attendance Insights (15%)**: Deteksi pola perilaku (pattern detection) dan peringatan dini (early warning) bagi mahasiswa berisiko[cite: 21, 22, 23].
* [cite_start]**Security (5%)**: Implementasi masa berlaku QR (expiration) dan rate limiting[cite: 24, 25, 27].

## Tech Stack
* **Backend**: FastAPI (Python)
* **Security**: PyJWT (JSON Web Token)
* **QR Lib**: qrcode[pil]
* **Validation**: Pydantic

## Alur Sistem (UML Sequence Diagram)


```mermaid
sequenceDiagram
    participant D as Dosen
    participant S as Sistem (FastAPI)
    participant M as Mahasiswa
    
    D->>S: Generate QR (Schedule ID)
    S-->>D: QR Image (JWT Token)
    M->>S: Scan QR (Token + NIM)
    S->>S: Validasi JWT & Enrollment
    S-->>M: Status (Hadir/Terlambat)
    S->>S: AI Analysis (Pattern Detection)
