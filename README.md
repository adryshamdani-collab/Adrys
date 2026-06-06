<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Digital Elit</title>
    <style>
        /* --- DESAIN UNDANGAN (NAVY & GOLD) --- */
        * {
            margin: 0;
            padding: 0;
            box-shadow: border-box;
            font-family: 'Georgia', serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: #0a192f; /* Biru Navy Gelap */
            color: #e2e8f0;
            text-align: center;
        }

        /* Halaman Cover / Buka Undangan */
        .cover {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle, #112240 0%, #0a192f 100%);
            padding: 20px;
        }

        .cover h1 {
            font-size: 38px;
            color: #f7d070; /* Warna Emas */
            margin-bottom: 10px;
            letter-spacing: 2px;
        }

        .cover p {
            font-style: italic;
            margin-bottom: 30px;
            color: #8892b0;
        }

        .btn-open {
            padding: 12px 30px;
            background-color: #f7d070;
            color: #0a192f;
            border: none;
            border-radius: 25px;
            font-weight: bold;
            font-size: 16px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(247, 208, 112, 0.4);
            transition: 0.3s;
        }

        .btn-open:hover {
            transform: scale(1.05);
            background-color: #fff;
        }

        /* Konten Utama (Disumputkeun méméh diklik) */
        .main-content {
            display: none;
            padding: 60px 20px;
            max-width: 600px;
            margin: 0 auto;
        }

        .section {
            margin-bottom: 60px;
            padding: 30px 20px;
            background: #112240;
            border-radius: 15px;
            border: 1px solid #1e3a8a;
        }

        h2 {
            color: #f7d070;
            font-size: 28px;
            margin-bottom: 20px;
        }

        .nama-pengantin {
            font-size: 24px;
            font-weight: bold;
            margin: 15px 0;
            color: #fff;
        }

        /* Countdown Timer */
        .timer-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }

        .timer-box {
            background: #0a192f;
            padding: 15px;
            border-radius: 10px;
            min-width: 70px;
            border: 1px solid #f7d070;
        }

        .timer-box span {
            display: block;
            font-size: 22px;
            font-weight: bold;
            color: #f7d070;
        }

        /* Rekening / Amplop */
        .rekening-box {
            background: #0a192f;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            border: 1px dashed #f7d070;
        }
    </style>
</head>
<body>

    <div class="cover" id="cover-page">
        <p>THE WEDDING OF</p>
        <h1>Sultan & Sang Ratu</h1>
        <p>Kepada Yth: Bapak/Ibu/Saudara/i</p>
        <button class="btn-open" onclick="bukaUndangan()">Buka Undangan 💌</button>
    </div>

    <div class="main-content" id="isi-undangan">
        
        <div class="section">
            <h2>Mempelai</h2>
            <p>Maha Suci Allah yang telah menciptakan makhluk-Nya berpasang-pasangan. Dengan mohon rahmat-Mu ya Allah, kami bermaksud menikahkan putra-putri kami:</p>
            
            <div class="nama-pengantin">Sultan Hadi Ningrat, S.T.</div>
            <p style="color: #8892b0;">Putra dari Bpk. Hadi & Ibu Ningrat</p>
            
            <div style="font-size: 28px; margin: 15px 0; color: #f7d070;">&</div>
            
            <div class="nama-pengantin">Siti Ratu Nurjanah, S.Kom.</div>
            <p style="color: #8892b0;">Putri dari Bpk. Nur & Ibu Janah</p>
        </div>

        <div class="section">
            <h2>Waktu & Acara</h2>
            <p><b>Akad Nikah:</b> Minggu, 12 Juli 2026<br>Pukul: 08.00 WIB - Selesai</p>
            <br>
            <p><b>Resepsi:</b> Minggu, 12 Juli 2026<br>Pukul: 11.00 WIB - Selesai</p>
            
            <div class="timer-container">
                <div class="timer-box"><span id="days">00</span>Hari</div>
                <div class="timer-box"><span id="hours">00</span>Jam</div>
                <div class="timer-box"><span id="minutes">00</span>Menit</div>
                <div class="timer-box"><span id="seconds">00</span>Detik</div>
            </div>
        </div>

        <div class="section">
            <h2>Lokasi Acara</h2>
            <p><b>Gedung Elit Serbaguna Bandung</b></p>
            <p style="color: #8892b0; font-size: 14px; margin-bottom: 20px;">Jl. Asia Afrika No. 123, Kota Bandung</p>
            <button class="btn-open" onclick="window.open('https://maps.google.com')">Buka Google Maps 📍</button>
        </div>

        <div class="section">
            <h2>Amplop Digital</h2>
            <p>Doa restu Anda adalah karunia terindah, namun jika ingin memberikan tanda kasih, silakan melalui:</p>
            <div class="rekening-box">
                <p><b>Bank BCA</b></p>
                <p style="font-size: 20px; color: #f7d070; margin: 5px 0;">123-456-7890</p>
                <p>a.n. Sultan Hadi</p>
            </div>
        </div>

    </div>

    <script>
        // Fungsi Buka Undangan
        function bukaUndangan() {
            document.getElementById('cover-page').style.display = 'none';
            const isi = document.getElementById('isi-undangan');
            isi.style.display = 'block';
        }

        // Hitung Mundur ka 12 Juli 2026
        const targetDate = new Date("July 12, 2026 08:00:00").getTime();

        const countdown = setInterval(function() {
            const now = new Date().getTime();
            const distance = targetDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("days").innerText = days;
            document.getElementById("hours").innerText = hours;
            document.getElementById("minutes").innerText = minutes;
            document.getElementById("seconds").innerText = seconds;

            if (distance < 0) {
                clearInterval(countdown);
                document.getElementById("days").innerText = "00";
            }
        }, 1000);
    </script>

</body>
</html>
