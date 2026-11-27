
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kiên | Website cá nhân</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #07111f;
            color: #f1f5f9;
            line-height: 1.7;
        }

        header {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 100;
            background: rgba(7, 17, 31, 0.85);
            backdrop-filter: blur(15px);
            border-bottom: 1px solid #1e334b;
        }

        nav {
            max-width: 1100px;
            margin: auto;
            padding: 18px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 25px;
            font-weight: bold;
            color: white;
        }

        .logo span {
            color: #38bdf8;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            color: #b7c7d9;
            text-decoration: none;
            transition: 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            max-width: 1100px;
            margin: auto;
            padding: 100px 25px;
            scroll-margin-top: 65px;
        }

        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
        }

        .tag {
            color: #38bdf8;
            background: #102b43;
            padding: 7px 15px;
            border-radius: 30px;
            font-size: 13px;
            margin-bottom: 25px;
        }

        h1 {
            font-size: clamp(38px, 7vw, 65px);
            line-height: 1.2;
            margin-bottom: 20px;
        }

        h1 span, h2 span {
            color: #38bdf8;
        }

        .hero p {
            max-width: 600px;
            color: #9aafc5;
            font-size: 17px;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-block;
            padding: 12px 25px;
            background: #168ac7;
            color: white;
            text-decoration: none;
            border-radius: 9px;
            transition: 0.3s;
        }

        .btn:hover {
            background: #38bdf8;
            transform: translateY(-3px);
        }

        h2 {
            font-size: 34px;
            margin-bottom: 25px;
        }

        .content {
            background: #102036;
            border: 1px solid #203953;
            border-radius: 16px;
            padding: 28px;
            color: #a9bdd1;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .card {
            background: #102036;
            border: 1px solid #203953;
            padding: 25px;
            border-radius: 15px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: #38bdf8;
        }

        .card h3 {
            color: #38bdf8;
            margin-bottom: 10px;
        }

        .card p {
            color: #9aafc5;
        }

        footer {
            text-align: center;
            padding: 30px;
            border-top: 1px solid #203953;
            color: #71869d;
        }

        @media (max-width: 600px) {
            nav {
                padding: 15px;
            }

            nav ul {
                gap: 12px;
                font-size: 12px;
            }

            .grid {
                grid-template-columns: 1fr;
            }

            section {
                padding: 80px 20px;
            }
        }
    </style>
</head>

<body>

<header>
    <nav>
        <div class="logo">KIÊN<span>.</span></div>

        <ul>
            <li><a href="#home">Trang chủ</a></li>
            <li><a href="#about">Giới thiệu</a></li>
            <li><a href="#interests">Sở thích</a></li>
        </ul>
    </nav>
</header>

<section class="hero" id="home">
    <div class="tag">WELCOME TO MY WEBSITE</div>

    <h1>Xin chào,<br>
        mình là <span>Kiên.</span>
    </h1>

    <p>
        Chào mừng bạn đến với không gian cá nhân của mình.
        Đây là nơi mình chia sẻ đôi chút về bản thân,
        sở thích và hành trình khám phá thế giới.
    </p>

    <a href="#about" class="btn">Khám phá thêm ↗</a>
</section>

<section id="about">
    <h2>Về <span>mình</span></h2>

    <div class="content">
        <p>
            Xin chào! Mình là Kiên.
            Mình yêu thích công nghệ, khám phá những điều mới
            và tìm hiểu thế giới xung quanh.
        </p>
        <p style="margin-top: 15px">
            Website này là một dự án cá nhân,
            được mình xây dựng bằng HTML, CSS và JavaScript.
        </p>
    </div>
</section>

<section id="interests">
    <h2>Sở thích <span>của mình</span></h2>

    <div class="grid">
        <div class="card">
            <h3>💻 Công nghệ</h3>
            <p>Khám phá máy tính, lập trình và công nghệ mới.</p>
        </div>

        <div class="card">
            <h3>🌍 Khám phá</h3>
            <p>Tìm hiểu các quốc gia, văn hóa và ngôn ngữ.</p>
        </div>

        <div class="card">
            <h3>📷 Nhiếp ảnh</h3>
            <p>Lưu giữ những khoảnh khắc và cảnh đẹp.</p>
        </div>

        <div class="card">
            <h3>📚 Học tập</h3>
            <p>Học thêm kiến thức và phát triển bản thân.</p>
        </div>
    </div>
</section>

<footer>
    <p>© 2026 Kiên. Made with ❤️</p>
</footer>

</body>
</html>
