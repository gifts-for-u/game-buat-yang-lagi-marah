# Product Requirements Document (PRD)

# Game: Memanah Kebo

Version: 1.0

---

# Overview

Game ini merupakan mini web game 2 stage dengan tema lucu dan interaktif.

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

Terdapat 2 stage.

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

Next aktif.

---

## Stage 2

Prev aktif.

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

- tengah bawah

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

Bow mengarah mengikuti posisi jari.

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

Masuk ke Stage 2.

---

# Stage 2

Tidak ada gameplay memanah.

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

Stage 2

```
Normal

↓

Klik G!

↓

Kebo Sad

↓

Button pindah

↓

Button Maafin membesar

↓

Klik Maafin

↓

Kebo Love

↓

"yeyy mwaa"

↓

Delay 2 detik

↓

Popup

↓

Flowers
```

---

# Acceptance Criteria

## Stage 1

- Mobile first layout
- Bow berada di bawah
- Tap & Hold mengubah bow menjadi shoot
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

## Stage 2

- Menampilkan kebo normal
- Menampilkan message
- Tombol G! berpindah setiap diklik
- Kebo berubah menjadi sad saat G! ditekan
- Tombol "iyaa dimaafin" membesar 3px setiap klik G!
- Klik "iyaa dimaafin" mengubah kebo menjadi love
- Tulisan "yeyy mwaa" muncul
- Delay 2 detik
- Popup hadiah muncul
- Asset flowers ditampilkan

---

End of PRD