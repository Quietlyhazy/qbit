# TradingBot by Quietlyhazy

Aplikasi web paper trading berbahasa Indonesia dengan **data pasar bursa asli**.

Versi aplikasi: **2.2** — diperbarui 5 Desember 2026.

## Akses

- Aplikasi permanen: https://quietlyhazy.github.io/tradingbot/
- Repositori: https://github.com/Quietlyhazy/tradingbot

## Sumber data asli

- **Binance Spot melalui Binance Vision** — harga terakhir, perubahan 24 jam, high/low, volume, bid/ask/spread, dan candle historis untuk indikator serta backtest.
- **WebSocket Binance** — pembaruan ticker sekitar 1 detik bila koneksi browser mendukung; polling REST 12 detik menjadi pengaman.
- **OKX Spot** — fallback otomatis bila Binance tidak dapat dijangkau.
- **Hyperliquid** — funding rate, open interest, dan mark price publik.
- **Alternative.me** — Fear & Greed Index.

Aplikasi menampilkan status LIVE/STALE, sumber aktif, waktu pembaruan WIB, dan umur data. Jika data lebih tua dari 15 detik, sinyal baru diblokir dan harga lama diberi label umur data; harga tidak diganti angka acak.

## Fitur

- Engine + Watchdog dengan kill switch
- 10 strategi yang dapat diaktifkan, diberi bobot, dan diatur parameternya
- 12 sumber data dengan label status yang jujur
- Evaluasi AI 3 tingkat: Eco, Balanced, Full
- Pipeline validasi 6 langkah
- 5 profil risiko dengan batas risiko yang dapat diedit
- Tampilan terang ala bursa kripto Indonesia yang familiar: Beranda, Market, Bot, Strategi, Sinyal, Riwayat, Sistem, dan Panduan
- Market dengan pencarian, favorit bintang, detail aset, grafik, statistik 24 jam, bid/ask/spread, sparkline dari candle historis asli, dan panel Beli/Jual paper
- Tampilan handphone khusus dengan navigasi bawah Beranda/Market/Bot/Riwayat/Lainnya, kartu aset yang mudah disentuh, dan tanpa geser tabel menyamping
- Posisi paper yang di-mark ke harga bursa asli
- Kurva ekuitas, benchmark BTC buy & hold, position sizing
- Backtest dan walk-forward memakai candle historis asli
- Panel anomali, kalibrasi confidence, meta-learning, audit log
- Ekspor CSV/JSON dan penyimpanan lokal melalui localStorage

## Peringatan risiko

Aplikasi ini adalah **paper trading**. Harga dan data pasarnya asli, tetapi saldo, sinyal, posisi, trade, dan PnL adalah simulasi. Aplikasi tidak meminta API key, tidak menyimpan kunci privat, dan tidak mengeksekusi order sungguhan. Ini bukan nasihat keuangan dan tidak menjanjikan keuntungan. Trading kripto dan derivatif berisiko tinggi dan dapat menyebabkan kehilangan seluruh modal.

## Penggunaan

Buka tautan aplikasi, pastikan status data **LIVE**, baca menu **Panduan**, pilih profil risiko, lalu gunakan Start dan Evaluasi/Simulasi Tick. Di handphone gunakan navigasi bawah. Data tersimpan di localStorage browser yang sama; ekspor CSV/JSON secara berkala sebagai cadangan.

## Aturan pembaruan

Setiap pembaruan aplikasi wajib disertai pengujian terhadap sumber bursa asli, laporan pengujian, dan pembaruan seluruh dokumen terkait: panduan di aplikasi, modul PDF/DOCX/Google Docs, dokumen Link TradingBot, README, dan salinan Google Drive.
