# LANGKAH 1 (REVISI) — Drama AI Kadal Evolusi Menuju Dewa Naga

> Judul seri: **[JUDUL — kamu yang menentukan]**
> Nama MC, sidekick, pengikut, dan antagonis: **semua placeholder, kamu yang menentukan.**
> Format: vertikal 9:16 · **1 generate = maks 30 detik** · **1 episode = 4 generate = ±2 menit**
> **Setiap generate, MC mendapat 1 skill baru** (atau naik tier skill).
> Pembagian kerja: kamu generate sendiri semua model character / object / environment. Tugasku memandu urutan, prompt, skrip, storyboard, dan kontinuitas.

---

## 1. Mesin evolusi (disamakan) + aturan angka

- Makan / menyerap makhluk lain → **Poin Evolusi (PE)** → level dan statistik naik → **skill baru terbuka**.
- **Evolusi terjadi otomatis dan seketika** begitu poin memenuhi syarat. MC **tidak perlu menunggu atau menjawab konfirmasi sistem** — tidak ada prompt "evolusi sekarang? Ya/Tidak", tidak ada jeda memilih. Tubuhnya langsung berubah di tempat, bahkan di tengah pertarungan; UI sistem hanya menampilkan pemberitahuan **setelah** evolusi terjadi (mis. `EVOLUSI SELESAI · LEVEL 100`), bukan meminta izin sebelum. Ini juga sumber komedi: MC bisa berevolusi di momen yang tidak dia duga, misalnya saat sedang kabur atau saat mulutnya masih penuh.
- Makhluk yang dimakan **tidak terbatas hewan dunia nyata**: hewan mitologi dari seluruh dunia (Yunani, Nordik, Jepang, Tiongkok, Persia, Nusantara, dll.) dan makhluk khas game (slime, golem, mimic, wyvern, drake, dll.).
- **Semua elemen ketahanan** bisa didapat dengan cara memakan makhluk berelemen itu: **Api, Es, Racun, Asam, Petir, Air/Tekanan, Angin, Tanah/Tumbukan, Logam/Tajam, Cahaya, Kegelapan, Jiwa/Kutukan** — plus skill fisik (sisik, cakar, sayap, regenerasi, sonar, dll.).
- **Level dan semua statistik dibatasi maksimal 9.999.** Di atas itu UI menampilkan **∞**, bukan angka yang lebih besar.
- MC **serakah poin dan suka meremehkan lawan**: menilai semua makhluk dari poinnya, berani ambil risiko bodoh demi poin besar. Sifat ini menggerakkan plot — dan di satu arc khusus, sifat ini membuatnya **jatuh dan kesusahan** (lihat §5).
- Setiap skill yang didapat **wajib diuji** di generate/episode berikutnya. Dapat Tahan Api → berikutnya dia berani masuk lava. Dapat Tahan Racun → berikutnya dia masuk rawa racun.
- **Environment selalu selaras dengan skill yang ingin dicapai dan karakter di dalamnya**: mau Tahan Es, pergi ke pegunungan es dan makan makhluk es di sana. Perpindahan environment = tanda arc elemen baru.

### Peta tahap evolusi MC

| Level | Tahap | Perubahan visual utama |
|---|---|---|
| 1–99 | Kadal Abu | Kecil, sisik abu pucat, satu tanduk patah, bekas luka bintang di dada |
| 100–499 | Kadal Sisik Bara | Garis elemen menyala di punggung, duri kecil, tanduk tumbuh |
| 500–999 | Basilisk Muda | Tubuh memanjang, rahang kuat, mata menyala |
| 1.000–2.499 | Wyvern | Sayap berfungsi, ekor berduri, terbang penuh |
| 2.500–4.999 | Naga Muda | Napas elemen, ukuran sebesar kuda |
| 5.000–7.499 | Naga Badai | Sisik metalik gelap, kendali petir/angin |
| 7.500–8.999 | Naga Langit | Ukuran raksasa, aura cahaya |
| 9.000–9.998 | Naga Purba | Tanduk mahkota, hampir dewa |
| 9.999 / ∞ | **Dewa Naga** | Bentuk final, UI menampilkan ∞ |

Tanduk patah dan luka bintang adalah identitas visual MC di **semua** tahap — tidak boleh hilang atau berpindah sisi.

### Evolusi kecil: 2 kali per episode

Selain evolusi bentuk besar di ambang level, MC mengalami **evolusi kecil 2 kali setiap episode**:

