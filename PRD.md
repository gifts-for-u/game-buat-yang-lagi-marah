# Product Requirements Document (PRD)

# Game: Minigame biar ga ngambek

Version: 1.0

---

# Overview

Game ini merupakan mini web game 3 stage dengan tema lucu dan interaktif.

Target utama adalah perangkat mobile sehingga seluruh UI dan gameplay didesain menggunakan pendekatan **Mobile First**.

Desktop hanya merupakan versi responsif dari layout mobile.

Semua asset gambar tersedia pada folder:

```
/assets/
```

Developer tidak perlu membuat asset baru.

---

# Tech Stack

Gunakan hanya:

- HTML (single file)
- CSS (embedded pada tag `<style>`)
- JavaScript (embedded pada tag `<script>`)

Tidak menggunakan framework.

Tidak menggunakan build tools.

Tidak menggunakan library eksternal.

Seluruh CSS dan JS berada di dalam file HTML.

Contoh struktur:

```
index.html

<style>
...
</style>

<body>
...
</body>

<script>
...
</script>
```

---

# Responsive Strategy

## Mobile First

Ukuran utama:

390 x 844 (iPhone)

Semua ukuran menggunakan:

- vw
- vh
- rem

Hindari ukuran pixel yang besar kecuali icon kecil.

---

## Desktop

Pada desktop:

- game berada di tengah layar
- aspect ratio tetap mengikuti mobile
- background boleh memenuhi layar
- gameplay tidak berubah

---

# Asset Folder

Semua gambar berada pada:

```
assets/
```

Asset yang digunakan:

```
bow_idle.png
bow_shoot.png

arrow.png

kebo_normal.png
kebo_hit.png
kebo_sad.png
kebo_love.png

arrow_prev.png
arrow_next.png

flowers.png
```

Nama file mengikuti asset yang tersedia.

---

# Global Layout

```
--------------------------------

            Kebo

     Message (jika ada)





             Arrow

        Bow Player

--------------------------------

 Prev                     Next

--------------------------------
```

Bottom navigation selalu tampil.

---

# Stage Navigation

Terdapat 3 stage.

Navigasi dilakukan menggunakan:

```
arrow_prev
arrow_next
```

Button selalu muncul.

Persistent.

---

## Stage 1

Prev dibuat grayscale.

Next aktif (menuju Stage 2).

---

## Stage 2

Prev aktif (kembali ke Stage 1).

Next aktif (menuju Stage 3).

---

## Stage 3

Prev aktif (kembali ke Stage 2).

Next dibuat grayscale.

---

# Stage 1

## Gameplay

Player memanah kebo.

---

# Initial State

Bow:

```
bow_idle
```

Kebo:

```
kebo_normal
```

Posisi:

Bow

- tengah bawah (agak naik ke atas untuk ruang membidik/pulling)

Hint Text:

- "Tembak kebonya sayang <3" (posisi di tengah layar)

Kebo

- tengah atas

---

# Bow Control

Player melakukan:

Tap and Hold.

Selama ditekan:

```
bow_idle
↓

bow_shoot
```

Bow mengarah secara terbalik (inverted control / slingshot mode) terhadap posisi jari.

- Tap/klik di bawah bow -> mengarah ke atas
- Tap/klik di kanan bow -> mengarah ke kiri
- Tap/klik di kiri bow -> mengarah ke kanan

Tidak perlu animasi rumit.

Cukup rotasi.

---

Saat dilepas:

```
bow_shoot

↓

bow_idle
```

Sekaligus membuat arrow baru.

---

# Arrow

Arrow menggunakan:

```
arrow
```

Arrow bergerak lurus sesuai arah terakhir bow.

Arrow memiliki collision dengan kebo.

Arrow hilang jika:

- keluar layar
- mengenai kebo

---

# Hit Detection

Jika arrow mengenai kebo:

```
kebo_normal

↓

kebo_hit
```

Arrow menghilang.

Hit counter bertambah.

---

# Hit Reaction

Saat hit terjadi muncul text random.

Pilihan:

```
ouch

aw

aduh

eh kena
```

Lokasi text random di sekitar kebo.

Contoh:

atas

kanan

kiri

bawah

Offset random ±40px.

Text muncul dengan fade out.

Durasi sekitar 1 detik.

---

# Delay

Setelah hit:

delay:

```
2 detik
```

baru:

```
kebo_hit

↓

kebo_normal
```

---

# Reposition

Bersamaan dengan kembali menjadi normal.

Kebo dipindahkan ke posisi baru.

Posisi:

Random.

Area:

sekitar bagian atas layar.

Contoh:

```
20% - 80% width

10% - 35% height
```

