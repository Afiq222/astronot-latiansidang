# astronot-latiansidang 🚀🎤

> 📦 Bagian dari kumpulan [**astronot**](https://github.com/Afiq222/astronot): 5 skill Claude Code buat pejuang skripsi, TA, dan tesis.

Skill [Claude Code](https://docs.claude.com/en/docs/claude-code) buat **latian sidang skripsi/TA/tesis bareng Claude yang berperan jadi dosen penguji**. Tujuannya bukan bikin panik, tapi nemuin bagian yang bakal ditanya dan jawaban yang masih goyang, *sebelum* sidang beneran.

## Buat apa?

- Mau tahu kira-kira penguji bakal nanya apa dari naskahmu.
- Udah punya jawaban di kepala, tapi pengen dites: kuat nggak, muter-muter nggak, ada yang bahaya nggak.
- Penguji beda bidang suka nanya hal dasar dan kamu pengen latihan jelasin ke orang awam.
- Mau tahu bagian naskah yang sebaiknya dibetulin dulu, bukan cuma dilatih jawabannya.

## Cara kerjanya

Claude baca naskahmu dulu (plus catatan revisi dan masukan dosen kalau ada), tanya jenis sidang dan siapa pengujinya, lalu kamu pilih mode:

| Mode | Yang terjadi |
|---|---|
| 📋 **Bank soal** | 15–30 pertanyaan per kategori (masalah, kebaruan, metode, data, ukuran, hasil, keterbatasan, etika, penulisan, pertanyaan dasar). Tiap soal ada alasan kenapa ditanya (halaman naskah yang memancing), arah jawaban, dan tingkat bahaya 🟢🟡🔴 |
| 🎤 **Simulasi** | Tanya-jawab beneran, **satu pertanyaan per giliran**. Claude nunggu jawabanmu, nilai pakai rubrik ✅ kuat / ⚠️ kurang / ❌ berbahaya, jelasin kenapa, terus ngejar pakai pertanyaan lanjutan kayak penguji asli. Peran bisa gonta-ganti: pembimbing, penguji sebidang, penguji beda bidang |
| 📝 **Rekap** | Berkas `LATIAN_SIDANG_<tanggal>.md`: skor per kategori, 3–5 kelemahan utama, jawaban yang perlu dipahami, perbaikan buat naskah, dan daftar soal latihan ulang |

Semua pertanyaan dan arah jawaban **nyambung ke isi naskahmu**. Kalau naskahmu belum bahas sesuatu, Claude bilang terus terang dan nyaranin jawaban yang jujur, bukan ngarang.

## Contoh ngobrol

- "Latian sidang proposal, naskahku di `naskah/v5.pdf`, pengujinya dua orang sebidang."
- "Bikinin bank soal dari Bab 3 aja."
- "Simulasi jadi penguji beda bidang yang galak."
- "Udahan, rekap kelemahanku."

## Isi repo

| Berkas | Isi |
|---|---|
| `SKILL.md` | Alur tiga mode dan aturan main |
| `references/kategori_pertanyaan.md` | 11 kategori dan pola pertanyaan, plus pemicu soal 🔴 yang sering kelewat |
| `references/rubrik_jawaban.md` | Cara nilai jawaban, tanda jawaban berbahaya, pola jawaban aman |
| `references/templat_rekap.md` | Templat berkas rekap latihan |

## Pasang

```
git clone https://github.com/Afiq222/astronot-latiansidang "$HOME/.claude/skills/astronot-latiansidang"
```

Nggak butuh instalasi tambahan. Buka Claude Code di folder yang ada naskahmu dan ketik `/astronot-latiansidang`.

## Batasan

- Claude nggak tahu kebiasaan pengujimu. Kasih tahu kalau ada pertanyaan yang pernah mereka ajukan, biar latihannya makin pas.
- Contoh jawaban itu bahan, bukan hafalan. Ngomong pakai kalimatmu sendiri.

## 🌍 Pakai di luar Claude Code

Format skill ini (`SKILL.md` + `references/` + `scripts/`) adalah format **Agent Skills**, jadi nggak cuma jalan di Claude Code.

### claude.ai dan aplikasi Claude Desktop

1. Unduh repo ini: tombol **Code → Download ZIP**, atau zip folder hasil `git clone`. Pastikan di dalam zip ada satu folder yang berisi `SKILL.md`.
2. Buka **Settings → Capabilities → Skills** (nama menunya bisa sedikit beda tergantung versi aplikasi), aktifkan eksekusi kode kalau diminta, lalu **unggah zip-nya**.
3. Di percakapan baru, unggah berkas yang dibutuhkan, lalu ngobrol kayak biasa.

✅ Jalan penuh. Unggah naskahmu (PDF/docx) di percakapan, terus bilang "latian sidang yuk".

### ChatGPT, Gemini, dan asisten AI lain

Mereka nggak membaca `SKILL.md` secara otomatis, tapi isinya tetap bisa dipakai:

1. Bikin asisten khusus (Custom GPT di ChatGPT, Gem di Gemini, atau fitur serupa).
2. Tempel isi `SKILL.md` (tanpa bagian `---` di paling atas) ke kolom instruksi.
3. Unggah berkas di folder `references/` sebagai berkas pengetahuan.

✅ Jalan penuh, karena skill ini nggak butuh skrip. Unggah naskahmu tiap mulai latihan.

### Alat coding lain

Beberapa alat coding berbasis AI selain Claude Code sudah mulai mendukung format `SKILL.md` yang sama. Cek dokumentasi alatmu soal letak folder skill-nya, lalu salin folder ini ke sana.

---

## 🚀 Seri astronot

Semua skill ada di satu tempat: [**github.com/Afiq222/astronot**](https://github.com/Afiq222/astronot).

| Skill | Buat apa |
|---|---|
| [astronot-nulis](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah dua "penelaah" |
| [astronot-cekkutipan](https://github.com/Afiq222/astronot-cekkutipan) | Cek kutipan terhadap PDF sumber, stabilo buktinya |
| [astronot-nyaripaper](https://github.com/Afiq222/astronot-nyaripaper) | Nyari dan nyatet pencarian literatur secara sistematis |
| [astronot-bacapaper](https://github.com/Afiq222/astronot-bacapaper) | Catatan baca satu paper dengan nomor halaman |
| [astronot-bandingin](https://github.com/Afiq222/astronot-bandingin) | Tabel pembanding paper dan paragraf kebaruan yang aman |
| [astronot-padatkan](https://github.com/Afiq222/astronot-padatkan) | Mangkas naskah yang kelebihan halaman tanpa ngubah isi |
| [astronot-humanizer-id](https://github.com/Afiq222/astronot-humanizer-id) | Tulis ulang paragraf yang kerasa AI jadi natural |
| [astronot-protokol](https://github.com/Afiq222/astronot-protokol) | Protokol eksperimen: pembekuan aturan dan penandaan butir |
| [astronot-latiansidang](https://github.com/Afiq222/astronot-latiansidang) | Latian sidang bareng Claude sebagai dosen penguji |
| [astronot-beresinfolder](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun |

## Lisensi

MIT. Bebas dipakai, diubah, dan dibagikan; lihat berkas `LICENSE`.