- **Pertengahan episode** (setelah generate 2 selesai makan) dan **akhir episode** (setelah generate 4 selesai makan).
- Bentuknya: **aksen warna elemen + satu ciri khas kecil dari makhluk yang baru dimakan** — misalnya makan salamander api tumbuh sirip punggung kecil bergaris amber, makan burung percik tumbuh bulu api kecil di ujung ekor, makan kraken ujung ekornya bercabang seperti tentakel.
- Terjadi **otomatis dan seketika** seperti evolusi besar, tanpa konfirmasi sistem. UI hanya memberitahu sesudahnya: `EVOLUSI KECIL · CIRI BARU: [nama ciri]`.
- Total sepanjang seri: **48 evolusi kecil** (2 × 24 episode), di samping 8 evolusi bentuk besar dan 96 skill baru.
- **Aturan anti-berantakan:** maksimal **3 ciri kecil yang terlihat menonjol** dalam satu waktu. Ciri yang lebih lama menyatu jadi pola sisik/aksen warna samar saat ciri baru muncul, dan semuanya dilebur bersih saat evolusi bentuk besar berikutnya — sheet tahap baru adalah hasil leburannya. Dengan begitu desain MC selalu terbaca, tapi penonton tetap melihat tubuhnya berubah tiap episode.
- Aksen warna dominan mengikuti elemen arc yang sedang berjalan (amber api → hijau-ungu racun/asam → putih-biru es/kuning petir → biru laut → emas cahaya → hitam tosca gelap), sehingga perpindahan arc terbaca dari tubuh MC sendiri.
- Ciri kecil aktif dicatat di buku catatan kontinuitas akhir tiap episode, dan prompt generate berikutnya wajib menyebutkannya supaya tidak hilang.

Tabel ciri evolusi kecil untuk 24 episode ada di §4, setelah peta episode.

### Perubahan sifat MC mengikuti level

Sifat MC berubah seiring levelnya, bukan tetap dari awal sampai akhir:

| Level | Sifat MC | Cara bicara & perilaku |
|---|---|---|
| 1–4.999 | Serakah poin, sombong bekas dewa, suka meremehkan lawan, nekat | Kasar, cepat, semua dinilai dari poin: *"Itu bukan musuh. Itu poin berjalan."* |
| **5.000–7.499** | **Mulai bijak dan kritis** — hasil pelajaran arc kejatuhan (Ep 17–20) | Berhenti sejenak sebelum bertindak, menganalisis lawan dan risiko, tidak lagi asal makan; keserakahan berubah jadi perhitungan: *"Poin besar yang membunuhku bukan poin. Itu umpan."* |
| **7.500–8.999** | **Berwibawa** — makhluk lain dan para pengikut menghormatinya sebagai pemimpin | Bicara tenang, sedikit kata, setiap kalimat seperti keputusan; memberi perintah, bukan berteriak; membagikan kekuatan ke pengikut tanpa berat hati |
| **9.000–9.999 / ∞** | **Sangat terhormat, mendekati dewa** — bijak, kritis, dan berwibawa penuh | Bahasa agung dan terukur, menilai bukan hanya poin tapi akibat; lawan besar pun menunduk sebelum bertarung; [SIDEKICK] jadi satu-satunya yang masih berani bercanda dengannya, dan itu komedi kontrasnya |

Titik baliknya disengaja: MC melewati Level 5.000 **setelah** arc kejatuhan, jadi kebijaksanaannya terasa diperoleh dari kesusahan, bukan muncul tiba-tiba. Postur visual ikut berubah: kepala tegak, gerakan lambat dan pasti, tatapan tenang — bukan lagi kadal kecil yang melompat-lompat serakah.

---

## 2. Hitungan produksi seluruh seri

Struktur yang kupilih supaya selesai dan tidak membengkak:

| Satuan | Isi | Durasi |
|---|---|---|
| 1 generate | 1 makhluk dimakan = 1 skill baru | 30 detik |
| 1 episode | 4 generate = 4 skill baru | ±2 menit |
| 1 arc (seri kecil) | 4 episode = 16 generate | ±8 menit |
| **Seluruh seri** | **6 arc = 24 episode** | **±48 menit** |

**Total video yang harus digenerate untuk menyelesaikan semua seri: 24 episode × 4 generate = 96 generate utama.**

Catatan realistis produksi:
- Siapkan cadangan retake ±25% (generate gagal / kontinuitas meleset): total percobaan realistis **±120 generate** untuk 96 yang terpakai.
- 96 pertemuan makhluk **tidak** berarti 96 model makhluk unik. Target hemat: **±48 sheet makhluk unik**, sisanya varian warna/ukuran/tier dari keluarga desain yang sama (mis. slime asam → slime racun → slime lava).
- Model karakter inti: MC 6–9 tahap evolusi, [SIDEKICK] 1, 4 pengikut × 2 bentuk (awal + final) = 8, antagonis bertahap (siluet dulu, bentuk penuh belakangan).
- Environment utama: **12 lokasi** (2 per arc), dipakai berulang dengan variasi cahaya/cuaca.
- Angka UI (level, PE, skill) selalu ditambah saat editing, jangan digenerate — supaya tidak ada angka acak dan tidak pernah muncul angka di atas 9.999.

---

## 3. Empat pengikut loyal

Satu pengikut bergabung **setiap 4 episode** (akhir tiap arc elemen). Kekuatan mereka berasal dari **Berkah Master**: MC membagikan sebagian poin/intinya — untuk MC yang serakah, ini selalu terasa menyakitkan dan jadi komedi, sampai arc kejatuhan mengajarkannya memberi dengan sukarela. Level akhir mereka **8.000–9.000**, di bawah MC yang 9.999/∞.

Empat pengikut ini adalah dewa-dewa elemen yang terikat sumpah kepada MC. Urutan bergabung mengikuti environment elemennya; urutan hierarki di bawah MC dipimpin Cerberus sebagai tangan kanan. Untuk Hamon, Uria, dan Poseidra: referensi kartu Yu-Gi-Oh diambil **tema elemen dan siluet besarnya saja** — desain final dibuat versi sendiri (proporsi, aksen, dan detail berbeda) supaya tidak identik dengan kartu aslinya.

