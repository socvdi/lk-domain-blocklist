# Daftar block domain (SOC)

File `domain-blocklist.txt` dibaca FortiGate sebagai threat feed tipe Domain Name.

## Aturan isi
- Satu domain per baris, tanpa http, tanpa path, tanpa komentar.
- Domain dan subdomain ditulis dua baris: `contoh.com` dan `*.contoh.com`.
- Hanya tim SOC yang boleh mengubah. Alasan dan nomor tiket ditulis di pesan commit.
- Jangan masukkan domain layanan umum (Microsoft, Google, Apple, CDN) tanpa persetujuan customer.
- Salah block: hapus barisnya, commit, lalu tunggu FortiGate menarik ulang.
- Jangan simpan token, password, IP internal, atau data customer di repo ini.
