# astronot-latiansidang 🚀🎤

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

---

## 🚀 Seri astronot

| Skill | Buat apa |
|---|---|
| [astronot-nulis](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah dua "penelaah" |
| [astronot-cekkutipan](https://github.com/Afiq222/astronot-cekkutipan) | Cek kutipan terhadap PDF sumber, stabilo buktinya |
| [astronot-nyaripaper](https://github.com/Afiq222/astronot-nyaripaper) | Nyari dan nyatet pencarian literatur secara sistematis |
| [astronot-latiansidang](https://github.com/Afiq222/astronot-latiansidang) | Latian sidang bareng Claude sebagai dosen penguji |
| [astronot-beresinfolder](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun |

## Lisensi

MIT. Bebas dipakai, diubah, dan dibagikan; lihat berkas `LICENSE`.
