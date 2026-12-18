# NEXORA MUSIC (Firebase: risky-7d3dc)

- index.html = web user. Login Google (opsional), favorit & playlist disimpan di users/<UID>.
- admin.html = panel admin aja. Login Google + role admin (admins/<UID> = true).
- database.rules.json = rules Realtime Database (berbasis UID & role).

## Setup (sekali)
1. Realtime Database > Rules: tempel isi database.rules.json > Publish.
2. Authentication > Sign-in method: Google = Enabled (udah aktif).
3. Authentication > Settings > Authorized domains: tambah `namalo.github.io`.
4. Upload index.html + admin.html ke repo, aktifin Pages.
5. Buka admin.html, login Google, salin UID yang muncul.
6. Realtime Database > Data: bikin node `admins` > `<UID lo>` = true (boolean). Pencet "Cek lagi".

## Struktur data
nexora/config  : baca semua orang, tulis admin doang
admins/<uid>   : cuma bisa diubah dari console
users/<uid>    : profile + library, cuma pemiliknya (admin bisa baca)
bans/<uid>     : admin tulis, user baca punya sendiri
