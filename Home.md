## MythosNote

MythosNote adalah platform pencatatan berbasis AI yang dirancang untuk interaksi dokumen dengan efisiensi tinggi, mengikuti arsitektur Retrieval-Augmented Generation (RAG) [PROJECT_CONTEXT.md#3-5](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/PROJECT_CONTEXT.md?plain=1#L3-L5) Pengguna mengatur informasi ke dalam workspace, mengunggah berbagai format dokumen, dan memanfaatkan Large Language Models (LLM) untuk menanyakan data mereka, membuat ringkasan, dan menghasilkan konten terstruktur seperti kuis atau peta pikiran [README.md#32-42](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/README.md?plain=1#L32-L42)

## Tujuan Inti

Platform ini berfungsi sebagai lingkungan "bergaya NotebookLM" di mana respons AI didasarkan pada konteks yang diunggah pengguna [PROJECT_CONTEXT.md#3-5](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/PROJECT_CONTEXT.md?plain=1#L3-L5) Dengan menggabungkan pencarian semantik dengan penyedia LLM modern, MythosNote memastikan bahwa interaksi tetap akurat dan relevan dengan dokumen spesifik di dalam workspace [README.md#48-52](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/README.md?plain=1#L48-L52)

## Pilar Arsitektur

MythosNote dibangun di atas tumpukan teknologi ter-kontainerisasi yang dirancang untuk pemrosesan asinkron dan integrasi AI modular [Architecture.md#28-57](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L28-L57)

-   Backend Django: Bertindak sebagai pengatur pusat, mengelola REST API, autentikasi pengguna, dan logika workspace [PROJECT_CONTEXT.md#17-21](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/PROJECT_CONTEXT.md?plain=1#L17-L21)
-   Persistensi Vektor (pgvector): Menggunakan PostgreSQL dengan ekstensi `pgvector` untuk menyimpan dan melakukan pencarian kesamaan kosinus (cosine similarity) pada potongan dokumen berukuran 800 token [README.md#48-52](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/README.md?plain=1#L48-L52) [PROJECT_CONTEXT.md#98-102](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/PROJECT_CONTEXT.md?plain=1#L98-L102)
-   Pemrosesan Asinkron (Redis/RQ): Mendelegasikan tugas berat seperti ekstraksi teks, pembuatan embedding, dan pembuatan konten AI yang kompleks ke worker latar belakang [Architecture.md#128-167](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L128-L167)
-   Lapisan Penyedia Multi-AI: Abstraksi modular yang mendukung berbagai penyedia LLM dan Embedding termasuk Gemini, DeepSeek, OpenRouter, dan Groq [README.md#40-42](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/README.md?plain=1#L40-L42) [apps/core/providers.py#62-64](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/core/providers.py?plain=1#L62-L64)

### Peta Komponen Sistem

Diagram berikut mengilustrasikan hubungan antara komponen sistem tingkat tinggi dan entitas kode yang sesuai.

Diagram: Pemetaan Sistem ke Entitas Kode
```mermaid
flowchart TD
    %% Subgraph untuk Natural Language Space
    subgraph NLS ["Natural Language Space"]
        style NLS fill:#1a1a1a,stroke:#333,stroke-width:1px,color:#fff
        UI["User Interface"]
        Doc["Documents"]
        CS["Chat Sessions"]
    end

    %% Subgraph untuk Code Entity Space (System)
    subgraph CES ["Code Entity Space (System)"]
        style CES fill:#141414,stroke:#333,stroke-width:1px,color:#fff
        
        WM["Workspace Model<br>(apps/workspaces/models.py)"]
        
        SM["Source Model<br>(apps/sources/models.py)"]
        PST["process_source Task<br>(apps/sources/tasks.py)"]
        SCM["SourceChunk Model<br>(apps/sources/models.py)"]
        PV["pgvector VectorField"]
        
        BCP["BaseChatProvider<br>(apps/core/providers.py)"]
        
        %% Alur internal di dalam Code Entity Space
        SM --> PST
        PST --> SCM
        SCM --> PV
    end

    %% Alur hubungan antar space
    UI --> WM
    Doc --> SM
    CS --> BCP

    %% Styling Kustom agar mirip dengan gambar asli
    classDef default fill:#222,stroke:#444,stroke-width:1px,color:#fff;
```

Sources: [PROJECT_CONTEXT.md#83-102](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/PROJECT_CONTEXT.md?plain=1#L83-L102) [apps/core/providers.py#62-64](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/core/providers.py?plain=1#L62-L64) [apps/sources/tasks.py#173](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/sources/tasks.py?plain=1#L173)

## Alur Kerja Teknis

Platform beroperasi melalui alur ingesti dan pengambilan data yang jelas:

1.  Ingesti: Berkas (PDF, DOCX, TXT, MD) diunggah melalui `SourceUploadView` [apps/sources/views.py#91-118](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/sources/views.py?plain=1#L91-L118) divalidasi berdasarkan magic bytes [apps/sources/views.py#42-54](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/sources/views.py?plain=1#L42-L54) dan dimasukkan ke dalam antrean untuk pemrosesan latar belakang.
2.  Pemrosesan: Tugas `process_source` mengekstrak teks, membaginya menjadi potongan-potongan (chunks) yang tumpang tindih, menghasilkan embedding, dan menyimpannya ke database [Architecture.md#130-167](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L130-L167)
3.  Pengambilan (RAG): Saat pengguna melakukan chat, sistem melakukan embedding pada kueri, melakukan pencarian vektor melalui `pgvector`, dan menyusun prompt yang berisi potongan teks paling relevan [Architecture.md#171-201](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L171-L201)

Diagram: Alur Data dan Logika RAG

```mermaid
sequenceDiagram
    autonumber
    actor Frontend as Frontend Chat<br>(static/js/workspace/chat.js)
    participant ChatView as ChatView<br>(apps/chat/views.py)
    participant DB as PostgreSQL<br>(pgvector)
    participant AI as AIProvider<br>(apps/core/providers.py)

    Frontend->>ChatView: POST /api/chat/
    ChatView->>AI: embed_query(user_text)
    AI-->>ChatView: vektor
    ChatView->>DB: Pencarian Kesamaan Kosinus (SourceChunk)
    DB-->>ChatView: Potongan Konteks Top-K
    ChatView->>AI: chat(konteks + riwayat + kueri)
    AI-->>ChatView: Respons LLM
    ChatView-->>Frontend: Hasil JSON
```

Sources: [Architecture.md#171-201](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L171-L201) [apps/chat/views.py#51-64](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/chat/views.py?plain=1#L51-L64) [apps/core/providers.py#62-64](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/apps/core/providers.py?plain=1#L62-L64)

## Peta Proyek

Untuk dokumentasi teknis mendalam tentang subsistem tertentu, silakan merujuk ke halaman berikut:

| Bagian | Judul | Deskripsi |
| --- | --- | --- |
| 1.1 | Panduan Memulai & Pengembangan Lokal | Panduan pengaturan, prasyarat, dan instruksi Docker Compose. |
| 1.2 | Struktur Proyek & Peta Modul | Penjelasan mendalam tentang tata letak direktori dan tanggung jawab aplikasi. |
| 2.0 | Arsitektur Inti | Eksplorasi mendetail tentang backend, antrean tugas, dan abstraksi AI. |
| 3.0 | Ingesti Dokumen | Siklus hidup dokumen dari pengunggahan hingga vektorisasi. |
| 4.0 | Sistem Chat RAG | Detail implementasi mesin chat yang sadar konteks. |
| 5.0 | Generasi Konten AI | Pekerjaan latar belakang untuk ringkasan, kuis, dan peta pikiran. |
| 7.0 | Akun & Kuota | Manajemen pengguna dan penegakan batas penggunaan harian. |
| 10.0 | Keamanan | Langkah-langkah pengerasan sistem dan mitigasi XSS. |

Sources: [README.md#20-29](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/README.md?plain=1#L20-L29) [Architecture.md#9-21](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/Architecture.md?plain=1#L9-L21) [CHANGELOG.md#8-17](https://github.com/IbnuSabilGitHub/MythosNote/blob/d9564b49/CHANGELOG.md?plain=1#L8-L17)