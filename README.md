<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>موقع سارة الشخصي</title>
    <style>
        /* تصميم الخلفية بالألوان الخضراء المنعشة */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #a8ff78 0%, #78ffd6 100%);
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
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            max-width: 450px;
            width: 100%;
            text-align: center;
            backdrop-filter: blur(10px);
        }

        /* دائرة الإيموجي الوردي */
        .emoji-avatar {
            font-size: 80px; /* حجم الإيموجي */
            background-color: #ffe3ec; /* خلفية وردية لطيفة دائرية */
            width: 130px;
            height: 130px;
            line-height: 130px;
            border-radius: 50%;
            margin: 0 auto 20px auto;
            border: 4px solid #11998e;
            display: inline-block;
        }

        h1 {
            color: #11998e;
            margin: 10px 0;
            font-size: 28px;
        }

        .title {
            color: #2ab7ca;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        p {
            font-size: 16px;
            line-height: 1.6;
            color: #555;
        }

        /* أزرار التواصل باللون الأخضر */
        .social-links {
            margin-top: 30px;
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .btn {
            background-color: #11998e;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background-color: #38ef7d;
            transform: translateY(-3px);
        }
    </style>
</head>
<body>

    <div class="profile-card">
        <!-- الإيموجي الوردي اللطيف هنا بدلاً من الصورة الشخصية -->
        <div class="emoji-avatar">🌸</div>
        
        <!-- غيرت الاسم إلى سارة -->
        <h1>سارة 👋</h1>
        
        <div class="title">مكتشفة ومبرمجة المستقبل 💻</div>
        
        <p>أهلاً بك في مساحتي الخاصة على الإنترنت! أنا أتعلم تطوير المواقع حالياً، وهذا هو أول تصميم حقيقي أقوم بتخصيصه وتغيير ألوانه بنفسي.</p>
        
        <div class="social-links">
            <a href="https://github.com/sarahh201" class="btn" target="_blank">حسابي في جيت هب</a>
            <!-- يمكنك تعديل البريد الإلكتروني لاحقاً إن أردتِ -->
            <a href="mailto:sarah@example.com" class="btn">راسلني</a>
        </div>
    </div>

</body>
</html>