| Pengikut | Bergabung | Elemen & peran | Level gabung → final |
|---|---|---|---|
| **Uria** | Episode 04 (Arc Api) | Dewa Api — **Healer** | 300 → **8.000** |
| **Poseidra** | Episode 08 (danau bawah tanah di Arc Racun & Asam) | Dewa Bawah Air — **Scout / Assassin** | 700 → **8.500** |
| **Hamon** | Episode 12 (Arc Es & Petir) | Dewa Petir — **Tank** | 1.800 → **8.800** |
| **Cerberus** | Episode 16 (Gua Kegelapan) | Dewa Kegelapan + Es, hitam beraksen tosca — **Tangan kanan Dewa Naga** | 3.500 → **9.000** |

### Sifat dan kelemahan

**CERBERUS — tangan kanan, Level final 9.000.** Anjing penjaga tiga kepala, bulu hitam pekat, mata dan retakan es di tubuhnya menyala tosca. Tiga kepalanya punya tugas: kepala tengah berbicara dan mengambil keputusan, kepala kiri mengawasi kebohongan, kepala kanan adalah algojo yang hanya bergerak atas perintah MC. Sifat: paling loyal, formal, dingin, berbicara atas nama MC saat MC sudah berwibawa (Level 5.000+) dan tidak perlu lagi berbicara sendiri. Kelemahan: (1) tiga kepalanya bisa berdebat di momen genting kalau perintah MC ambigu; (2) loyalitasnya buta — dia akan menjalankan perintah yang salah tanpa membantah, jadi MC yang harus bijak; (3) es kegelapannya retak oleh api suci/cahaya murni; (4) kelemahan batin: takut digantikan, karena dulu dia penjaga yang ditinggalkan tuannya.

**HAMON — Tank, Level final 8.800.** Dewa petir bertubuh raksasa dan berat, zirah alami seperti batu badai, suara menggelegar. Sifat: bangga, blak-blakan, pelindung sejati — refleks pertamanya selalu menempatkan tubuhnya di antara musuh dan sekutu. Komedinya: dia menganggap semua masalah selesai kalau dipukul cukup keras. Kelemahan: (1) lambat, serangan cepat dan musuh terbang membuatnya frustrasi; (2) petirnya menyebar tak terkendali di air dan bisa melukai sekutu; (3) serangan tanah/logam membumikan (grounding) kekuatannya; (4) emosinya meledak seperti badai — mudah dipancing musuh yang cerdik.

**URIA — Healer, Level final 8.000.** Dewa api berwujud naga api yang anggun; apinya bukan hanya membakar, tapi api penyembuh yang menutup luka dan membakar racun/kutukan dari dalam tubuh sekutu. Sifat: paling hangat dan sabar di antara berempat, satu-satunya yang berani menegur MC saat MC masih serakah, seperti kakak tertua. Kelemahan: (1) menyembuhkan menghabiskan inti apinya sendiri — makin besar luka yang ditutup, makin lemah dia setelahnya; (2) air dalam dan es ekstrem memadamkan api penyembuhnya; (3) tidak bisa menyembuhkan kutukan kegelapan (itu wilayah Cerberus); (4) kalau sekutu dilukai di depan matanya, kesabarannya hilang dan apinya jadi liar.

**POSEIDRA — Scout/Assassin, Level final 8.500.** Dewa bawah air berwujud naga laut ramping, muncul dan hilang lewat kabut, genangan, dan bayangan air. Sifat: pendiam, sarkastik, penyendiri, hanya bicara kalau penting — dan sekali bicara biasanya tepat sasaran. Dia yang selalu menemukan jalan, kelemahan musuh, dan jebakan sebelum yang lain sadar. Kelemahan: (1) kekuatannya turun drastis di tempat kering dan panas ekstrem, kulitnya harus tetap lembap; (2) petir adalah musuh alaminya (ironisnya, itu Hamon — sumber gesekan komedi mereka); (3) buruk dalam kerja tim terbuka, lebih suka bergerak sendiri sehingga kadang menghilang tanpa pamit; (4) tidak tahan diremehkan, harga dirinya setinggi laut dalam.

**Dinamika berempat:** Cerberus memimpin, Hamon menahan garis depan, Poseidra membuka jalan dan menghabisi target kunci, Uria menjaga semuanya tetap hidup. Di arc kejatuhan (Ep 17–20), merekalah yang menyelamatkan MC — Cerberus memimpin penyelamatan, Poseidra menemukan penjara, Hamon mendobraknya, Uria menyembuhkan MC. Kekuatan yang dulu MC berikan dengan berat hati, kembali menyelamatkannya.

[SIDEKICK] komedi sejak Episode 01 tetap terpisah dari 4 pengikut dewa ini: dia suara penonton, tidak ikut naik level besar — kontras ukurannya dengan MC dan para pengikut adalah penanda visual evolusi. (Kalau maksudmu 4 nama di atas menggantikan sidekick komedi itu sepenuhnya, bilang saja, strukturnya kusesuaikan.)

---

## 4. Peta 24 episode: environment = elemen = makhluk = skill

