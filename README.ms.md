<p align="center"><img src="media/ratchet-logo.svg" width="112" height="112" alt="Logo Ratchet"></p>

<h1 align="center">Ratchet: SKILL.md dan panduan juri</h1>

<p align="center"><b>Piawai kod yang hanya boleh menjadi lebih baik: fail yang dibekukan boleh mengecil, tidak boleh membesar</b><br>
<a href="https://youtu.be/MILi6MVjnjY">▶︎ Video demo, 178 s</a> · <a href="JUDGES.md">Panduan juri (Inggeris)</a> · <a href="SKILL.md">SKILL.md</a> · <a href="README.md">English</a><br>
Dibina di Malaysia oleh <a href="https://aimanmalib.com">Aiman Malib</a> · <a href="https://sasateguh.com">Sasa Teguh</a></p>

Ratchet ialah semakan gabung (merge check) Bitbucket Cloud yang dibina atas Atlassian Forge, disertakan dalam
**Codegeist 2026: Build with context. Ship with confidence.** Fail yang sudah terlalu besar dibekukan. Fail yang dibekukan boleh mengecil, tetapi
tidak boleh membesar.

Cuba merge check ini dalam pelayar, tanpa memasang apa-apa: https://ratchet.sasateguh.com. Video demo (2:58): https://youtu.be/MILi6MVjnjY.

Repo ini memuat bahagian terbuka penyertaan. Pautan pemasangan ada dalam borang penyertaan; kod sumber app kekal dalam repo
berasingan yang tertutup.

| Fail | Isi |
|---|---|
| [`SKILL.md`](SKILL.md) | Fail skil untuk ejen pihak ketiga (Claude Code atau klien MCP lain) yang memanggil alat MCP Ratchet: alat mana untuk soalan mana, dan maksud setiap jawapan. |
| [`JUDGES.md`](JUDGES.md) | Panduan ujian: setiap langkah, berapa lama, dan apa dibuat jika ada yang tidak kena. |
| [`LICENSE`](LICENSE) | Lesen Apache 2.0. |
| `media/` | Logo dan tiga tangkapan skrin app production pada repo demo sintetik. |

## Kenapa ia wujud

Ejen pengekodan pantas, dan ia memilih jalan pendek. Fail membesar sedikit pada setiap gabungan. Tiada siapa memutuskan fail itu
patut 1,500 baris; ia sampai ke situ sendiri. Semakan kod membaca diff, bukan fail. Diff 66 baris nampak elok, sedangkan fail
tempat ia mendarat itulah masalahnya.

Saya menyemak sampel rawak 1,000 pull request oleh ejen pengekod yang digabung di GitHub awam pada November 2026. 232 daripadanya menambah baris pada fail sumber yang sudah melebihi 800 baris. Dalam 200 daripada 232 itu, tiada seorang pun meninggalkan komen.

## Apa Ratchet buat

Ratchet mengukur fail yang sudah terlalu besar dan membekukannya dalam `.ratchet/baseline.json`. Selepas itu setiap pull request
disemak dengan lima peraturan: had saiz (800 baris lalai, 1,200 untuk ujian, 1,500 untuk dokumen), baseline beku, rekod keputusan
untuk laluan berisiko (isu Jira berlabel `decision` atau fail baharu di bawah `docs/decisions/`), mengunci kemajuan bila fail
mengecil, dan bilangan komen penindas (`eslint-disable`, `@ts-ignore`, `noqa`) yang tidak boleh naik tanpa rekod keputusan.
Fail beku boleh membesar hanya bila rekod keputusan mengandungi baris seperti
`Ratchet: allow src/billing/invoice-service.ts up to 1,520 lines`, dan hanya sehingga nombor itu. Pada 19 Dis 2026 di app production,
PR 1 lulus pada 1,498 baris dengan cara ini dan gagal semula selepas isu Jira kehilangan label `decision`.

Setiap keputusan menamakan fail dan perubahan terkecil yang akan lulus. Tiada model bahasa di dalam semakan, jadi pull request
yang sama mendapat jawapan yang sama setiap kali.

## Cuba: panduan juri

[`JUDGES.md`](JUDGES.md) (Inggeris) menunjukkan demo dalam kira-kira 3 minit pada ruang kerja Bitbucket Cloud pasukan di mana anda
admin.

## Diuji dengan

Sembilan larian demo bermasa pada ruang kerja Bitbucket kedua memberi tiga keputusan yang dijangka setiap kali, 9.9 hingga 11 saat
dari klik hingga keputusan terakhir. Pada 14 Disember 2026 klien luar MCP Inspector memanggil `issue-status` dan
`draft-decision-record` pada app Ratchet for Jira production.

Ejen pengekodan (Claude Code) diberi permintaan ciri atas fail yang dibekukan pada 1,432 baris, tanpa menyebut saiz: 24 kali dengan
skil ini dan pelayan MCP Ratchet setempat, 24 kali tanpanya, dalam dua kelompok. Dengan alat itu, kesemua 24 perubahan lulus
semakan merge; tanpanya 18 daripada 24, dan 6 lagi membesarkan fail itu. Ujian ciri lulus dalam kesemua 48 larian. Kaedah, had dan setiap larian:
[`AGENT-EVAL.md`](AGENT-EVAL.md) (Inggeris).

## Had

- Pada Bitbucket Free dan Standard, semakan gabung tersuai yang gagal dipapar sebagai amaran; hanya Premium boleh menjadikannya
  Required.
- Bilangan baris ialah ukuran kasar: ia menangkap pertumbuhan, bukan reka bentuk yang buruk.
- Empat alat MCP app Bitbucket belum dijalankan dari klien luar.

## Lesen

Lesen Apache 2.0. Lihat [`LICENSE`](LICENSE).
