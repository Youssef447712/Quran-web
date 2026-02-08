<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Peace of Life - Quran</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        body { font-family: Arial, sans-serif; }
        .bg-primary { background-color: #008000 !important; }
        .bg-secondary { background-color: #800000 !important; }
        .hero { background-image: url('https://images.unsplash.com/photo-1506905925346-21bda4d32df4?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80'); background-size: cover; background-position: center; }
        .verse { padding: 10px; border-bottom: 1px solid #ddd; }
        .verse.active { background-color: #f0f0f0; }
        .page { display: none; }
        .page.active { display: block; }
        .gallery img { width: 100%; height: 200px; object-fit: cover; margin-bottom: 10px; }
    </style>
</head>
<body>
    <!-- Header with Contact -->
    <header class="bg-primary text-white py-3">
        <div class="container">
            <div class="row">
                <div class="col-md-8">
                    <h1>Peace of Life - Quran</h1>
                    <p>موقع تعلم حفظ القرآن عن بعد مع الشيخ يوسف بوظهر</p>
                </div>
                <div class="col-md-4 text-end">
                    <p><i class="fas fa-phone"></i> 0773357589<br>
                    <i class="fas fa-envelope"></i> rben49591@gmail.com<br>
                    <i class="fas fa-map-marker-alt"></i> المغرب</p>
                </div>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-secondary">
        <div class="container">
            <a class="navbar-brand" href="#home">القائمة</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item"><a class="nav-link" href="#home" onclick="showPage('home')">الرئيسية</a></li>
                    <li class="nav-item"><a class="nav-link" href="#about" onclick="showPage('about')">عني</a></li>
                    <li class="nav-item"><a class="nav-link" href="#quran" onclick="showPage('quran')">القرآن الكريم</a></li>
                    <li class="nav-item"><a class="nav-link" href="#gallery" onclick="showPage('gallery')">المعرض</a></li>
                    <li class="nav-item"><a class="nav-link" href="#knowledge" onclick="showPage('knowledge')">المعرفة الإسلامية</a></li>
                    <li class="nav-item"><a class="nav-link" href="#register" onclick="showPage('register')">التسجيل</a></li>
                    <li class="nav-item"><a class="nav-link" href="#login" onclick="showPage('login')">تسجيل الدخول</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Pages -->
    <div id="home" class="page active">
        <!-- Hero Section -->
        <section class="hero bg-primary text-white text-center py-5">
            <div class="container">
                <h2>تعلم حفظ القرآن عن بعد</h2>
                <p>دروس شخصية مع الشيخ يوسف بوظهر، مع الوصول إلى تلاوات الشيخ ياسر الدوسري.</p>
                <a href="#register" onclick="showPage('register')" class="btn btn-secondary btn-lg">سجل الآن</a>
                <a href="#quran" onclick="showPage('quran')" class="btn btn-outline-light btn-lg ms-2">استمع إلى القرآن</a>
            </div>
        </section>
        <!-- Key Information -->
        <section class="py-5">
            <div class="container">
                <div class="row">
                    <div class="col-md-4">
                        <h3>دروس فردية</h3>
                        <p>برامج مخصصة للحفظ عن بعد.</p>
                    </div>
                    <div class="col-md-4">
                        <h3>تلاوات أصيلة</h3>
                        <p>استمع إلى تلاوات الشيخ ياسر الدوسري.</p>
                    </div>
                    <div class="col-md-4">
                        <h3>معرفة إسلامية</h3>
                        <p>تعلم الأحاديث والأذكار.</p>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <div id="about" class="page">
        <section class="py-5">
            <div class="container">
                <div class="row">
                    <div class="col-md-4">
                        <img src="https://images.unsplash.com/photo-1585036156171-384164a8c675?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80" alt="صورة الشيخ يوسف" class="img-fluid">
                    </div>
                    <div class="col-md-8">
                        <h2>الشيخ يوسف بوظهر</h2>
                        <p>معلم قرآن متخصص في الحفظ عن بعد. حاصل على إجازة في القراءات العشر، وخبرة 10 سنوات في التعليم.</p>
                        <p>المؤهلات: إجازة في القراءات، شهادة في الشريعة الإسلامية.</p>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <div id="quran" class="page">
        <section class="py-5">
            <div class="container">
                <h2 class="text-center mb-4">القرآن الكريم - تلاوة الشيخ ياسر الدوسري</h2>
                <p class="text-center">اختر سورة للاستماع إلى التلاوة الكاملة للقرآن بصوت الشيخ ياسر الدوسري (إمام المسجد الحرام).</p>
                <div class="mb-3">
                    <label for="surah-select" class="form-label">اختر السورة:</label>
                    <select id="surah-select" class="form-select">
                        <option value="1">سورة الفاتحة</option>
                        <option value="2">سورة البقرة</option>
                        <option value="3">سورة آل عمران</option>
                        <option value="4">سورة النساء</option>
                        <option value="5">سورة المائدة</option>
                        <option value="6">سورة الأنعام</option>
                        <option value="7">سورة الأعراف</option>
                        <option value="8">سورة الأنفال</option>
                        <option value="9">سورة التوبة</option>
                        <option value="10">سورة يونس</option>
                        <option value="11">سورة هود</option>
                        <option value="12">سورة يوسف</option>
                        <option value="13">سورة الرعد</option>
                        <option value="14">سورة إبراهيم</option>
                        <option value="15">سورة الحجر</option>
                        <option value="16">سورة النحل</option>
                        <option value="17">سورة الإسراء</option>
                        <option value="18">سورة الكهف</option>
                        <option value="19">سورة مريم</option>
                        <option value="20">سورة طه</option>
                        <option value="21">سورة الأنبياء</option>
                        <option value="22">سورة الحج</option>
                        <option value="23">سورة المؤمنون</option>
                        <option value="24">سورة النور</option>
                        <option value="25">سورة الفرقان</option>
                        <option value="26">سورة الشعراء</option>
                        <option value="27">سورة النمل</option>
                        <option value="28">سورة القصص</option>
                        <option value="29">سورة العنكبوت</option>
                        <option value="30">سورة الروم</option>
                        <option value="31">سورة لقمان</option>
                        <option value="32">سورة السجدة</option>
                        <option value="33">سورة الأحزاب</option>
                        <option value="34">سورة سبأ</option>
                        <option value="35">سورة فاطر</option>
                        <option value="36">سورة يس</option>
                        <option value="37">سورة الصافات</option>
                        <option value="38">سورة ص</option>
                        <option value="39">سورة الزمر</option>
                        <option value="40">سورة غافر</option>
                        <option value="41">سورة فصلت</option>
                        <option value="42">سورة الشورى</option>
                        <option value="43">سورة الزخرف</option>
                        <option value="44">سورة الدخان</option>
                        <option value="45">سورة الجاثية</option>
                        <option value="46">سورة الأحقاف</option>
                        <option value="47">سورة محمد</option>
                        <option value="48">سورة الفتح</option>
                        <option value="49">سورة الحجرات</option>
                        <option value="50">سورة ق</option>
                        <option value="51">سورة الذاريات</option>
                        <option value="52">سورة الطور</option>
                        <option value="53">سورة النجم</option>
                        <option value="54">سورة القمر</option>
                        <option value="55">سورة الرحمن</option>
                        <option value="56">سورة الواقعة</option>
                        <option value="57">سورة الحديد</option>
                        <option value="58">سورة المجادلة</option>
                        <option value="59">سورة الحشر</option>
                        <option value="60">سورة الممتحنة</option>
                        <option value="61">سورة الصف</option>
                        <option value="62">سورة الجمعة</option>
                        <option value="63">سورة المنافقون</option>
                        <option value="64">سورة التغابن</option>
                        <option value="65">سورة الطلاق</option>
                        <option value="66">سورة التحريم</option>
                        <option value="67">سورة الملك</option>
                        <option value="68">سورة القلم</option>
                        <option value="69">سورة الحاقة</option>
                        <option value="70">سورة المعارج</option>
                        <option value="71">سورة نوح</option>
                        <option value="72">سورة الجن</option>
                        <option value="73">سورة المزمل</option>
                        <option value="74">سورة المدثر</option>
                        <option value="75">سورة القيامة</option>
                        <option value="76">سورة الإنسان</option>
                        <option value="77">سورة المرسلات</option>
                        <option value="78">سورة النبأ</option>
                        <option value="79">سورة النازعات</option>
                        <option value="80">سورة عبس</option>
                        <option value="81">سورة التكوير</option>
                        <option value="82">سورة الإنفطار</option>
                        <option value="83">سورة المطففين</option>
                        <option value="84">سورة الإنشقاق</option>
                        <option value="85">سورة البروج</option>
                        <option value="86">سورة الطارق</option>
                        <option value="87">سورة الأعلى</option>
                        <option value="88">سورة الغاشية</option>
                        <option value="89">سورة الفجر</option>
                        <option value="90">سورة البلد</option>
                        <option value="91">سورة الشمس</option>
                        <option value="92">سورة الليل</option>
                        <option value="93">سورة الضحى</option>
                        <option value="94">سورة الشرح</option>
                        <option value="95">سورة التين</option>
                        <option value="96">سورة العلق</option>
                        <option value="97">سورة القدر</option>
                        <option value="98">سورة البينة</option>
                        <option value="99">سورة الزلزلة</option>
                        <option value="100">سورة العاديات</option>
                        <option value="101">سورة القارعة</option>
                        <option value="102">سورة التكاثر</option>
                        <option value="103">سورة العصر</option>
                        <option value="104">سورة الهمزة</option>
                        <option value="105">سورة الفيل</option>
                        <option value="106">سورة قريش</option>
                        <option value="107">سورة الماعون</option>
                        <option value="108">سورة الكوثر</option>
                        <option value="109">سورة الكافرون</option>
                        <option value="110">سورة النصر</option>
                        <option value="111">سورة المسد</option>
                        <option value="112">سورة الإخلاص</option>
                        <option value="113">سورة الفلق</option>
                        <option value="114">سورة الناس</option>
                    </select>
                </div>
                <input type="text" id="search" placeholder="ابحث في الآيات" class="form-control mb-3">
                <div id="quran-text">
                    <div class="verse" data-time="0">بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ</div>
                    <div class="verse" data-time="5">الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ</div>
                    <div class="verse" data-time="10">الرَّحْمَٰنِ الرَّحِيمِ</div>
                    <div class="verse" data-time="15">مَٰلِكِ يَوْمِ الدِّينِ</div>
                    <!-- أضف المزيد من الآيات هنا إذا لزم الأمر -->
                </div>
                <audio id="audio" controls class="mt-3">
                    <source id="audio-source" src="https://www.quran.audio/api/audio/7/1/ar.yasser" type="audio/mpeg">
                    متصفحك لا يدعم تشغيل الصوت.
                </audio>
                <button id="toggle-translation" class="btn btn-secondary mt-3">عرض الترجمة</button>
                <div id="translation" style="display:none;">ترجمة: بسم الله الرحمن الرحيم. الحمد لله رب العالمين. الرحمن الرحيم. مالك يوم الدين.</div>
            </div>
        </section>
    </div>

    <div id="gallery" class="page">
        <section class="py-5">
            <div class="container">
                <h2 class="text-center mb-4">معرض الصور</h2>
                <div class="row">
                    <div class="col-md-4">
                        <img src="https://images.unsplash.com/photo-1609599441946-3b522c5e6b4c?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80" alt="مخطوطة قرآن" class="gallery">
                        <p>مخطوطة قرآن قديمة</p>
                    </div>
                    <div class="col-md-4">
                        <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80" alt="المسجد الحرام" class="gallery">
                        <p>المسجد الحرام في مكة</p>
                    </div>
                    <div class="col-md-4">
                        <img src="https://images.unsplash.com/photo-1586023492125-27b2c045efd7?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80" alt="المسجد النبوي" class="gallery">
                        <p>المسجد النبوي في المدين