Setiap episode = 4 generate = 4 makhluk dimakan = 4 skill baru/naik tier.

### ARC 1 — API (Ep 01–04) · Environment: pulau vulkanik abu-hitam, retakan lava
| Ep | 4 makhluk yang dimakan → 4 skill |
|---|---|
| 01 | Kumbang bara → **Tahan Api I** · Salamander api muda → **Sisik Bara** · Kalajengking bara → **Sengat Bara** · Burung percik → **Napas Percik** |
| 02 | Kepiting lava → **Cakar Obsidian** · Ular magma → **Tahan Api II** · Golem batu bara kecil → **Kulit Batu** · Burung matahari → **Regenerasi Abu** |
| 03 | Wyvern api muda → **Sayap Kecil** · Anak Cerberus liar → **Raungan Api** · Chimera muda → **Ekor Ular Api** · Makhluk ifrit kecil → **Kendali Api** |
| 04 | Naga lava muda (bos arc) → **Jantung Bara** · Inti bos dibagi ke Uria → **Berkah Master I** · Salamander raksasa → **Tahan Api III** · Phoenix liar muda → **Napas Api** — **Uria bergabung, MC ±Level 499** |

### ARC 2 — RACUN & ASAM (Ep 05–08) · Environment: rawa beracun, hutan jamur asam
| Ep | 4 makhluk → 4 skill |
|---|---|
| 05 | Kodok racun raksasa → **Tahan Racun I** · Slime asam → **Tahan Asam I** · Lipan raksasa → **Langkah Cepat** · Basilisk muda → **Tahan Tatapan Batu** |
| 06 | Hydra satu kepala → **Regenerasi I** · Manticore muda → **Duri Racun** · Laba-laba raksasa → **Jaring Lengket** · Tanaman pemangsa → **Akar Pengikat** |
| 07 | Komodo purba → **Gigitan Beracun** · Belut rawa asam → **Semprotan Asam** · Chimera racun → **Tahan Racun II** · Naga rawa muda → **Napas Racun** |
| 08 | Hydra tiga kepala (bos arc) → **Regenerasi II** · Inti bos dibagi ke Poseidra → **Berkah Master II** · Slime asam raksasa → **Tahan Asam II** · Basilisk dewasa → **Darah Antidot** — **Poseidra bergabung, MC ±Level 999** |

### ARC 3 — ES & PETIR (Ep 09–12) · Environment: pegunungan es, langit badai
| Ep | 4 makhluk → 4 skill |
|---|---|
| 09 | Serigala es → **Tahan Es I** · Burung hantu salju → **Penglihatan Badai** · Yak purba → **Kulit Tebal** · Raiju muda → **Tahan Petir I** |
| 10 | Griffin muda → **Sayap Badai** (terbang penuh) · Anak Fenrir liar → **Cakar Es** · Belut langit → **Sengatan Petir** · Golem es → **Tahan Es II** |
| 11 | Thunderbird muda → **Kendali Petir I** · Rusa tanduk kristal → **Tanduk Petir** · Naga es muda → **Napas Es** · Qilin petir liar → **Langkah Kilat** |
| 12 | Fenrir badai (bos arc) → **Jantung Badai** · Inti bos dibagi ke Hamon → **Berkah Master III** · Raiju dewasa → **Tahan Petir II** · Naga petir muda → **Napas Petir** — **Hamon bergabung, MC ±Level 2.499** |

### ARC 4 — AIR, ANGIN, TANAH, LOGAM, CAHAYA, GELAP (Ep 13–16) · Environment berganti tiap episode
| Ep | Environment & 4 makhluk → 4 skill |
|---|---|
| 13 | **Laut dalam:** Hiu purba → **Tahan Tekanan Air** · Kraken muda → **Ekor Gurita** · Makara → **Sisik Air** · Leviathan muda → **Insang Naga** |
| 14 | **Gurun logam:** Kalajengking logam → **Tahan Tajam/Logam** · Golem besi → **Sisik Baja** · Burung Roc → **Kendali Angin** · Sphinx muda → **Tahan Tumbukan/Tanah** |
| 15 | **Hutan cahaya:** Unicorn liar → **Tahan Cahaya** · Phoenix dewasa muda → **Api Suci** · Garuda muda → **Sayap Cahaya** · Qilin cahaya liar → **Aura Penyembuh** |
| 16 | **Gua kegelapan:** Kelelawar vampir raksasa → **Sonar Gelap** · Naga bayangan muda → **Tahan Kegelapan** · Serigala bayangan raksasa → **Tahan Raungan Jiwa** · Naga gerbang gelap (bos arc) → **Mata Dewa I** + inti dibagi ke Cerberus — **Cerberus bergabung, MC ±Level 4.999** |

### ARC 5 — KEJATUHAN (Ep 17–20) · Environment: penjara [FAKSI-ANTAGONIS], dunia bawah
Lihat §5. Skill tetap bertambah tiap generate, tapi level MC **tersegel** dan dia kesusahan sepanjang arc ini.