Kebo tidak bergerak.

Tidak memiliki animasi berjalan.

Hanya berpindah posisi.

Tujuannya agar pemain harus membidik ulang.

---

# Hit Counter

Setiap hit:

```
hitCount++
```

---

Jika

```
hitCount >= 10
```

Munculkan popup.

---

# Popup

Judul:

```
udah lega belum?

kalo belum lanjut panah2in aja kebonya,

kalo udah lanjut ke stage selanjutnya
```

Button:

```
lanjut panah

next stage
```

---

## Lanjut Panah

Popup ditutup.

Game dilanjutkan.

Counter tetap.

---

## Next Stage

Masuk ke Stage 2 (Game Snake).

---

# Stage 2 (Game Snake)

## Gameplay & Objective

Player mengontrol ular untuk memakan makanan sampai minimal 10 kali.

---

# Initial State (Stage 2)

Ular:
- Posisi awal di tengah area bermain.
- Memiliki panjang awal tertentu (misalnya 3 segment).

Hint Text:
- "Bantuin uler nya makan sayang <3" (posisi di bawah tombol kontrol arrow, bukan di tengah layar)

Makanan (Food):
- Muncul secara acak di area pergerakan ular.

---

# Snake Controls

Player menggunakan kontrol navigasi tombol arrow (atas, bawah, kiri, kanan) yang terletak di bagian bawah layar (area yang sama dengan kontrol bow pada Stage 1):

- Tombol Arrow Atas (▲)
- Tombol Arrow Bawah (▼)
- Tombol Arrow Kiri (◄)
- Tombol Arrow Kanan (►)

Fungsi:
- Menentukan arah pergerakan ular.
- Ular bergerak secara kontinyu sesuai arah aktif terakhir.
- Kontrol mencegah gerakan balik 180° langsung (misal: saat bergerak ke kanan, menekan kiri tidak akan membalikkan uler secara instan).

---

# Mechanics & Food Collision

- Kepala ular mengenai makanan:
  - Makanan menghilang dan respawn di lokasi random baru.
  - Panjang tubuh ular bertambah 1 segment.
  - Counter makanan dimakan bertambah (`foodCount++`).
- Perbatasan Dinding (Wrap Around):
  - Ular yang melewati batas keempat ujung layar akan menembus dan muncul dari sisi berlawanan (wrap around).
- Tabrakan Tubuh Sendiri:
  - Jika ular menabrak tubuh sendiri, posisi ular di-reset ke posisi awal tanpa mengulang stage/counter.
- Kecepatan Pergerakan:
  - Diperlambat sedikit (sekitar 200ms per tick) agar pergerakan nyaman dikontrol.

---

# Food Counter & Popup Trigger

Setiap kali makanan dimakan:

```
foodCount++
```

Jika:

```
foodCount >= 10
```

Munculkan popup.

---

# Popup (Stage 2)

Teks Popup:

```
yeyy ulernya udah panjang
karena kamu udah bantu ulernya jadi panjang di next stage ada hadiah buat kamu (atau kamu masih mau kasih makan ulernya?)
```

Button:

```
lanjut kasih makan

next stage
```

---

## Lanjut Kasih Makan

Popup ditutup.

Game Snake dilanjutkan.

Counter & pergerakan ular tetap berjalan.

---

## Next Stage

Masuk ke Stage 3.

---

# Stage 3 (Minta Maaf & Hadiah)

Tidak ada gameplay memanah maupun snake.

---

# Initial State

Kebo:

```
kebo_normal
```

---

# Message

Posisi:

tengah layar.

Isi:

```
aku minta maaff sayangg,

aku dimaafin ngga?
```

---

# Buttons

Di bawah message terdapat:

```
G!

iyaa dimaafin
```

---

# Tombol G!

Saat ditekan:

Button berpindah posisi secara random.

Masih berada di area sekitar message.

Tidak keluar layar.

---

Sekaligus:

```
kebo_normal

↓

kebo_sad
```

---

Setiap tombol G! ditekan:

Button

```
iyaa dimaafin
```

bertambah besar.

Increment:

```
3px
```

setiap klik.

Tidak terlalu besar.

---

# Tombol Iyaa Dimaafin

Saat ditekan:

```
kebo_sad

↓

kebo_love
```

atau

```
kebo_normal

↓

kebo_love
```

jika belum pernah menekan G!.

---

Di dekat kebo muncul text:

```
yeyy mwaa
```

Durasi:

2 detik.

---

Setelah 2 detik.

Munculkan popup.

---

Popup

Isi:

```
karena dimaafin

ini buat kamu
```

Di bawah text tampil gambar:

```
flowers
```

