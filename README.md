# QBit by Quietlyhazy

Aplikasi web paper trading dan analisis chart berbahasa Indonesia dengan **data pasar bursa asli**. QBit adalah nama baru aplikasi yang sebelumnya bernama TradingBot.

Versi aplikasi: **3.1** — diperbarui 5 Desember 2026.

## Akses

- Aplikasi permanen: https://quietlyhazy.github.io/qbit/
- Repositori: https://github.com/Quietlyhazy/qbit

## Sumber data asli

- **Binance Spot melalui Binance Vision** — harga terakhir, perubahan 24 jam, high/low, volume, bid/ask/spread, dan candle OHLC historis.
- **WebSocket Binance** — pembaruan ticker sekitar 1 detik bila koneksi browser mendukung; polling REST menjadi pengaman.
- **OKX Spot** — fallback otomatis bila Binance tidak dapat dijangkau.
- **Hyperliquid** — funding rate, open interest, dan mark price publik.
- **Alternative.me** — Fear & Greed Index.

Status LIVE/STALE, sumber aktif, waktu pembaruan WIB, dan umur data ditampilkan. Data lebih tua dari 15 detik memblokir sinyal baru; harga tidak diganti angka acak.

## Logo

Logo resmi QBit adalah opsi B pilihan Charlie: huruf Q cincin orbit kuantum garis tipis biru-cyan dengan satu titik cahaya cyan dan ekor diagonal di atas latar navy — futuristik, simple, dan elegan. Logo dipakai di header, favicon, dan panduan aplikasi.

## Fitur chart v3.0

- Candlestick OHLC asli, Hollow, Garis, Step Line, Area, Baseline, Bar OHLC, Column, dan Heikin Ashi
- Timeframe 1 menit, 5 menit, 15 menit, 1 jam, 4 jam, 1 hari, dan 1 minggu
- Volume, garis harga terakhir, crosshair dan readout Open/High/Low/Close
- Indikator SMA, EMA, Bollinger Bands, VWAP, RSI, Stochastic, MACD, ATR, dan OBV
- Alat gambar garis tren, horizontal, Fibonacci, kotak, teks, ukur, dan posisi long/short
- Alert harga, screener, heatmap, perbandingan aset, replay candle, dan multi-panel 1/2/4
- Layout bernama, pemulihan hash URL, layar penuh, ekspor PNG chart dan CSV candle
- Ringkasan simbol, performa, sinyal teknis, dan musiman dari klines asli
- Tampilan handphone khusus dengan navigasi bawah dan kontrol chart ringkas

## Fitur paper trading

- Engine + Watchdog dengan kill switch
- 10 strategi, evaluasi AI 3 tingkat, pipeline validasi 6 langkah, dan 5 profil risiko
- Posisi paper yang di-mark ke harga bursa asli
- Backtest dan walk-forward memakai candle historis asli
- Panel anomali, kalibrasi confidence, meta-learning, audit log, ekspor/impor
- Penyimpanan lokal melalui localStorage; data lama tetap terbaca setelah pergantian nama

## Batasan

QBit bukan produk atau afiliasi TradingView maupun Indodax. Tidak ada komunitas/ide publik, Pine Script, berita berlisensi, sinkronisasi cloud/akun, atau integrasi broker. Alert bekerja selama halaman terbuka.

## Peringatan risiko

QBit adalah **paper trading**. Harga dan data pasarnya asli, tetapi saldo, sinyal, posisi, trade, dan PnL adalah simulasi. Aplikasi tidak meminta API key, tidak menyimpan kunci privat, dan tidak mengeksekusi order sungguhan. Ini bukan nasihat keuangan dan tidak menjanjikan keuntungan. Trading kripto berisiko tinggi dan dapat menyebabkan kehilangan seluruh modal.

## Aturan pembaruan

Setiap pembaruan aplikasi wajib disertai pengujian terhadap sumber bursa asli, laporan pengujian, dan pembaruan seluruh dokumen terkait: panduan di aplikasi, modul PDF/DOCX/Google Docs, dokumen Link QBit, README, dan salinan Google Drive.
