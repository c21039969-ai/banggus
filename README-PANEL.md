# BanggusPlay - Cara Jalan di Panel

Creator: Banggus Official
Saluran: https://whatsapp.com/channel/0029VbEuCRu1Hsq1D2Uax53T
Telegram: https://t.me/banggusss
TikTok: https://www.tiktok.com/@banggus.am.free

## Isi file
- index.js : file utama web musik (satu file)
- package.json : untuk install axios + start
- .env : setting database Turso dan port

## Cara pakai di panel (Pterodactyl / panel Node.js)
1. Upload semua file ini ke panel, lalu extract kalau bentuk zip.
2. Edit file .env, ganti token_baru_kamu dengan token Turso asli kamu:
   TURSO_DATABASE_URL=libsql://banggus-banggus.aws-ap-southeast-1.turso.io
   TURSO_AUTH_TOKEN=token_asli_kamu
3. Di Startup panel, main file / startup command:
   npm install && npm start
   atau: node index.js
4. Port mengikuti PORT dari panel. Kalau panel memberi port sendiri,
   hapus baris PORT=3000 di .env biar port panel yang dipakai.
5. Klik Start. Kalau log muncul "Database Turso terhubung sayang"
   dan "BanggusPlay jalan di panel sayang", berarti berhasil.
6. Buka alamat panel kamu (IP:port atau domain yang diarahkan ke port itu).

## Catatan
- Database liked/history/pencarian/cache tersimpan di Turso
  (tabel banggusplay_kv dibuat otomatis).
- Kalau token belum diganti, database lokal banggusplay-db.json dipakai.
- Musik multi API SoundCloud + Audius + Archive.org, tanpa iklan.
