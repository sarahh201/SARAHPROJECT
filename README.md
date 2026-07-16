<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>موقعي الشخصي</title>
    <style>
        /* تصميم الخلفية والألوان العامة */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        /* تصميم بطاقة الموقع (الـ Card) */
        .profile-card {
            background: rgba(255, 255, 255, 0.95);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            max-width: 450px;
            width: 100%;
            text-align: center;
            backdrop-filter: blur(10px);
        }

        /* صورة الملف الشخصي الدائرية */
        .profile-img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 4px solid #764ba2;
            object-fit: cover;
            margin-bottom: 20px;
        }

        h1 {
            color: #4a148c;
            margin: 10px 0;
            font-size: 28px;
        }

        .title {
            color: #764ba2;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        p {
            font-size: 16px;
            line-height: 1.6;
            color: #555;
        }

        /* أزرار التواصل الاجتماعي */
        .social-links {
            margin-top: 30px;
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .btn {
            background-color: #764ba2;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background-color: #667eea;
            transform: translateY(-3px);
        }
    </style>
</head>
<body>

    <div class="profile-card">
        <!-- يمكنك تغيير هذه الصورة لاحقاً برابط صورتك الشخصية -->
        <img class="profile-img" src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=150" alt="الصورة الشخصية">
        
        <!-- غير اسمك هنا -->
        <h1>اSARAH 👋</h1>
        
        <!-- غير تخصصك أو ما تدرسه هنا -->
        <div class="title">مطور ويب مستقبلي 💻</div>
        
        <!-- اكتب نبذة بسيطة عنك وعن شغفك -->
        <p>أهلاً بك في مساحتي الخاصة على الإنترنت! أنا أتعلم تطوير المواقع حالياً، وهذا هو أول تصميم حقيقي أقوم بتخصيصه بنفسي باستخدام لغات الويب الأساسية.</p>
        
        <!-- أضف روابط حساباتك لتواصل الناس معك -->
        <div class="social-links">
            <a href="https://github.com" class="btn" target="_blank">جيت هب</a>
            <a href="mailto:your-email@example.com" class="btn">راسلني</a>
        </div>
    </div>

</body>
</html>
