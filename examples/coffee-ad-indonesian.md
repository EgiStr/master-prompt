> Output of `/master-prompt buatin video iklan kopi yang keren kayak di tv`, unedited.

**Yang kamu mau:** sebuah video iklan kopi sekitar 30 detik. Tampilannya mahal seperti iklan TV: kopi dituang pelan-pelan dalam slow motion, gambar sangat dekat, cahaya dramatis, dan ditutup dengan logo merek. Saya anggap maksud "kayak di TV" adalah **tampilannya**, bukan benar-benar mau tayang di stasiun TV.

**Siapa yang mengerjakan:** folder proyekmu masih kosong, jadi tidak ada petunjuk dari sana. Pilihan paling praktis adalah **AI video generator (Google Veo 3.1 lewat Gemini/Flow)** untuk membuat potongan-potongan klip, lalu **editor video (CapCut atau DaVinci Resolve)** untuk menyusunnya. Syuting sungguhan pakai kamera Phantom seperti iklan Nespresso hanya saya pakai sebagai acuan istilah dan tampilan, bukan sebagai cara kerja.

Batasan terpenting: satu klip Veo hanya bisa **4, 6, atau 8 detik**. Jadi iklan 30 detik dibuat dari sekitar 6 klip yang disambung di editor.

## Kamus istilah

