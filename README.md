# Lean Pi Workflow

Satu script untuk menyiapkan workflow AI coding di sebuah project. Agent utama
(misalnya agent di T3 Code) fokus berdiskusi, merancang, dan mengambil keputusan.
Pengerjaan teknisnya didelegasikan ke child task [Pi](https://pi.dev) lewat
T3 Code `delegate_task`.

## Cara kerja

```mermaid
flowchart TD
    U([Kamu]) <-->|diskusi dan approval| O[Agent utama<br/>desain, planning, keputusan]
    O -->|brief + skill pilihan| W[Worker<br/>DeepSeek V4.1 Flash]
    O -->|diff + spec| R[Reviewer, read-only<br/>Kimi K3.2 Flash]
    W -->|hasil, bukti, blocker| O
    R -->|temuan| O
    W --> C[(Kode, test, git)]
```

Setiap tugas memakai child task Pi baru lewat T3 Code `delegate_task` dengan
provider `pi`. Sebelum delegasi pertama, agent utama memanggil
`orchestrator_capabilities` untuk resolve ID model dan effort. Agent utama tidak
pernah memanggil Pi CLI langsung atau memakai native subagent sebagai pengganti.
Worker dan Reviewer tidak boleh membuat agent lain.

## Prasyarat

- Node.js 18+ dan `npx`
- Git
- Pi CLI (`pi`), dengan akses ke DeepSeek V4.1 Flash 1214 dan Kimi K3.2 Flash
- T3 Code untuk menjalankan agent utama, dengan provider instance `pi` aktif dan
tool `orchestrator_capabilities` serta `delegate_task`
- `gh` atau `glab` yang sudah login, hanya jika memakai issue tracker GitHub atau GitLab

Installer memakai Pi CLI untuk cek versi dan katalog model (`pi --list-models`).
Saat workflow berjalan, agent utama butuh T3 Code untuk mendelegasikan tugas.
Model terverifikasi di provider `pi`: Worker
`openrouter/deepseek/deepseek-v4.1-flash-1214`, Reviewer
`openrouter/moonshotai/kimi-k3.2-flash`. Cek ulang di katalog
`orchestrator_capabilities` sebelum delegasi.

## Instalasi

Jalankan dari root project yang ingin disiapkan:

```bash
bash /path/to/install-workflow.sh
```

Setelah selesai:

1. Tinjau `git status`, lalu commit hasilnya. Workflow butuh minimal satu commit.
2. Buka sesi agent baru di project itu.
3. Mulai dengan `/grill-with-docs`.

### Opsi

| Perintah | Fungsi |
| --- | --- |
| `--tracker github\|gitlab\|local` | Pilih issue tracker tanpa ditanya |
| `--dry-run` | Tampilkan rencana tanpa menulis file |
| `--check` | Cek kondisi project, exit code 2 jika ada yang perlu diubah |
| `--rollback ID` | Batalkan aturan dan patch dari satu instalasi |
| `--help` | Tampilkan bantuan |

## Yang dipasang

| Tahap | Hasil |
| --- | --- |
| 1. Git | `git init`, jika folder belum menjadi repo |
| 2. Skill | 37 skill di `.claude/skills` dan `.agents/skills` |
| 3. Konfigurasi | `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, dan `docs/agents/domain.md` |
| 4. Aturan | `AGENTS.md`, `CLAUDE.md`, `docs/workflow/`, dan patch pada 3 skill |

Semua aturan ada di `AGENTS.md`. `CLAUDE.md` cukup berisi `@AGENTS.md`, sehingga
Claude Code, Codex, dan Pi di dalam T3 Code memakai aturan yang sama. Jika kamu
sudah punya `CLAUDE.md`, isinya dipertahankan dan baris `@AGENTS.md` ditambahkan
di atasnya.

Script aman dijalankan ulang. Skill dan konfigurasi yang sudah ada tidak ditimpa.
Aturan lama yang terpasang (blok `lean-pi:v1` di `AGENTS.md` dan docs workflow,
serta patch skill `lean-pi:patched-v1`) dimigrasikan otomatis jika belum diedit
manual; jika sudah diedit manual, installer berhenti dan meminta tinjau manual.
Script tidak melakukan commit, push, atau memanggil model.

### Sumber skill

| Sumber | Jumlah | Kegunaan |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 13 | Spec, tiket, implementasi, TDD, review, triage, diagnosa bug, PR |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 17 | Desain UI dan animasi |
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 7 | Mencegah UI dan copy yang generik |

## Alur penggunaan

```mermaid
flowchart TD
    A["/grill-with-docs<br/>pertajam ide"] --> B["/to-spec<br/>draft spec"]
    B --> C{Spec disetujui?}
    C -->|revisi| B
    C -->|ya| D["/to-tickets<br/>pecah jadi tiket"]
    D --> E{Tiket disetujui?}
    E -->|revisi| D
    E -->|ya| F["/implement-spec<br/>Worker mengerjakan tiket"]
    F --> G[Review: standar kode dan spec]
    G -->|ada temuan| H[Fixer memperbaiki]
    H -->|ronde masih ada| G
    H -->|ronde habis| I[Verifikasi akhir]
    G -->|bersih| I
    I --> J([Laporan ke kamu])
```

Agent berhenti di setiap langkah sampai kamu memintanya lanjut.

### Jumlah ronde review

| Perubahan | Ronde |
| --- | --- |
| Trivial, misalnya typo | 0 |
| Simple | 1 |
| Standard dan Complex | 2 |
| Ada temuan Critical | Maksimal 3 |

### Skill untuk Worker

Worker hanya menerima skill yang dipilihkan agent utama. Skill diteruskan
sebagai path absolut `SKILL.md` di brief, tanpa flag skill Pi CLI:

| Tiket | Skill |
| --- | --- |
| UI | `antislop`, `antislop-ui`, `emil-design-eng` |
| Mobile web | Skill UI + `antislop-layoutmobile` |
| Copy | `antislop`, `antislop-copywriting` |

`tdd` ditambahkan jika diperlukan. Sebelum tiket UI atau copy pertama, agent akan
menanyakan mode antislop (During atau After) dan arah desainnya.

## Rollback

Script mencetak perintah rollback setiap kali menulis aturan:

```bash
bash /path/to/install-workflow.sh --rollback ID
```

Rollback hanya mencakup tahap 4. Skill dan `docs/agents` tetap ada. Jika file
sudah diedit setelah instalasi, rollback dibatalkan agar edit itu tidak hilang.
Backup disimpan di `.git/lean-pi-backups`.

## Batasan

- **Aturan berupa instruksi, bukan pengaman teknis.** Approval dan larangan push
  bergantung pada kepatuhan agent.
- **Butuh T3 Code dengan provider `pi` aktif.** Tanpa tool `delegate_task` dan
  `orchestrator_capabilities`, workflow tidak bisa mendelegasikan tugas. Jangan
  fallback ke Pi CLI langsung atau native subagent.
- **Kode dikirim ke provider model** yang dipakai Pi. Pertimbangkan ini untuk repo
  yang bersifat rahasia.
- **Baru diuji di macOS.** Alur dengan GitHub atau GitLab belum diuji sampai selesai.

## Memperbarui skill

Versi skill dikunci di bagian atas script:

| Variabel | Sumber |
| --- | --- |
| `SKILLS_REF` | mattpocock/skills |
| `EMIL_REF` | emilkowalski/skills |
| `SLOP_REF` | miqdadbadjuber/anti-slop |

Jika mengubah `SKILLS_REF`, sesuaikan juga `upstreamHashes`. Installer akan
berhenti jika isi skill tidak cocok dengan patch.

Versi baru hanya dipasang di project yang belum memiliki skill tersebut.
