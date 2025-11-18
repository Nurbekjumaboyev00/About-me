# About-me



<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nurbek Jumaboyev Portfolio</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0c0c0c;
            color: #fff;
        }

        /* HEADER */
        header {
            text-align: center;
            padding: 70px 20px;
            background: linear-gradient(120deg, #007bff, #9013fe);
            animation: headerAnim 4s infinite alternate;
            background-size: 200% 200%;
        }

        @keyframes headerAnim {
            0% { background-position: left top; }
            100% { background-position: right bottom; }
        }

        h1 {
            font-size: 50px;
            margin: 0;
            animation: fadeInDown 1.5s ease;
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        p.subtitle {
            font-size: 22px;
            opacity: 0.9;
            margin-top: 10px;
        }

        /* SECTIONS */
        section {
            max-width: 1000px;
            margin: 50px auto;
            padding: 20px;
            animation: fadeUp 1.3s ease;
        }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h2 {
            text-align: center;
            font-size: 35px;
            color: #1e90ff;
        }

        .text-center {
            text-align: center;
        }

        /* ABOUT */
        .about p {
            line-height: 1.7;
            font-size: 18px;
        }

        /* SERVICES */
        .services {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-top: 30px;
        }

        .service-box {
            width: 300px;
            background: #141414;
            padding: 25px;
            margin: 10px;
            border-radius: 12px;
            border: 1px solid #2a2a2a;
            transition: 0.3s;
        }

        .service-box:hover {
            transform: scale(1.05);
            border-color: #1e90ff;
        }

        /* PROJECTS */
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .project {
            background: #141414;
            padding: 20px;
            border-radius: 12px;
            border: 1px solid #333;
            transition: 0.3s;
        }

        .project:hover {
            transform: scale(1.05);
            border-color: #8a2be2;
        }

        /* CONTACT FORM */
        .contact-form {
            background: #151515;
            padding: 25px;
            border-radius: 12px;
            border: 1px solid #2a2a2a;
            max-width: 600px;
            margin: auto;
        }

        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            background: #0c0c0c;
            border: 1px solid #333;
            color: white;
            border-radius: 8px;
            font-size: 16px;
        }

        button {
            background: #007bff;
            color: white;
            border: none;
            padding: 12px 22px;
            font-size: 18px;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.3s;
            width: 100%;
        }

        button:hover {
            background: #8a2be2;
            transform: scale(1.05);
        }

        footer {
            text-align: center;
            padding: 20px;
            color: #aaa;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Nurbek Jumaboyev</h1>
        <p class="subtitle">Frontend Developer | Web Dizayner | UI/UX Yaratish</p>
    </header>

    <!-- ABOUT -->
    <section class="about">
        <h2>Men haqimda</h2>
        <p>
            Men — Nurbek Jumaboyev. Hozirda Frontend Development yo‘nalishida ishlayman. 
            HTML, CSS, JavaScript hamda zamonaviy dizayn standartlari asosida web saytlar yarataman.  
            Mening maqsadim — mijozlarga sifatli, chiroyli va tezkor web loyihalar taqdim etish.
        </p>
    </section>

    <!-- SERVICES -->
    <section>
        <h2>Xizmatlar</h2>
        <div class="services">
            <div class="service-box">
                <h3>🔹 Web Dizayn</h3>
                <p>Siz uchun zamonaviy, minimalist va professional sayt dizaynini yaratib beraman.</p>
            </div>

            <div class="service-box">
                <h3>🔹 Frontend Development</h3>
                <p>HTML, CSS, JS asosida to‘liq ishlaydigan web saytlar tayyorlab beraman.</p>
            </div>

            <div class="service-box">
                <h3>🔹 Landing Page</h3>
                <p>Marketing uchun yuqori sifatli landing sahifalar yarataman.</p>
            </div>
        </div>
    </section>

    <!-- PROJECTS -->
    <section>
        <h2>Loyihalarim</h2>
        <div class="projects">

            <div class="project">
                <h3>🎯 Portfolio Website</h3>
                <p>Shaxsiy portfolio — zamonaviy animatsiya va responsive dizayn bilan.</p>
            </div>

            <div class="project">
                <h3>🎯 Online Kurs Sahifa</h3>
                <p>Talabalar uchun kurslar ko‘rsatadigan professional sayt.</p>
            </div>

            <div class="project">
                <h3>🎯 Restoran Menu Sayti</h3>
                <p>Ovqatlanish joylari uchun chiroyli va funksional menu sahifa.</p>
            </div>

        </div>
    </section>

    <!-- CONTACT -->
    <section>
        <h2>Aloqa</h2>
        <div class="contact-form">
            <input type="text" placeholder="Ismingiz">
            <input type="email" placeholder="Email manzil">
            <textarea rows="5" placeholder="Xabar matni..."></textarea>
            <button>Yuborish</button>
        </div>
    </section>

    <footer>
        © 2025 Nurbek Jumaboyev — Barcha huquqlar himoyalangan
    </footer>

</body>
</html>