### ARC 6 — SEMBILAN GERBANG & DEWA NAGA (Ep 21–24) · Environment: langit retak, takhta langit
| Ep | Isi |
|---|---|
| 21 | 4 Penjaga Gerbang elemen (Api, Es, Racun, Petir) dikalahkan dan intinya dimakan → **Tahan Semua Elemen I–IV** |
| 22 | 4 Penjaga Gerbang elemen (Asam, Air, Cahaya, Gelap) → **Tahan Semua Elemen V–VIII**, para pengikut mencapai 8.000–9.000 |
| 23 | Penjaga Gerbang ke-9 + [ANTAGONIS UTAMA] terungkap sebagai pengkhianat lama → **Napas Sembilan Unsur**, MC ±Level 8.999 |
| 24 | MC memakan inti takhta langit → **Level 9.999 → ∞ · DEWA NAGA**. [SIDEKICK] menutup dengan lelucon poin terakhir. **TAMAT** |

---

### Tabel evolusi kecil 24 episode (pertengahan & akhir episode)

Ciri diambil dari makhluk generate 2 (pertengahan) dan generate 4 (akhir). Maksimal 3 ciri menonjol; yang lama menyatu jadi pola sisik.

| Ep | Pertengahan (dari makhluk generate 2) | Akhir (dari makhluk generate 4) |
|---|---|---|
| 01 | Salamander api → sirip punggung kecil bergaris amber menyala | Burung percik → bulu api kecil di ujung ekor |
| 02 | Ular magma → pola sisik retak lava di leher | Burung matahari → jambul bulu emas kecil |
| 03 | Anak Cerberus liar → surai hitam kecil di leher | Makhluk ifrit → tanduk api kecil kedua |
| 04 | Inti Uria → tanda api penyembuh merah-emas di dada | Phoenix liar → bulu ekor api memanjang |
| 05 | Slime asam → sisik perut transparan kehijauan | Basilisk muda → aksen ungu di mata, sisik kepala seperti mahkota kecil |
| 06 | Manticore muda → duri racun di punggung | Tanaman pemangsa → sulur kecil di ekor |
| 07 | Belut rawa asam → garis asam hijau menyala di sisi tubuh | Naga rawa muda → sirip rawa di pipi |
| 08 | Inti Poseidra → aksen biru laut dalam di sisik | Basilisk dewasa → mahkota sisik racun membesar |
| 09 | Burung hantu salju → bulu putih di alis dan tanduk | Raiju muda → garis petir kuning di kaki |
| 10 | Anak Fenrir liar → surai es putih | Golem es → kristal es di bahu |
| 11 | Rusa tanduk kristal → tanduk bercabang kristal | Qilin petir → surai petir, sisik beraksen emas |
| 12 | Inti Hamon → tanda petir di dada | Naga petir muda → membran sayap bermotif petir |
| 13 | Kraken muda → ujung ekor bercabang tentakel | Leviathan muda → sirip insang biru di leher |
| 14 | Golem besi → plat baja alami di dada | Sphinx muda → surai pasir, telinga runcing |
| 15 | Phoenix dewasa muda → sayap beraksen api suci emas | Qilin cahaya → tanduk bercahaya, sisik putih-emas |
| 16 | Naga bayangan muda → sayap beraksen hitam | Inti Cerberus → aksen tosca di tanduk dan mata |
| 17 | Mimic terkutuk → sisik emas retak, gigi peti | Makhluk penjara → rantai bayangan di kaki (tanda segel) |
| 18 | Makhluk bayangan penjara → aksen abu pucat | Roh penjaga → mata beraksen pucat |
| 19 | Makhluk jiwa dunia bawah → sisik tembus cahaya samar | Makhluk mental → tanda lingkaran di dahi |
| 20 | Inti pengikut yang dibagikan balik → aksen empat warna pengikut di dada | Segel pecah → semua aksen menyatu jadi garis elemen di punggung |
| 21 | Penjaga Gerbang Es → kristal es di tanduk mahkota | Penjaga Gerbang Petir → sayap bermotif badai |
| 22 | Penjaga Gerbang Air → sirip langit biru | Penjaga Gerbang Gelap → aksen hitam tosca menyatu |
| 23 | Penjaga Gerbang ke-9 → tanduk mahkota lengkap | Inti [ANTAGONIS UTAMA] → luka bintang di dada menyala penuh |
| 24 | Inti takhta langit → aura sembilan elemen | **Dewa Naga 9.999/∞** → semua ciri melebur jadi bentuk final |

---

## 5. Arc kejatuhan: keserakahan dibayar mahal (Ep 17–20)

Satu arc penuh MC kesusahan karena dua cacatnya: **terlalu serakah dan meremehkan lawan.**

