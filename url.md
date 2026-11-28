<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Winter Project | by heysaka</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 40px 30px;
            max-width: 450px;
            width: 100%;
            text-align: center;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
            position: relative;
            overflow: hidden;
        }

        /* Efek garis glowing di atas */
        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, #00f2fe, #4facfe, #00f2fe);
            background-size: 200% 100%;
            animation: glowing 3s linear infinite;
        }

        @keyframes glowing {
            0% { background-position: 0 0; }
            100% { background-position: 200% 0; }
        }

        /* Icon Besar */
        .profile-icon {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #4facfe;
            padding: 3px;
            margin-bottom: 20px;
            box-shadow: 0 0 20px rgba(79, 172, 254, 0.5);
        }

        h1 {
            font-size: 26px;
            font-weight: 600;
            margin-bottom: 5px;
            background: linear-gradient(to right, #00f2fe, #4facfe);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .creator {
            font-size: 14px;
            color: #aaa;
            margin-bottom: 25px;
        }

        /* Kotak Bahasa */
        .lang-box {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 30px;
        }

        .lang-box span {
            font-size: 14px;
            color: #ccc;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .flag {
            font-size: 18px;
        }

        /* Tombol */
        .btn-group {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 15px;
            border-radius: 12px;
            text-decoration: none;
            font-weight: 600;
            font-size: 16px;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }

        .btn-primary {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: #000;
            box-shadow: 0 5px 15px rgba(79, 172, 254, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(79, 172, 254, 0.6);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }

        /* Footer */
        .footer {
            margin-top: 30px;
            font-size: 12px;
            color: #666;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 5px;
        }
    </style>
</head>
<body>

    <div class="card">
        <!-- Icon Besar -->
        <img src="https://ganga--link--ghhzdp9sv8hk.code.run/i/w65pxyjvge.jpg" alt="Winter Project Icon" class="profile-icon">

        <!-- Judul & Creator -->
        <h1>❄️ Winter Project</h1>
        <p class="creator">Created by <a href="https://t.me/heysaka" target="_blank" style="color: #4facfe; text-decoration: none;">heysaka</a></p>

        <!-- Teks 2 Bahasa -->
        <div class="lang-box">
            <span><span class="flag">🇬🇧</span> Welcome to my project!</span>
            <span><span class="flag">🇮🇩</span> Selamat datang di proyek saya!</span>
        </div>

        <!-- Tombol -->
        <div class="btn-group">
            <a href="http://sie.pterodactyl.cloud:2436" target="_blank" class="btn btn-primary">
                <i class="fa-solid fa-rocket"></i> Open Panel / Buka Panel
            </a>
            
            <a href="https://github.com/56saka" target="_blank" class="btn btn-secondary">
                <i class="fa-brands fa-github"></i> GitHub Profile
            </a>
            
            <a href="https://t.me/heysaka" target="_blank" class="btn btn-secondary">
                <i class="fa-brands fa-telegram"></i> Telegram Developer
            </a>
        </div>

        <!-- Footer Bintang -->
        <div class="footer">
            <i class="fa-solid fa-star" style="color: #f1c40f;"></i>
            <span>Stay awesome!</span>
            <i class="fa-solid fa-star" style="color: #f1c40f;"></i>
        </div>
    </div>

</body>
</html>
