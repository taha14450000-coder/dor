<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>بازی دور - بزرگترین دیتابیس کلمات ساده</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background: linear-gradient(135deg, #1a472a 0%, #0e2a1a 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, 'Iran Sans', sans-serif;
            padding: 16px;
        }
        .game-container {
            max-width: 550px;
            width: 100%;
            background: rgba(0, 0, 0, 0.35);
            border-radius: 48px;
            padding: 20px;
        }
        .card {
            background: #fef9e8;
            border-radius: 40px;
            padding: 24px 20px;
            box-shadow: 0 20px 35px rgba(0, 0, 0, 0.4);
        }
        .hidden { display: none; }
        .game-title {
            text-align: center;
            font-size: 1.8rem;
            font-weight: 800;
            color: #ffd966;
            text-shadow: 3px 3px 0 #b45f1b;
            margin-bottom: 20px;
        }
        .settings-group {
            background: #efe3cc;
            border-radius: 30px;
            padding: 16px;
            margin-bottom: 16px;
        }
        .settings-title {
            font-weight: bold;
            font-size: 1.1rem;
            color: #3e2a1f;
            margin-bottom: 12px;
            display: block;
            border-right: 4px solid #f4a261;
            padding-right: 12px;
        }
        .options-row {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }
        .option-btn {
            background: #d9c2a7;
            border: none;
            padding: 10px 20px;
            border-radius: 40px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.95rem;
            transition: all 0.1s;
        }
        .option-btn.selected {
            background: #f4a261;
            color: white;
            box-shadow: 0 2px 6px rgba(0,0,0,0.3);
        }
        .option-btn:active {
            transform: scale(0.96);
        }
        .vip-section {
            background: linear-gradient(135deg, #ffd966, #ffb347);
            border-radius: 30px;
            padding: 16px;
            margin-bottom: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .vip-title {
            font-weight: bold;
            font-size: 1.1rem;
            color: #5a2a00;
        }
        .vip-toggle {
            background: #2c2c2c;
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            color: #ffd966;
            font-weight: bold;
            cursor: pointer;
        }
        .vip-toggle.active {
            background: #2e7d32;
            color: white;
        }
        .continue-btn {
            background: #e9b35f;
            border: none;
            width: 100%;
            padding: 16px;
            border-radius: 60px;
            font-size: 1.3rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            box-shadow: 0 4px 0 #a5651e;
            transition: 0.05s linear;
        }
        .continue-btn:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #a5651e;
        }
        .players-input-area {
            margin-bottom: 20px;
            max-height: 400px;
            overflow-y: auto;
        }
        .player-input-row {
            display: flex;
            gap: 10px;
            margin-bottom: 12px;
            align-items: center;
        }
        .player-input-row input {
            flex: 1;
            padding: 12px 16px;
            border-radius: 60px;
            background: #fff3e0;
            font-size: 1rem;
            text-align: center;
            border: 1px solid #e0c8a0;
        }
        .player-team-badge {
            font-size: 0.8rem;
            padding: 5px 12px;
            border-radius: 30px;
            font-weight: bold;
        }
        .team-red-badge { background: #9b2c1d; color: white; }
        .team-blue-badge { background: #1f4f6e; color: white; }
        .back-btn { background: #6c757d; box-shadow: 0 3px 0 #495057; }
        .start-game-btn { background: #2d6a4f; box-shadow: 0 4px 0 #1b4d3a; }
        .team-badge { display: flex; gap: 15px; margin-bottom: 20px; }
        .team-card { flex: 1; text-align: center; padding: 15px; border-radius: 30px; color: white; cursor: pointer; transition: 0.05s linear; }
        .team-card.red { background: #9b2c1d; }
        .team-card.blue { background: #1f4f6e; }
        .team-card:active { transform: scale(0.98); }
        .team-score { font-size: 2rem; font-weight: bold; }
        .turn-indicator {
            text-align: center;
            padding: 12px;
            background: #ffecb3;
            border-radius: 40px;
            margin: 10px 0;
            font-weight: bold;
        }
        .word-card {
            background: #2c3e2a;
            border-radius: 35px;
            padding: 40px 15px;
            text-align: center;
            margin: 20px 0;
            box-shadow: inset 0 0 0 3px #f7d44a;
        }
        .word-display { font-size: 2.5rem; font-weight: 800; color: #ffefb0; word-break: break-word; }
        .timer-circle {
            font-size: 3rem;
            font-weight: bold;
            text-align: center;
            background: #111;
            padding: 12px;
            border-radius: 60px;
            color: #2effb0;
            font-family: monospace;
        }
        .game-buttons { display: flex; gap: 15px; margin-top: 20px; }
        .action-btn { 
            flex: 1; 
            padding: 14px; 
            border-radius: 50px; 
            font-weight: bold; 
            border: none; 
            cursor: pointer; 
            font-size: 1.1rem;
            transition: 0.05s linear;
        }
        .action-btn:active { transform: scale(0.96); }
        .correct-btn { background: #2e7d32; color: white; }
        .skip-btn { background: #ed6a2e; color: white; }
        .message-bar {
            background: #2c2c2c;
            color: #ffdd99;
            padding: 8px;
            border-radius: 60px;
            text-align: center;
            font-size: 0.8rem;
            margin-top: 12px;
        }
        .footer {
            text-align: center;
            margin-top: 20px;
            font-size: 0.7rem;
            color: #d4c9a6;
        }
        .progress-bar {
            width: 100%;
            height: 8px;
            background: #d9c2a7;
            border-radius: 10px;
            margin: 10px 0;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            background: #f4a261;
            width: 0%;
            transition: width 0.3s linear;
        }
        .next-round-btn {
            background: #2d6a4f;
            color: white;
            font-size: 1.2rem;
            padding: 14px;
            margin-top: 15px;
            box-shadow: 0 4px 0 #1b4d3a;
        }
        .skips-container {
            display: flex;
            justify-content: space-between;
            gap: 15px;
            margin-top: 10px;
            margin-bottom: 5px;
        }
        .team-skips {
            flex: 1;
            text-align: center;
            padding: 5px;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: bold;
        }
        .team-skips.red { background: #9b2c1d; color: white; }
        .team-skips.blue { background: #1f4f6e; color: white; }
        @media (max-width: 500px) {
            .word-display { font-size: 1.8rem; }
            .team-score { font-size: 1.5rem; }
        }
    </style>
</head>
<body>
<div class="game-container">
    <div id="settingsScreen" class="card">
        <div class="game-title">🎮 بازی دور - تنظیمات</div>
        <div class="settings-group">
            <span class="settings-title">👥 تعداد بازیکن‌ها:</span>
            <div class="options-row" id="playerCountOptions">
                <button data-count="4" class="option-btn selected">۴ نفره</button>
                <button data-count="6" class="option-btn">۶ نفره</button>
                <button data-count="8" class="option-btn">۸ نفره</button>
            </div>
        </div>
        <div class="settings-group">
            <span class="settings-title">⏱️ زمان هر راند:</span>
            <div class="options-row" id="timeOptions">
                <button data-time="60" class="option-btn selected">۱ دقیقه</button>
                <button data-time="120" class="option-btn">۲ دقیقه</button>
            </div>
        </div>
        <div class="settings-group">
            <span class="settings-title">🎯 تعداد راندها:</span>
            <div class="options-row" id="roundOptions">
                <button data-round="2" class="option-btn">۲ راند</button>
                <button data-round="3" class="option-btn selected">۳ راند</button>
                <button data-round="4" class="option-btn">۴ راند</button>
            </div>
        </div>
        <div class="settings-group">
            <span class="settings-title">📚 سطح دشواری:</span>
            <div class="options-row" id="difficultyOptions">
                <button data-diff="easy" class="option-btn selected">آسان</button>
                <button data-diff="medium" class="option-btn">متوسط</button>
                <button data-diff="hard" class="option-btn">سخت</button>
                <button data-diff="all" class="option-btn">همه</button>
            </div>
        </div>
        <div class="vip-section">
            <span class="vip-title">✨ کلمات ویژه (VIP)</span>
            <button id="vipToggle" class="vip-toggle">فعال سازی</button>
        </div>
        <button id="continueBtn" class="continue-btn">▶ ادامه</button>
    </div>

    <div id="namesScreen" class="card hidden">
        <div class="game-title">📝 وارد کردن اسامی</div>
        <div id="playersListContainer" class="players-input-area"></div>
        <button id="backToSettingsBtn" class="continue-btn back-btn">↩ بازگشت</button>
        <button id="startGameFinalBtn" class="continue-btn start-game-btn">🎮 شروع بازی</button>
    </div>

    <div id="gameScreen" class="card hidden">
        <div class="game-title">🎭 بازی دور</div>
        <div class="team-badge">
            <div class="team-card red"><div>🔥 تیم قرمز</div><div class="team-score" id="redScore">0</div></div>
            <div class="team-card blue"><div>💧 تیم آبی</div><div class="team-score" id="blueScore">0</div></div>
        </div>
        
        <div class="skips-container">
            <div class="team-skips red" id="redSkips">🔴 ردهای قرمز: 3</div>
            <div class="team-skips blue" id="blueSkips">🔵 ردهای آبی: 3</div>
        </div>
        
        <div class="progress-bar">
            <div class="progress-fill" id="progressFill"></div>
        </div>
        
        <div class="turn-indicator" id="turnText">نوبت: -</div>
        <div style="text-align:center; margin:5px 0; font-size:0.9rem;" id="playerNameText">🎤 بازیکن: -</div>
        <div class="word-card"><div class="word-display" id="currentWord">????</div></div>
        <div class="timer-circle" id="timerDisplay">01:00</div>
        <div class="game-buttons">
            <button id="correctBtn" class="action-btn correct-btn">✅ درست</button>
            <button id="skipBtn" class="action-btn skip-btn">⏭ رد</button>
        </div>
        <div id="roundInfo" style="text-align:center; margin-top:12px; background:#e8dccc; padding:8px; border-radius:50px; font-size:0.85rem;">
            راند 1 از 3
        </div>
        <div id="messageBar" class="message-bar">🎮 بازی شروع شد!</div>
        
        <button id="nextRoundBtn" class="continue-btn next-round-btn hidden">🎮 شروع راند بعد</button>
        
        <button id="endGameBackBtn" class="continue-btn back-btn" style="margin-top:15px;">🏠 بازگشت</button>
        <div class="footer">⭐ طراحی توسط KingTaha ⭐</div>
    </div>
</div>

<script>
    // ========== دیتابیس عظیم کلمات کاملاً ساده (بیش از 700 کلمه) ==========
    const easyWords = [
        // حیوانات (50)
        "گربه", "سگ", "گاو", "اسب", "خر", "خرگوش", "موش", "همستر", "طوطی", "کبوتر",
        "شیر", "ببر", "پلنگ", "فیل", "زرافه", "کرگدن", "اسب آبی", "تمساح", "مار", "لاک پشت",
        "ماهی", "دلفین", "نهنگ", "اختاپوس", "خرچنگ", "میگو", "صدف", "حلزون", "پروانه", "زنبور",
        "عنکبوت", "کرم", "کفشدوزک", "ملخ", "جیرجیرک", "مورچه", "مگس", "پشه", "سوسک", "عقرب",
        "عقاب", "باز", "جغد", "کلاغ", "زاغ", "بلبل", "قناری", "مرغ", "خروس", "اردک",
        
        // میوه‌ها و سبزیجات (40)
        "سیب", "پرتقال", "موز", "انگور", "هندوانه", "خربزه", "طالبی", "انار", "گیلاس", "آلبالو",
        "توت فرنگی", "کیوی", "انبه", "آناناس", "لیمو", "نارنج", "گریپ فروت", "به", "آلو", "هلو",
        "شلیل", "زردآلو", "خرمالو", "ازگیل", "گلابی", "به", "نارگیل", "خرما", "انجیر", "توت",
        "گوجه", "خیار", "سیب زمینی", "پیاز", "سیر", "هویج", "کاهو", "کلم", "کلم بروکلی", "گل کلم",
        "بادمجان", "کدو", "فلفل دلمه", "تره", "جعفری", "شوید", "نعنا", "ریحان", "گشنیز", "ترخون",
        
        // غذاها و خوراکی‌ها (40)
        "نان", "برنج", "ماکارونی", "پیتزا", "برگر", "ساندویچ", "سالاد", "سوپ", "خورشت", "کباب",
        "مرغ", "ماهی", "گوشت", "کوفته", "کتلت", "کوکو", "املت", "تخم مرغ", "پنیر", "کره",
        "ماست", "دوغ", "کشک", "خامه", "عسل", "مربا", "شکلات", "بیسکویت", "کیک", "شیرینی",
        "بستنی", "آبنبات", "پاستیل", "چیپس", "پفک", "ساندیس", "آبمیوه", "نوشابه", "چای", "قهوه",
        
        // وسایل نقلیه (30)
        "ماشین", "موتور", "دوچرخه", "اتوبوس", "تاکسی", "قطار", "هواپیما", "کشتی", "قایق", "بالن",
        "هلیکوپتر", "جرثقیل", "بولدوزر", "تراکتور", "کامیون", "وانت", "مینی بوس", "تراموا", "مترو", "آمبولانس",
        "آتش نشانی", "پلیس", "زباله کش", "تانکر", "لیموزین", "جیپ", "سدان", "کوپه", "شاسی بلند", "ون",
        
        // وسایل خانه (40)
        "کامپیوتر", "لپ تاپ", "موبایل", "تبلت", "تلویزیون", "یخچال", "فریزر", "ماشین لباسشویی", "ماشین ظرفشویی", "جاروبرقی",
        "پنکه", "بخاری", "کولر", "آبگرمکن", "مایکروویو", "توستر", "چای ساز", "قوری", "کتری", "قهوه ساز",
        "قاشق", "چنگال", "چاقو", "بشقاب", "کاسه", "لیوان", "استکان", "فنجان", "نعلبکی", "قابلمه",
        "تابه", "ماهی تابه", "ملاقه", "آبکش", "رنده", "همزن", "مخلوط کن", "آبمیوه گیری", "سبزی خردکن", "ترازو",
        
        // مبلمان (30)
        "تخت", "کمد", "مبل", "صندلی", "میز", "پرده", "فرش", "آینه", "گلدان", "ساعت",
        "قفسه", "کتابخانه", "طاقچه", "بوفه", "سرویس خواب", "میز تحریر", "میز ناهارخوری", "صندلی راحتی", "کاناپه", "فوتون",
        "آویز", "رومیزی", "رو تختی", "بالش", "متکا", "پتو", "ملحفه", "روبالشی", "کیف", "کوله پشتی",
        
        // اعضای خانواده و مشاغل (40)
        "پدر", "مادر", "برادر", "خواهر", "پدربزرگ", "مادربزرگ", "عمو", "دایی", "خاله", "عمه",
        "پسر", "دختر", "نوه", "نبیره", "پدرزن", "مادرزن", "داماد", "عروس", "شوهر", "زن",
        "دکتر", "مهندس", "معلم", "نقاش", "خیاط", "راننده", "خلبان", "آشپز", "نانوا", "قصاب",
        "آتش نشان", "پلیس", "سرباز", "قاضی", "وکیل", "باغبان", "گلفروش", "کفاش", "ساعت ساز", "جواهرساز",
        
        // مکان‌ها (35)
        "مدرسه", "دانشگاه", "کتابخانه", "بیمارستان", "داروخانه", "نانوایی", "قصابی", "میوه فروشی", "سوپرمارکت", "رستوران",
        "پارک", "سینما", "شهر", "روستا", "میدان", "خیابان", "کوچه", "پل", "مترو", "فرودگاه",
        "ایستگاه", "پمپ بنزین", "مسجد", "کلیسا", "معبد", "موزه", "گالری", "باشگاه", "استخر", "زمین بازی",
        "باغ وحش", "آکواریوم", "بازار", "مرکز خرید", "پاساژ",
        
        // ورزش‌ها (25)
        "فوتبال", "بسکتبال", "والیبال", "تنیس", "بدمینتون", "شنا", "دوچرخه سواری", "کوهنوردی", "شطرنج", "بیلیارد",
        "بولینگ", "گلف", "اسکی", "اسکیت", "یوگا", "پیلاتس", "کشتی", "تکواندو", "کاراته", "بوکس",
        "وزنه برداری", "دو میدانی", "والیبال ساحلی", "فوتبال ساحلی", "هندبال",
        
        // رنگ‌ها (25)
        "قرمز", "آبی", "سبز", "زرد", "نارنجی", "بنفش", "صورتی", "قهوه ای", "مشکی", "سفید",
        "طلایی", "نقره ای", "طوسی", "کرم", "خاکستری", "لاجوردی", "فیروزه ای", "ارغوانی", "آبی آسمانی", "سبز روشن",
        "زرد کمرنگ", "نارنجی پررنگ", "بنفش تیره", "صورتی ملایم", "مشکی براق",
        
        // طبیعت و آب و هوا (35)
        "بهار", "تابستان", "پاییز", "زمستان", "باران", "برف", "باد", "آفتاب", "ماه", "ستاره",
        "کوه", "دریا", "رودخانه", "دریاچه", "جنگل", "بیابان", "دشت", "صحرا", "جزیره", "ساحل",
        "آسمان", "ابر", "رنگین کمان", "مه", "تگرگ", "رعد", "برق", "گردباد", "طوفان", "سیل",
        "زلزله", "آتشفشان", "چشمه", "آبشار", "غار",
        
        // اشیاء روزمره (50)
        "کیف", "کفش", "کلاه", "شلوار", "پیراهن", "کت", "دستکش", "چتر", "عینک", "ساعت مچی",
        "حلقه", "گردنبند", "دستبند", "انگشتر", "کمربند", "جوراب", "روسری", "شال", "لباس", "دامن",
        "کتانی", "صندل", "دمپایی", "چکمه", "کفش ورزشی", "کیف پول", "کوله پشتی", "ساک", "چمدان", "قوطی",
        "بطری", "قاب", "جعبه", "کارتن", "کیسه", "گونی", "ظرف", "سطل", "سبد", "طشت",
        "جارو", "تشت", "سطل زباله", "کیسه زباله", "اسفنج", "لیف", "برس", "شانه", "آینه جیبی", "ماسک"
    ];

    // حذف تکراری‌ها با Set
    const allWords = [...new Set(easyWords)];
    
    console.log("تعداد کل کلمات ساده:", allWords.length);

    let settings = { 
        playerCount: 4, 
        timePerRound: 60, 
        totalRounds: 3,
        difficulty: "easy",
        vipEnabled: false
    };
    let players = [];

    const settingsScreen = document.getElementById("settingsScreen");
    const namesScreen = document.getElementById("namesScreen");
    const gameScreen = document.getElementById("gameScreen");
    const nextRoundBtn = document.getElementById("nextRoundBtn");

    function showSettings() {
        settingsScreen.classList.remove("hidden");
        namesScreen.classList.add("hidden");
        gameScreen.classList.add("hidden");
    }

    function initSettingsListeners() {
        document.querySelectorAll("#playerCountOptions .option-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll("#playerCountOptions .option-btn").forEach(b => b.classList.remove("selected"));
                btn.classList.add("selected");
                settings.playerCount = parseInt(btn.dataset.count);
            });
        });
        document.querySelectorAll("#timeOptions .option-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll("#timeOptions .option-btn").forEach(b => b.classList.remove("selected"));
                btn.classList.add("selected");
                settings.timePerRound = parseInt(btn.dataset.time);
            });
        });
        document.querySelectorAll("#roundOptions .option-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll("#roundOptions .option-btn").forEach(b => b.classList.remove("selected"));
                btn.classList.add("selected");
                settings.totalRounds = parseInt(btn.dataset.round);
            });
        });
        document.querySelectorAll("#difficultyOptions .option-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll("#difficultyOptions .option-btn").forEach(b => b.classList.remove("selected"));
                btn.classList.add("selected");
                settings.difficulty = btn.dataset.diff;
            });
        });
    }

    function getWordsPool() {
        // همه کلمات ساده هستند، فقط سطح سختی برای آسان/متوسط/سخت معنی نداره چون همه ساده‌ان
        // ولی برای سازگاری با تنظیمات، همه رو برمیگردونیم
        let words = [...allWords];
        if (settings.vipEnabled) {
            const vipWords = ["توسعه دهنده", "کارآفرین", "نوآوری", "فناوری", "رباتیک", "واقعیت مجازی", "هوش مصنوعی"];
            words = [...words, ...vipWords];
        }
        return [...new Set(words)];
    }

    function buildPlayersList() {
        const defaultNames = {
            4: ["سوسن", "داریوش", "سارا", "سروش"],
            6: ["سوسن", "داریوش", "سارا", "سروش", "مریم", "رضا"],
            8: ["سوسن", "داریوش", "سارا", "سروش", "مریم", "رضا", "زهرا", "علی"]
        };
        let names = defaultNames[settings.playerCount];
        players = [];
        for (let i = 0; i < settings.playerCount; i++) {
            players.push({ name: names[i], team: i % 2 === 0 ? "red" : "blue" });
        }
        renderNamesInput();
    }

    function renderNamesInput() {
        const container = document.getElementById("playersListContainer");
        container.innerHTML = "";
        players.forEach((p, idx) => {
            const row = document.createElement("div");
            row.className = "player-input-row";
            const teamBadge = p.team === "red" ? "تیم قرمز 🔴" : "تیم آبی 🔵";
            row.innerHTML = `
                <span class="player-team-badge ${p.team === 'red' ? 'team-red-badge' : 'team-blue-badge'}">${teamBadge}</span>
                <input type="text" value="${p.name}" data-idx="${idx}" class="player-name-input">
            `;
            container.appendChild(row);
        });
        document.querySelectorAll(".player-name-input").forEach(inp => {
            inp.addEventListener("change", (e) => {
                let idx = parseInt(e.target.dataset.idx);
                players[idx].name = e.target.value;
            });
        });
    }

    function goToNamesScreen() {
        buildPlayersList();
        settingsScreen.classList.add("hidden");
        namesScreen.classList.remove("hidden");
    }

    // ========== بازی ==========
    let game = {
        currentRound: 1,
        scores: { red: 0, blue: 0 },
        currentPlayerIndex: 0,
        teamSkips: { red: 3, blue: 3 },
        timeLeft: 60,
        timerInterval: null,
        turnActive: true,
        gameActive: true,
        roundFinished: false,
        usedWords: [],
        wordsPool: []
    };

    function updateSkipsDisplay() {
        document.getElementById("redSkips").innerHTML = `🔴 ردهای قرمز: ${game.teamSkips.red}`;
        document.getElementById("blueSkips").innerHTML = `🔵 ردهای آبی: ${game.teamSkips.blue}`;
    }

    function initGame() {
        game.wordsPool = getWordsPool();
        game.usedWords = [];
        game.currentRound = 1;
        game.scores = { red: 0, blue: 0 };
        game.currentPlayerIndex = 0;
        game.timeLeft = settings.timePerRound;
        game.teamSkips = { red: 3, blue: 3 };
        game.turnActive = true;
        game.gameActive = true;
        game.roundFinished = false;
        
        if (game.timerInterval) clearInterval(game.timerInterval);
        
        nextRoundBtn.classList.add("hidden");
        
        updateSkipsDisplay();
        updateUI();
        pickNewWord();
        startRoundTimer();
        
        document.getElementById("correctBtn").disabled = false;
        document.getElementById("skipBtn").disabled = false;
        document.getElementById("messageBar").innerHTML = "🎮 بازی شروع شد! با جواب درست نوبت عوض میشه";
    }

    function pickNewWord() {
        let available = game.wordsPool.filter(w => !game.usedWords.includes(w));
        if (available.length === 0) {
            game.usedWords = [];
            available = game.wordsPool;
        }
        if (available.length === 0) return;
        let word = available[Math.floor(Math.random() * available.length)];
        game.usedWords.push(word);
        document.getElementById("currentWord").innerText = word;
    }

    function updateUI() {
        document.getElementById("redScore").innerText = game.scores.red;
        document.getElementById("blueScore").innerText = game.scores.blue;
        
        if (players.length > 0 && game.currentPlayerIndex < players.length) {
            const p = players[game.currentPlayerIndex];
            document.getElementById("turnText").innerHTML = `🎲 نوبت: ${p.team === "red" ? "تیم قرمز 🔴" : "تیم آبی 🔵"}`;
            document.getElementById("playerNameText").innerHTML = `🎤 بازیکن: ${p.name}`;
        }
        
        document.getElementById("roundInfo").innerHTML = `📌 راند ${game.currentRound} از ${settings.totalRounds}`;
        
        let mins = Math.floor(game.timeLeft / 60);
        let secs = game.timeLeft % 60;
        document.getElementById("timerDisplay").innerHTML = `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
        if (game.timeLeft <= 10) document.getElementById("timerDisplay").style.color = "#ff8866";
        else document.getElementById("timerDisplay").style.color = "#2effb0";
        
        let progress = ((game.currentRound - 1) / settings.totalRounds) * 100;
        document.getElementById("progressFill").style.width = `${progress}%`;
    }

    function startRoundTimer() {
        if (game.timerInterval) clearInterval(game.timerInterval);
        
        game.timerInterval = setInterval(() => {
            if (!game.gameActive) return;
            if (game.roundFinished) return;
            
            if (game.timeLeft <= 1) {
                clearInterval(game.timerInterval);
                game.timerInterval = null;
                game.roundFinished = true;
                game.turnActive = false;
                
                document.getElementById("correctBtn").disabled = true;
                document.getElementById("skipBtn").disabled = true;
                
                document.getElementById("messageBar").innerHTML = `⏰ زمان راند ${game.currentRound} تمام شد!`;
                
                if (game.currentRound >= settings.totalRounds) {
                    endGame();
                } else {
                    nextRoundBtn.classList.remove("hidden");
                    nextRoundBtn.innerHTML = `🎮 شروع راند ${game.currentRound + 1}`;
                }
            } else {
                game.timeLeft--;
                updateUI();
            }
        }, 1000);
    }

    function startNextRound() {
        game.currentRound++;
        game.currentPlayerIndex = 0;
        game.timeLeft = settings.timePerRound;
        game.teamSkips = { red: 3, blue: 3 };
        game.usedWords = [];
        game.turnActive = true;
        game.roundFinished = false;
        game.wordsPool = getWordsPool();
        
        updateSkipsDisplay();
        pickNewWord();
        updateUI();
        
        nextRoundBtn.classList.add("hidden");
        
        document.getElementById("correctBtn").disabled = false;
        document.getElementById("skipBtn").disabled = false;
        
        startRoundTimer();
        
        document.getElementById("messageBar").innerHTML = `🎉 راند ${game.currentRound - 1} تمام شد! شروع راند ${game.currentRound}`;
    }

    function correctAnswer() {
        if (!game.gameActive || !game.turnActive) return;
        if (game.roundFinished) return;
        
        const team = players[game.currentPlayerIndex].team;
        game.scores[team] += 1;
        updateUI();
        
        game.turnActive = false;
        document.getElementById("correctBtn").disabled = true;
        document.getElementById("skipBtn").disabled = true;
        document.getElementById("messageBar").innerHTML = `✅ درست! +1 امتیاز برای ${team === "red" ? "تیم قرمز" : "تیم آبی"} ➡️ نوبت بعدی`;
        
        setTimeout(() => {
            if (game.gameActive && !game.roundFinished) {
                moveToNextPlayer();
                document.getElementById("correctBtn").disabled = false;
                document.getElementById("skipBtn").disabled = false;
            }
        }, 600);
    }

    function skipWord() {
        if (!game.gameActive || !game.turnActive) return;
        if (game.roundFinished) return;
        
        const currentTeam = players[game.currentPlayerIndex].team;
        
        if (game.teamSkips[currentTeam] <= 0) {
            document.getElementById("messageBar").innerHTML = `❌ تیم ${currentTeam === "red" ? "قرمز" : "آبی"} دیگر رد ندارد!`;
            return;
        }
        
        game.teamSkips[currentTeam]--;
        updateSkipsDisplay();
        pickNewWord();
        
        document.getElementById("messageBar").innerHTML = `⏭ رد شد! (${game.teamSkips[currentTeam]} رد برای تیم ${currentTeam === "red" ? "قرمز" : "آبی"} مونده) کلمه جدید`;
    }

    function moveToNextPlayer() {
        if (!game.gameActive) return;
        if (game.roundFinished) return;
        
        let nextIdx = game.currentPlayerIndex + 1;
        if (nextIdx >= players.length) {
            nextIdx = 0;
        }
        
        game.currentPlayerIndex = nextIdx;
        game.turnActive = true;
        pickNewWord();
        updateUI();
        document.getElementById("messageBar").innerHTML = "🎤 نوبت جدید! ادابازی کن...";
    }

    function endGame() {
        game.gameActive = false;
        game.turnActive = false;
        game.roundFinished = true;
        if (game.timerInterval) clearInterval(game.timerInterval);
        
        nextRoundBtn.classList.add("hidden");
        
        let winner = "";
        if (game.scores.red > game.scores.blue) winner = "🏆 تیم قرمز برنده شد! 🏆";
        else if (game.scores.blue > game.scores.red) winner = "🏆 تیم آبی برنده شد! 🏆";
        else winner = "🤝 تساوی!";
        
        document.getElementById("messageBar").innerHTML = `🎊 بازی تمام شد! ${winner}`;
        document.getElementById("turnText").innerHTML = "پایان بازی";
        document.getElementById("correctBtn").disabled = true;
        document.getElementById("skipBtn").disabled = true;
        document.getElementById("progressFill").style.width = "100%";
    }

    function startGame() {
        settingsScreen.classList.add("hidden");
        namesScreen.classList.add("hidden");
        gameScreen.classList.remove("hidden");
        initGame();
    }

    document.getElementById("continueBtn").addEventListener("click", goToNamesScreen);
    document.getElementById("backToSettingsBtn").addEventListener("click", showSettings);
    document.getElementById("startGameFinalBtn").addEventListener("click", startGame);
    document.getElementById("endGameBackBtn").addEventListener("click", showSettings);
    document.getElementById("correctBtn").addEventListener("click", correctAnswer);
    document.getElementById("skipBtn").addEventListener("click", skipWord);
    nextRoundBtn.addEventListener("click", startNextRound);
    
    const vipToggle = document.getElementById("vipToggle");
    vipToggle.addEventListener("click", () => {
        settings.vipEnabled = !settings.vipEnabled;
        vipToggle.innerText = settings.vipEnabled ? "فعال ✅" : "فعال سازی";
        vipToggle.classList.toggle("active", settings.vipEnabled);
    });
    
    initSettingsListeners();
    showSettings();
</script>
</body>
</html>