- **Ep 17 — Umpan:** MC menemukan **mimic** berbentuk peti harta penuh inti menyala. [SIDEKICK] dan pengikut memperingatkan; MC meremehkan: *"Peti kok ditakuti."* Mimic ternyata jebakan [FAKSI-ANTAGONIS]: inti terkutuk menyegel level MC (tampilan UI: `LEVEL 4.999 → TERSEGEL`), skill elemennya terkunci satu per satu. Dia tetap dapat skill kecil tiap generate (Tahan Kutukan I, dll.), tapi tidak bisa memakai skill besarnya.
- **Ep 18 — Ditangkap:** MC yang lemah ditangkap dan dipenjara untuk diambil intinya. Para pengikut yang menyelamatkannya — kekuatan yang dulu dia berikan dengan berat hati, sekarang kembali menyelamatkannya.
- **Ep 19 — Dunia bawah:** Kabur ke dunia bawah, MC terpaksa makan makhluk jiwa/roh yang poinnya kecil dan rasanya buruk, dan **membagikan poin ke pengikut dengan sukarela** untuk pertama kalinya demi bertahan. Skill: Tahan Jiwa, Tahan Mental, Berkah Master naik tier.
- **Ep 20 — Bangkit:** Segel pecah karena MC memberi, bukan mengambil — kebalikan persis dari keserakahannya. Level pulih dan melonjak melewati 5.000 ke ±7.499, evolusi Naga Badai. **Di sinilah sifatnya berubah** (lihat tabel perubahan sifat §1): sejak Level 5.000 dia lebih bijak, kritis, dan berwibawa — tidak lagi meremehkan lawan, tidak lagi pelit ke pengikutnya, dan keserakahan poinnya berubah jadi perhitungan yang dingin.

Arc ini yang membuat 4 pengikut terasa pantas mencapai 8.000–9.000: mereka bukan hadiah, mereka yang menyelamatkan master-nya.

---

## 6. SKRIP EPISODE 01 — 4 generate × 30 detik (±2 menit)

Nama semua placeholder. Dialog pendek, satu kalimat satu napas. Teks UI ditambah saat editing.

**GENERATE 01 (0:00–0:30) — Jatuh, bangun, makan pertama → skill: TAHAN API I**
Langit retak, siluet naga raksasa jatuh menembus awan abu (hanya bayangan).
[MC] (VO): "Dulu, satu kibasan ekorku membelah langit. Lalu seseorang menusukku dari belakang."
Ledakan abu. Close-up: kadal abu mungil, satu tanduk patah, membuka mata. Bersin, terpental.
[MC]: "Tubuh apa ini?! Aku terlahir kembali jadi kadal?!"
Ukiran cahaya amber menyala di dadanya. UI: `LEVEL 1 · TARGET: LEVEL 9.999`
Kumbang bara sebesar kepalanya lewat. [MC] menerkam, menelan susah payah, lidah menjulur kepanasan.
UI: `+12 PE · SKILL BARU: TAHAN API I`
[MC]: "Panas! Tapi poinnya... enak. Lagi."

**GENERATE 02 (0:30–1:00) — Sidekick + salamander → skill: SISIK BARA**
[SIDEKICK] mendarat, mencuri sisa kumbang.
[SIDEKICK]: "Makasih ya, kadal kecil."
[MC]: "Itu tiga poin milikku! ...Kamu sendiri berapa poin, ya?"
[SIDEKICK] (mundur): "Eh. Tatapanmu nggak enak."
Salamander api muda menyembur dari retakan. [MC] tidak lari — Tahan Api I membuatnya berani menembus semburan, menggigit, menelan intinya. **Evolusi kecil pertengahan episode:** sirip punggung kecil tumbuh, bergaris amber menyala.
UI: `+35 PE · SKILL BARU: SISIK BARA · EVOLUSI KECIL: SIRIP AMBER`
[MC]: "Sisikku menyala. Kurang. Masih kurang."

**GENERATE 03 (1:00–1:30) — Kalajengking bara → skill: SENGAT BARA**
Tanah bergetar. Kalajengking bara sebesar anjing muncul.
[SIDEKICK]: "LARI! Itu kalajengking bara!"
[MC] (mata berbinar): "Itu bukan kalajengking. Itu delapan puluh poin berjalan."
Sengat menghantam tanah, [MC] terlempar berasap tapi bangkit (Sisik Bara bekerja), memanjat punggungnya, menggigit pangkal sengat. Kalajengking roboh, intinya dimakan. Duri kecil tumbuh di ekor [MC].
UI: `+80 PE · LEVEL 1 → 4 · SKILL BARU: SENGAT BARA`
[SIDEKICK]: "Kamu makan kalajengking segede itu?!"
[MC]: "Dan aku masih lapar."

**GENERATE 04 (1:30–2:00) — Burung percik, pemburu, cliffhanger → skill: NAPAS PERCIK**
Burung percik menyambar makanan [SIDEKICK]. [MC] menyengatnya dengan ekor berduri barunya, memakannya, lalu bersin mengeluarkan percik api pertama.
**Evolusi kecil akhir episode:** bulu api kecil tumbuh di ujung ekornya.
UI: `+25 PE · SKILL BARU: NAPAS PERCIK · EVOLUSI KECIL: BULU PERCIK`
[MC]: "Napas api. Kecil. Tapi api."
Bayangan manusia bertopeng menutupi mereka, suara rantai. Hanya siluet.
[FAKSI-ANTAGONIS] (suara): "Ada yang berevolusi di sini. Intinya pasti masih segar."
[SIDEKICK] (berbisik): "Mereka menguliti makhluk kayak kamu."
[MC] (berbisik): "Manusia... berapa poin, ya?"
[SIDEKICK]: "FOKUS! Kita yang diburu!"
Kibasan ekor membuat badai abu, mereka kabur ke celah batu — dan menemukan gerbang batu retak berukir lambang naga. Dari baliknya, suara lama yang [MC] kenal:
[ANTAGONIS UTAMA] (suara): "Kau masih hidup?"
Mata raksasa terbuka di kegelapan gerbang. UI: `PENJAGA GERBANG 1 · LEVEL ???`
[MC] (menyeringai): "Level tanda tanya... berapa poin, ya?"
Potong hitam. **BERSAMBUNG — EPISODE 02**

