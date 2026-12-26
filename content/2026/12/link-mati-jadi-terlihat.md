---
title: "Link mati yang lolos diam-diam: catatan dari satu PR kecil"
description: "Satu blok catch kosong membuat link dokumentasi yang gagal dibuka lolos tanpa pesan, dan begini cara saya menampilkannya."
date: "2026-12-26"
thumbnail: "./assets/link-mati-jadi-terlihat.png"
thumbnailWidth: 1200
thumbnailHeight: 630
thumbnailType: image/png
lang: id
translationKey: link-mati-jadi-terlihat
authors:
  - name: "Adam Mudianto"
    github: "mudiadamz"
tags:
  - learning-notes
status: ready
---

[Daftar API Lokal Indonesia](https://github.com/farizdotid/DAFTAR-API-LOKAL-INDONESIA) berisi API tentang data Indonesia atau yang dibuat oleh developer Indonesia. Repositori itu punya skrip pemeriksa, `src/check.ts`, yang membuka setiap URL dokumentasi.

Ketika membaca skrip tersebut, saya melihat bahwa URL yang salah ketik atau sudah mati tidak memunculkan pesan apa pun. Hasilnya, `bun check` tetap lolos.

## Masalahnya

Penyebabnya satu baris:

```ts
} catch (error: any) {}
```

Setiap kegagalan membuka URL ditelan oleh blok `catch` yang kosong. Status 404 memang sudah tercetak, tetapi hanya sebagai satu baris di tengah log sehingga mudah terlewat.

## Perbaikannya

URL yang gagal dibuka dan yang menjawab 404 kini dikumpulkan, lalu ditampilkan bersama di akhir output:

```ts
if (unreachable.size > 0) {
  console.warn(`\nTidak bisa dibuka (${unreachable.size}), cek lagi sebelum kirim PR:`)
  for (const line of unreachable) console.warn(`- ${line}`)
}
```

Exit code sengaja tidak saya ubah. Seandainya pemeriksaan dibuat gagal, satu link lama yang mati akan menggagalkan pull request orang lain yang tidak menyentuh link tersebut.

## Batasnya

Perubahan ini hanya memberi peringatan, jadi link mati masih bisa lolos kalau daftarnya tidak dibaca. Saat mengirim PR, saya juga baru mengujinya dengan `fetch` tiruan di Node, belum dengan `bun check` yang asli, dan hal itu saya tulis apa adanya di deskripsi PR. [PR-nya](https://github.com/farizdotid/DAFTAR-API-LOKAL-INDONESIA/pull/439) digabung pada 25 Desember 2026.

## Yang bisa Anda coba

Cari blok `catch` yang kosong di skrip pemeriksa milik proyek Anda. Skrip seperti itu bisa terlihat lolos padahal ada yang gagal. Kalau Anda memperbaikinya untuk proyek orang lain, sebutkan juga bagian yang belum Anda uji agar peninjau tahu apa yang perlu diperiksa.

## Peluang Kontribusi

Daftar link yang muncul di akhir pemeriksaan bisa Anda telusuri satu per satu. Link yang memang sudah mati dapat Anda perbaiki lewat pull request ke repositori tersebut.

Ditulis oleh [Adam Mudianto](https://mudiadamz.github.io/), developer lead.