Menggunakan asset:

```
flowers.png
```

Popup cukup memiliki tombol:

```
close
```

---

# Animations

Gunakan animasi sederhana.

Disarankan:

Fade

Scale

Transform

Transition

Tidak perlu library animasi.

---

# Collision

Gunakan bounding box sederhana.

Tidak perlu physics engine.

---

# Sound

Opsional.

Tidak wajib.

---

# File Structure

```
/
│
├── index.html
│
└── assets/
      bow_idle.png
      bow_shoot.png
      arrow.png

      kebo_normal.png
      kebo_hit.png
      kebo_sad.png
      kebo_love.png

      arrow_prev.png
      arrow_next.png

      flowers.png
```

---

# State Diagram

Stage 1

```
Idle

↓

Tap Hold

↓

Bow Shoot

↓

Release

↓

Arrow Spawn

↓

Hit?

↓

No → Arrow hilang

↓

Yes

↓

Kebo Hit

↓

Text Random

↓

Delay 2 detik

↓

Kebo Normal

↓

Random Position

↓

Hit Count++

↓

>=10 ?

↓

Popup

↓

Next Stage
```

---

Stage 2 (Game Snake)

```
Start Stage 2
│
├─► Tampil Hint: "Bantuin uler nya makan sayang <3"
│
├─► Controls: Arrow Atas / Bawah / Kiri / Kanan (di bottom control area)
│
├─► Ular Bergerak & Makan Makanan
│     │
│     ├─► Kena Makanan ──► Panjang Uler++ & foodCount++ ──► Respawn Makanan
│     └─► Kena Dinding/Tubuh ──► Reset Posisi Ular
│
└─► foodCount >= 10 ?
      │
      └─► Popup Stage 2:
            "yeyy ulernya udah panjang
            karena kamu udah bantu ulernya jadi panjang di next stage ada hadiah buat kamu (atau kamu masih mau kasih makan ulernya?)"
            │
            ├─► "lanjut kasih makan" ──► Tutup Popup & Lanjut Game
            └─► "next stage" ─────────► Masuk ke Stage 3
```

---

Stage 3 (Minta Maaf & Hadiah)

```
Normal
│
├─► Klik G! ──► Kebo Sad, Tombol Pindah, Tombol Maafin Membesar (+3px)
│
└─► Klik Maafin ──► Kebo Love ──► "yeyy mwaa" (2 detik) ──► Popup Hadiah (Flowers)
```

---

# Acceptance Criteria

## Stage 1

- Mobile first layout
- Bow berada di bawah
- Tap & Hold mengubah bow menjadi shoot
- Kontrol bow bersifat inverted (slingshot mode: tap bawah mengarah ke atas, tap kanan mengarah ke kiri)
- Release menembakkan arrow
- Arrow mengikuti arah bow
- Arrow dapat mengenai kebo
- Kebo berubah menjadi hit
- Text random muncul
- Delay 2 detik
- Kebo kembali normal
- Posisi kebo random
- Setelah 10 hit muncul popup
- Next Stage berfungsi

---

## Stage 2 (Game Snake)

- Navigation: Prev ke Stage 1, Next ke Stage 3.
- Hint text: "Bantuin uler nya makan sayang <3" (terletak di bawah tombol kontrol arrow).
- Kontrol arrow (atas, bawah, kiri, kanan) terletak di posisi bottom control area (sama seperti lokasi bow Stage 1).
- Pergerakan ular responsif terhadap input tombol arrow.
- Makanan spawn secara acak di arena game.
- Setiap memakan makanan, tubuh ular memanjang dan score/food counter bertambah.
- Ketika foodCount mencapai 10:
  - Pop up muncul dengan teks:
    "yeyy ulernya udah panjang\nkarena kamu udah bantu ulernya jadi panjang di next stage ada hadiah buat kamu (atau kamu masih mau kasih makan ulernya?)"
  - Memiliki tombol "lanjut kasih makan" (menutup popup dan melanjutkan game).
  - Memiliki tombol "next stage" (berpindah ke Stage 3).

---

## Stage 3 (Minta Maaf & Hadiah)

- Navigation: Prev ke Stage 2, Next disabled/grayscale.
- Menampilkan kebo normal.
- Menampilkan message.
- Tombol G! berpindah setiap diklik.
- Kebo berubah menjadi sad saat G! ditekan.
- Tombol "iyaa dimaafin" membesar 3px setiap klik G!
- Klik "iyaa dimaafin" mengubah kebo menjadi love.
- Tulisan "yeyy mwaa" muncul.
- Delay 2 detik.
- Popup hadiah muncul.
- Asset flowers ditampilkan.

---

End of PRD