### Kontinuitas akhir Episode 01
- [MC]: Level 4 · PE 152 · Skill: Tahan Api I, Sisik Bara, Sengat Bara, Napas Percik · Visual: sirip punggung bergaris amber, duri ekor kecil berbulu api, tanduk kiri patah, luka bintang. Ciri evolusi kecil aktif: Sirip Amber, Bulu Percik.
- [SIDEKICK]: tahu [MC] berevolusi dengan makan; belum tahu dia bekas Dewa Naga.
- [FAKSI-ANTAGONIS]: tahu ada makhluk berevolusi di pulau abu; belum melihat wujud [MC] jelas.
- Utang cerita: suara [ANTAGONIS UTAMA] mengenali [MC]; Penjaga Gerbang 1 terbangun.

---

## 7. STORYBOARD EPISODE 01 (4 generate × 30 detik, 9:16)

| Gen | Shot & visual | Referensi | Prompt inti | Kunci kontinuitas |
|---|---|---|---|---|
| 01 | 0–8s siluet naga jatuh di langit retak; 8–18s kadal abu bangun, bersin terpental; 18–30s ukiran amber menyala, menerkam kumbang bara, menelan kepanasan | CHAR-MC-EVO0, CHAR-KUMBANG-BARA, ENV-LANGIT, ENV-ABU | "colossal dragon silhouette falling through cracked ash sky, cut to tiny ash-grey baby lizard with one broken horn waking in volcanic ash, sneezing, then pouncing and swallowing glowing ember beetle, cartoon comedy, cinematic 3D animation, charcoal and amber palette, vertical 9:16, no text" | Dewa hanya siluet; tanduk kiri patah + luka bintang selalu terlihat |
| 02 | 0–12s [SIDEKICK] mencuri makanan, adu tatap; 12–30s salamander menyembur api, [MC] menembus semburan, makan inti, garis amber menyala di punggung | CHAR-MC-EVO0→EVO1, CHAR-SIDEKICK, CHAR-SALAMANDER, ENV-RETAKAN | "young crow stealing food from tiny lizard, fire salamander breathing flames, lizard charging through flames unharmed and eating its glowing core, amber line igniting along its back" | Mulai akhir generate ini pakai CHAR-MC-EVO1; [SIDEKICK] lebih besar dari [MC] |
| 03 | 0–10s kalajengking bara muncul, [MC] tidak lari; 10–30s sengat menghantam, [MC] terlempar berasap, memanjat, menggigit, makan inti, duri ekor tumbuh | CHAR-MC-EVO1, CHAR-SIDEKICK, CHAR-KALAJENGKING, ENV-RETAKAN | "giant ember scorpion towering over tiny lizard, lizard grinning greedily instead of running, climbing scorpion back, biting stinger, eating glowing core, small tail spines growing" | Kalajengking ±10× [MC]; sisik berasap tapi tidak terbakar |
| 04 | 0–12s burung percik disengat ekor, dimakan, [MC] bersin percik api; 12–22s bayangan pemburu bertopeng + rantai; 22–30s badai abu, gerbang berukir, mata raksasa terbuka, potong hitam | CHAR-MC-EVO1, CHAR-SIDEKICK, CHAR-BURUNG-PERCIK, CHAR-ANTAGONIS-SILUET, ENV-GERBANG | "tiny lizard stinging fire bird with spiked tail, sneezing first fire sparks, towering masked hunter silhouette looming, ash cloud escape, ancient dragon-emblem gate, colossal eye opening in darkness, cliffhanger" | Wajah antagonis tidak ditunjukkan; lambang gerbang = lambang di dada [MC] |

---

## 8. Panduan generate model Episode 01 (kamu yang generate)

### Urutan
1. **Tes gaya 1 gambar:** [MC] di environment abu. Gaya/palet cocok → gambar itu acuan semua model. Jangan generate semua model sebelum gaya dikunci.
2. **CHAR-MC-EVO0**, lalu **CHAR-MC-EVO1** (turunan: tambah garis amber + duri ekor; wajah, tanduk patah, luka bintang sama persis).
3. **CHAR-SIDEKICK**, lalu 4 makhluk Episode 01: kumbang bara, salamander api, kalajengking bara, burung percik.
4. **ENV-ABU, ENV-RETAKAN, ENV-GERBANG, ENV-LANGIT.**
5. **Siluet hemat 1 gambar tiap:** dewa naga jatuh, [ANTAGONIS] bertopeng, mata raksasa gerbang.

### Kunci gaya (tempel di akhir setiap prompt model)
```
cinematic 3D animation, semi-realistic stylized, big expressive eyes, detailed scale and ash texture, charcoal grey and glowing amber palette, volcanic ash island, dramatic rim light, vertical 9:16 composition, no text, no watermark
```
Untuk arc berikutnya, palet environment berganti mengikuti elemen (rawa hijau-ungu racun, pegunungan putih-biru es, dst.), tapi desain [MC] dan identitas visualnya tetap.