| Kamu bilang | Expert term | Arti sederhana | Pengaruhnya ke hasil | Sumber |
|---|---|---|---|---|
| "iklan kayak di TV" | **TVC / 30-second spot** | Iklan TV dengan durasi standar | Ada struktur tetap: hook, produk, manfaat, hasil, lalu logo dan ajakan | [Boords](https://boords.com/video-script-template/commercial) |
| (not mentioned) | **Shot list / storyboard** | Daftar adegan satu per satu | Isi tiap klip sudah ditentukan dulu, jadi kamu tidak asal generate | [Boords](https://boords.com/video-script-template/commercial) |
| "video kopi" | **Tabletop / product cinematography** | Syuting produk di atas meja, sangat detail | Fokusnya ke cairan, uap, dan tekstur, bukan ke orang | [Datacolor/Nespresso](https://www.datacolor.com/spyder/de/blog/mark-mawson-shoot-story-nespresso-barista-kreationen/) |
| "keren" | **High-speed + speed ramping** | Slow motion ekstrem yang kecepatannya dinaik-turunkan saat editing | Kesan "mahal" khas iklan. Nespresso merekam 1.000 fps lalu mengatur tempo di editor | [Datacolor/Nespresso](https://www.datacolor.com/spyder/de/blog/mark-mawson-shoot-story-nespresso-barista-kreationen/) |
| (not mentioned) | **Extreme close-up / macro** | Gambar sangat dekat | Crema dan pusaran susu kelihatan jelas | [Vertex guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide), [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) |
| (not mentioned) | **Shallow depth of field / bokeh** | Latar belakang blur | Mata penonton terarah ke cangkir | [Vertex guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide) |
| (not mentioned) | **Hero shot / packshot** | Bidikan utama produk yang paling cantik | Penutup iklan. Arahannya harus spesifik, bukan cuma ditulis "product shot" | [Boords](https://boords.com/video-script-template/commercial) |
| (not mentioned) | **Ingredients to video (reference images)** | Memberi Veo foto acuan | Cangkir dan set tetap sama di semua klip, tidak berubah bentuk | [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) |
| (not mentioned) | **First and last frame** | Memberi gambar awal dan gambar akhir | Dua adegan bisa menyambung mulus | [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) |
| (not mentioned) | **Timestamp prompting** | Menulis `[00:00-00:02]` dan seterusnya di dalam satu prompt | Satu klip 8 detik bisa berisi 2–4 potongan adegan | [Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) |
| (not mentioned) | **End card + supers** | Layar penutup berisi logo, dan teks yang muncul di layar | Bagian ini dibuat di editor, bukan oleh AI | [Boords](https://boords.com/video-script-template/commercial) |
| (not mentioned) | **VO word count** | Jumlah kata narasi | Iklan 30 detik muat sekitar 60–75 kata. Lebih dari itu terasa terburu-buru | [Boords](https://boords.com/video-script-template/commercial) |

## Master prompt

```
GOAL: Buat iklan kopi 30 detik bergaya TVC (television commercial), 16:9, 1080p.
Isinya tabletop product cinematography: slow motion, extreme close-up pada kopi,
dan ditutup dengan hero shot + end card logo [NAMA BRAND].

CONTEXT:
- Executor: saya sendiri (manusia), memakai Google Veo 3.1 (lewat Gemini / Flow)
  untuk klip, lalu CapCut atau DaVinci Resolve untuk editing.
- Batas Veo 3.1: durasi klip 4/6/8 detik, resolusi 720p/1080p, rasio 16:9 atau 9:16.
  Veo bisa membuat audio (dialog, SFX, ambient).
- Produk: [jenis kopi, mis. kopi susu gula aren dalam gelas kaca], kemasan [deskripsi],
  tagline: "[tagline]". Warna brand: [kode hex].
- Asumsi: video untuk media sosial/YouTube dengan "look" iklan TV, bukan untuk tayang
  di stasiun TV.

REFERENCES (kumpulkan dulu sebelum generate):
- Foto asli produk/kemasan + file logo PNG transparan dari brand.
- 1–2 reference image set: cangkir/gelas, biji kopi, permukaan meja gelap
  (buat dengan image model, mis. Gemini image, lalu kunci sebagai acuan).
- Referensi gerak tuangan susu ke kopi: klip stok "milk poured into coffee
  1500 fps Phantom" di Videezy (cek dulu isinya).
- Panduan Veo: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
  dan https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide

APPROACH:
Cara kerja iklan TV dipindahkan ke AI. Shot list ditulis dulu, lalu tiap shot jadi satu
klip Veo. Tiap prompt mengikuti rumus resmi Veo:
[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance].
Konsistensi antar klip dijaga dengan ingredients to video (reference images).
Pakai first-and-last-frame untuk transisi yang harus menyambung. Semua klip
di-generate dalam slow motion, lalu di editor diberi speed ramping (cepat -> lambat
-> cepat), seperti iklan Nespresso yang direkam 1.000 fps lalu diatur temponya
saat editing. Logo, nama brand, dan semua teks TIDAK dibuat oleh AI. Semuanya
ditempel sebagai overlay di editor.

SPECS:
- Total 30 detik, 16:9, 1080p. Generate tiap klip 8 detik, ambil 3–5 detik
  terbaiknya (nilai awal, sesuaikan).
- Shot list (durasi = nilai awal untuk di-tune):
  1. 0–4 s HOOK: extreme close-up, biji kopi jatuh slow motion ke permukaan
     gelap, rim light dari belakang, latar hitam.
  2. 4–9 s: macro, aliran espresso dituang ke gelas kaca, crema terbentuk,
     shallow depth of field.
  3. 9–14 s: susu dituang ke kopi, pusaran lambat (side view lewat dinding gelas).
     Takaran harus pas: terlalu banyak susu = pucat, terlalu sedikit = terlalu gelap.
  4. 14–20 s: tangan mengangkat gelas, uap terlihat terkena cahaya jendela pagi,
     slow dolly in.
  5. 20–25 s HERO SHOT: gelas + kemasan di set yang sama, arc shot 30–45° pelan,
     bokeh hangat. Sisakan ruang kosong untuk logo.
  6. 25–30 s END CARD: frame shot 5 dibekukan / static, logo PNG + tagline
     ditempel di editor, ditahan minimal 3 detik (nilai awal).
- Audio: SFX dari Veo per klip (bunyi tuangan, denting gelas) ditulis di kalimat
  terpisah, mis. "SFX: espresso pouring into glass". Musik + voice-over (VO)
  ditambahkan di editor supaya sambung di semua klip.
- VO: 60–75 kata (Bahasa Inggris). Untuk Bahasa Indonesia, ukur dengan stopwatch:
  harus selesai dalam <= 25 detik dan tidak menabrak end card.
- Negative prompt: tulis sebagai daftar benda, bukan kalimat "jangan".
  Contoh: "text, letters, logo, watermark, extra cups, hands with extra fingers".
- Color grade: warm, low-key (latar gelap, highlight cokelat-amber). Ini nilai
  rasa, tentukan sendiri.

STEPS:
1. Tulis shot list + naskah VO -> verify: VO 60–75 kata (EN) atau <= 25 detik saat
   dibaca keras dengan stopwatch.
2. Buat 1–2 reference image set + produk -> verify: gelas, meja, dan kemasan sudah
   sesuai foto asli produk.
3. Uji istilah: generate shot 2 dua kali, sekali dengan "macro" dan sekali dengan
   "extreme close-up" -> verify: catat mana yang crop-nya lebih rapat, lalu pakai
   istilah itu di shot lain.
4. Generate shot 1–5 dengan ingredients to video (reference images yang sama),
   minimal 2 variasi per shot -> verify: bentuk gelas, warna kopi, dan meja sama di
   semua klip (cek berdampingan di timeline).
5. Bandingkan shot 3 berdampingan dengan klip referensi Phantom di Videezy ->
   verify: cairan bergerak lambat dan menyatu, tanpa susu "meleleh" aneh atau
   cairan menembus gelas.
6. Susun di editor, speed ramping, transisi, musik, VO -> verify: total durasi
   30,0 detik dan tiap klip <= 8 detik sebelum dipotong.
7. Tempel logo PNG asli + tagline sebagai overlay di end card -> verify: logo di
   video identik dengan file logo brand (bandingkan berdampingan, huruf tidak
   berubah).
8. Export 1080p 16:9 -> verify: cek properti file (1920x1080).

DONE WHEN:
- File 1920x1080 berdurasi 30 detik dengan 6 shot sesuai shot list.
- Gelas/produk terlihat sama di semua shot.
- Logo dan teks berasal dari file asli, tidak ada huruf buatan AI.
- VO selesai sebelum end card, dan end card tertahan minimal 3 detik.
- Shot tuangan sudah dibandingkan dengan referensi slow motion Phantom.

AVOID:
- Membiarkan AI menulis logo, nama brand, atau teks (sering salah eja/meleot).
- Gelas, warna kopi, atau set berubah antar klip (pakai reference images).
- Takaran susu salah: terlalu pucat atau terlalu gelap.
- Arahan kabur seperti "product shot". Tulis framing, gerak kamera, dan lensa.
- Banyak jenis shot yang bertentangan dalam satu prompt.
- Narasi terlalu padat (lebih dari 75 kata untuk 30 detik).

OUT OF SCOPE:
- Standar siaran TV (loudness -23 LUFS ±0,5 LU, true peak <= -1 dBTP menurut EBU R128,
  atau spek dari stasiun TV). Baru perlu kalau ada stasiun TV yang meminta file.
- Versi 15 detik dan 9:16. Buat setelah versi 30 detik jadi, dengan memotong dari
  versi itu (15 detik ≈ 30–40 kata VO).
- Syuting asli pakai kamera high-speed / motion control. Baru perlu kalau ada
  budget produksi dan butuh produk 100% akurat.
```

## Asumsi yang paling mungkin salah

1. **Detail merek belum ada.** Isi `[NAMA BRAND]`, `[jenis kopi]`, `[tagline]`, dan warnanya. Kalau produknya kopi sachet, bukan kopi gelas, ganti shot 2–3 menjadi bubuk dituang dan air panas diseduh.
2. **AI, bukan syuting asli.** Kalau kamu ternyata mau syuting dengan kamera atau HP sendiri, bagian APPROACH dan STEPS harus diganti total. Shot list-nya tetap bisa dipakai.
3. **Durasi 30 detik, 16:9.** Kalau untuk Reels atau TikTok, ganti ke 9:16 dan 15 detik, lalu kurangi jadi 3–4 shot.

## Yang belum bisa saya verifikasi

- Cara Veo menampilkan logo atau teks. Pengalaman praktis menunjukkan AI sering merusak huruf, tapi saya tidak menemukan halaman resmi yang membahasnya.
- Klip stok Phantom di Videezy baru muncul di hasil pencarian. Saya belum membukanya.
- Durasi end card 3 detik dan pembagian waktu tiap shot hanyalah titik awal. Saya tidak menemukan sumber untuk angka-angka itu.
- Panduan Vertex tidak mencantumkan istilah "macro", sedangkan blog Google Cloud mencantumkannya. Karena itu ada langkah 3 untuk mengujinya.

Kalau mau, saya bisa bantu menjalankan prompt ini, misalnya mulai dari menulis shot list dan naskah VO setelah kamu memberi nama merek dan produknya.

Sources:
- [Google Cloud – Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [Vertex AI – Veo video generation prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
- [Datacolor – Mark Mawson, Nespresso shoot story](https://www.datacolor.com/spyder/de/blog/mark-mawson-shoot-story-nespresso-barista-kreationen/)
- [Boords – Commercial script template](https://boords.com/video-script-template/commercial)
- [EBU R128 (2014)](https://tech.ebu.ch/docs/r/r128-2014.pdf)
- [Videezy – Milk poured into coffee 1500 fps (reference, not yet opened)](https://www.videezy.com/abstract/32225-milk-poured-into-coffee-in-ultra-slow-motion-1-500-fps-coffee-w-milk-phantom-002)