### Prompt model siap pakai
**CHAR-MC-EVO0:**
```
character sheet of a tiny baby ash lizard, ash-grey scales, one broken left horn, star-shaped scar on chest, big amber eyes, small claws, long thin tail, front view side view back view and face close-up in one sheet, neutral standing pose, plain dark background, [kunci gaya]
```
**CHAR-MC-EVO1** (pakai EVO0 sebagai referensi gambar):
```
same exact baby ash lizard character, same face same broken left horn same star chest scar, now with a glowing amber line along the back and small spines on the tail, slightly bigger body, character sheet front side back and face close-up, plain dark background, [kunci gaya]
```
**CHAR-SIDEKICK:** sesuaikan spesies pilihanmu; pola promptnya:
```
character sheet of a [spesies sidekick pilihanmu], mischievous big eyes, ash dust on body, slightly bigger than a baby lizard, front side back view, plain dark background, [kunci gaya]
```
**Makhluk Episode 01** (pola sama, ganti subjek): kumbang bara / salamander api muda / kalajengking bara raksasa / burung percik — full body, plain dark background, [kunci gaya]. Kalajengking harus terasa ±10× [MC].
**Environment** (tanpa karakter, ruang kosong cukup untuk aksi vertikal): dataran abu vulkanik / tanah retak aliran lava / gerbang batu kuno berukir lambang naga / langit retak berawan abu — [kunci gaya].

### Aturan konsistensi
- Tiap tahap evolusi = sheet sendiri (EVO0, EVO1, ...). Cerberus, Hamon, Uria, dan Poseidra juga 2 bentuk: bentuk saat bergabung dan bentuk final dewa (8.000–9.000). Sheet mereka dibuat saat arc-nya tiba (Uria Ep 04, Poseidra Ep 08, Hamon Ep 12, Cerberus Ep 16), tidak perlu semuanya di awal. Aksen warna terkunci per pengikut: Cerberus hitam + tosca, Hamon kuning petir + batu badai, Uria merah api + emas, Poseidra biru laut dalam + perak.
- Nama file = slot referensi storyboard: `CHAR-MC-EVO0.png`, `CHAR-SIDEKICK.png`, `ENV-ABU.png`, dst.
- Skala relatif dikunci per arc; [MC] membesar relatif terhadap [SIDEKICK] yang tetap adalah penanda evolusi.
- Environment, makhluk, dan skill selalu satu paket elemen yang sama (lihat peta §4).

### Checklist QC sebelum generate video
- [ ] Tes gaya 1 gambar sudah kamu setujui.
- [ ] EVO0: tanduk kiri patah + luka bintang konsisten semua sudut; EVO1 jelas individu yang sama.
- [ ] 4 makhluk Episode 01 terbaca elemennya (api/amber) tanpa teks.
- [ ] Environment tanpa karakter, cukup ruang vertikal.
- [ ] Nama file sesuai slot referensi.

---

## 9. Langkah berikutnya

Tentukan nama [MC], [SIDEKICK], dan [ANTAGONIS] kapan pun kamu siap — skrip tinggal ganti placeholder. Sambil itu, mulai dari tes gaya 1 gambar [MC] di environment abu, kirim ke sini untuk kucek, baru lanjut sheet berikutnya. Setelah model Episode 01 lengkap, kita susun prompt final 4 generate-nya, mulai dari Generate 01 sebagai tes kontinuitas.

---

## 10. Kriteria review karakter (untuk hasil generate kamu)

Setiap karakter yang kamu kirim akan kureview dengan kriteria yang sama, hasilnya: **lolos** atau **revisi** (dengan poin persis yang harus diubah dan prompt perbaikan siap pakai).

1. **Identitas visual terkunci** — MC: tanduk kiri patah, luka bintang di dada, mata amber, di semua sudut dan tahap. Pengikut: aksen warna masing-masing (Cerberus hitam+tosca, Hamon kuning petir+batu badai, Uria merah api+emas, Poseidra biru laut dalam+perak).
2. **Konsistensi sheet** — wajah, proporsi, warna, dan ciri khas sama persis di tampak depan/samping/belakang/close-up; tidak ada kaki/tanduk/ekor berlebih atau hilang.
3. **Gaya dan palet** — animasi 3D sinematik semi-realistis, mata besar ekspresif, tekstur sisik detail, palet sesuai arc elemennya.
4. **Keterbacaan elemen dan peran** — tanpa teks pun penonton langsung tahu elemen dan perannya (tank terlihat berat, healer terlihat hangat, scout terlihat ramping/senyap, tangan kanan terlihat berwibawa).
5. **Skala relatif** — ukuran antar karakter sesuai kunci per arc (Episode 01: sidekick > MC, kalajengking ±10× MC; pengikut dewa jauh lebih besar dari MC di arc awal mereka).
6. **Ciri evolusi kecil** — maksimal 3 ciri menonjol, sesuai tabel §4 untuk episode yang bersangkutan, aksen warna mengikuti elemen arc.
7. **Kebersihan teknis** — tanpa teks, watermark, jari/cakar menyatu, atau detail acak yang akan berubah-ubah saat digenerate jadi video.
8. **Orisinalitas desain** — Hamon/Uria/Poseidra terinspirasi tema elemen referensinya, tapi proporsi dan detailnya versi sendiri, tidak identik kartu aslinya.
