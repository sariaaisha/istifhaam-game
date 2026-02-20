<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>مغامرة شعلة الاستفهام | لعبة تفاعلية للصف الثاني</title>

  <style>
    :root{
      --bg1:#0b1020;
      --bg2:#151a33;
      --card:#111833cc;
      --card2:#0f1630cc;
      --line:#2a3a7a66;
      --accent:#ffd166;
      --accent2:#06d6a0;
      --danger:#ef476f;
      --info:#4cc9f0;
      --text:#f4f6ff;
      --muted:#b7c0ff;
      --shadow: 0 20px 60px rgba(0,0,0,.35);
      --radius: 18px;
    }

    *{ box-sizing:border-box; }
    body{
      margin:0;
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;
      background:
        radial-gradient(1200px 700px at 20% 10%, #1f2a6d55, transparent 60%),
        radial-gradient(1000px 600px at 80% 20%, #7a2a6d44, transparent 55%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
      color: var(--text);
      min-height:100vh;
      overflow-x:hidden;
    }

    /* نجوم خلفية */
    .stars{
      position:fixed; inset:0;
      pointer-events:none;
      opacity:.55;
      background-image:
        radial-gradient(1px 1px at 10% 20%, #ffffffcc 40%, transparent 41%),
        radial-gradient(1px 1px at 30% 80%, #ffffffaa 40%, transparent 41%),
        radial-gradient(1px 1px at 60% 30%, #ffffffbb 40%, transparent 41%),
        radial-gradient(1px 1px at 80% 60%, #ffffffaa 40%, transparent 41%),
        radial-gradient(1px 1px at 90% 15%, #ffffffbb 40%, transparent 41%),
        radial-gradient(1px 1px at 55% 75%, #ffffffcc 40%, transparent 41%),
        radial-gradient(1px 1px at 15% 55%, #ffffffaa 40%, transparent 41%),
        radial-gradient(1px 1px at 45% 10%, #ffffffaa 40%, transparent 41%);
      background-size: 800px 800px;
      animation: drift 18s linear infinite;
    }
    @keyframes drift{
      0%{ transform: translateY(0); }
      100%{ transform: translateY(30px); }
    }

    .app{
      max-width: 1100px;
      margin: 0 auto;
      padding: 22px 16px 40px;
      position:relative;
      z-index:1;
    }

    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      margin-bottom: 14px;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:12px;
    }

    .logo{
      width:46px; height:46px;
      border-radius: 14px;
      background:
        radial-gradient(circle at 30% 30%, #fff3 0 35%, transparent 36%),
        conic-gradient(from 210deg, #ff9f1c, #ffd166, #ef476f, #ff9f1c);
      box-shadow: 0 10px 30px rgba(255, 209, 102, .18);
      position:relative;
      overflow:hidden;
    }
    .logo::after{
      content:"";
      position:absolute; inset:-30%;
      background: radial-gradient(circle at 50% 40%, rgba(255,255,255,.35), transparent 60%);
      transform: rotate(20deg);
      animation: shine 3.2s ease-in-out infinite;
    }
    @keyframes shine{
      0%,100%{ transform: translateX(-10%) rotate(20deg); opacity:.7; }
      50%{ transform: translateX(10%) rotate(20deg); opacity:1; }
    }

    .brand h1{
      margin:0;
      font-size: 18px;
      letter-spacing: .2px;
    }
    .brand .sub{
      color: var(--muted);
      font-size: 12px;
      margin-top: 2px;
    }

    .topActions{
      display:flex;
      align-items:center;
      gap:10px;
    }

    .btn{
      border: 1px solid var(--line);
      background: linear-gradient(180deg, #1d2a66aa, #111a44aa);
      color: var(--text);
      padding: 10px 14px;
      border-radius: 14px;
      cursor:pointer;
      box-shadow: 0 12px 30px rgba(0,0,0,.25);
      transition: transform .12s ease, filter .12s ease, border-color .12s ease;
      user-select:none;
      font-weight:600;
      display:inline-flex;
      align-items:center;
      gap:8px;
    }
    .btn:hover{ transform: translateY(-1px); filter: brightness(1.05); border-color:#3d58c9aa; }
    .btn:active{ transform: translateY(0px); filter: brightness(.98); }
    .btn.primary{
      border-color: #ffd16677;
      background: linear-gradient(180deg, #ffcf5e, #ff9f1c);
      color:#1a1230;
      box-shadow: 0 14px 38px rgba(255,159,28,.25);
    }
    .btn.danger{
      border-color: #ef476f88;
      background: linear-gradient(180deg, #ef476f, #a90e36);
    }
    .btn.ghost{
      background: linear-gradient(180deg, #0f1430aa, #0b0f22aa);
    }
    .btn.small{ padding: 9px 12px; border-radius: 12px; font-size: 13px; }

    .pill{
      padding: 8px 12px;
      border:1px solid var(--line);
      background: linear-gradient(180deg, #0f1630cc, #0b122bcc);
      border-radius: 999px;
      color: var(--muted);
      font-size: 12px;
      display:flex;
      gap:8px;
      align-items:center;
    }
    .dot{
      width:10px; height:10px;
      border-radius:999px;
      background: var(--accent2);
      box-shadow: 0 0 18px rgba(6,214,160,.6);
      animation: pulse 1.4s ease-in-out infinite;
    }
    @keyframes pulse{
      0%,100%{ transform: scale(1); opacity:.7; }
      50%{ transform: scale(1.25); opacity:1; }
    }

    /* بطاقات / شاشات */
    .screen{
      display:none;
      margin-top: 12px;
    }
    .screen.active{ display:block; }

    .grid{
      display:grid;
      grid-template-columns: 1.1fr .9fr;
      gap:16px;
    }
    @media (max-width: 900px){
      .grid{ grid-template-columns: 1fr; }
    }

    .card{
      background: linear-gradient(180deg, var(--card), var(--card2));
      border: 1px solid var(--line);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 18px;
      position:relative;
      overflow:hidden;
    }
    .card::before{
      content:"";
      position:absolute; inset:-60%;
      background: radial-gradient(circle at 30% 30%, #4cc9f011, transparent 55%),
                  radial-gradient(circle at 70% 55%, #ffd16614, transparent 55%),
                  radial-gradient(circle at 45% 70%, #ef476f12, transparent 55%);
      transform: rotate(12deg);
      pointer-events:none;
    }
    .card > *{ position:relative; z-index:1; }

    .cardTitle{
      margin:0 0 8px 0;
      font-size: 18px;
    }
    .hint{
      margin:0 0 14px 0;
      color: var(--muted);
      line-height: 1.7;
      font-size: 13px;
    }

    .formRow{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:12px;
      margin-top: 10px;
    }
    @media (max-width: 520px){
      .formRow{ grid-template-columns:1fr; }
    }
    label{
      display:block;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 6px;
    }
    input{
      width:100%;
      padding: 12px 12px;
      border-radius: 14px;
      border:1px solid #33408a66;
      background: #0a1026cc;
      color: var(--text);
      outline:none;
      transition: border-color .12s ease, transform .12s ease;
    }
    input:focus{
      border-color:#4cc9f0aa;
      transform: translateY(-1px);
    }

    .startBanner{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:14px;
      flex-wrap:wrap;
      margin-top: 14px;
      padding-top: 14px;
      border-top:1px dashed #2a3a7a66;
    }

    /* لوحة معلومات اللعبة */
    .hud{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      align-items:center;
      justify-content:space-between;
      margin-bottom: 12px;
    }
    .stats{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      align-items:center;
    }
    .statBox{
      border:1px solid var(--line);
      background: linear-gradient(180deg, #0f1630cc, #0b122bcc);
      padding: 10px 12px;
      border-radius: 14px;
      min-width: 140px;
      box-shadow: 0 14px 35px rgba(0,0,0,.22);
    }
    .statLabel{
      color: var(--muted);
      font-size: 11px;
      margin-bottom: 6px;
    }
    .statValue{
      font-size: 18px;
      font-weight: 800;
    }
    .statValue.good{ color: var(--accent2); }
    .statValue.bad{ color: var(--danger); }
    .statValue.sum{ color: var(--accent); }

    .progressWrap{
      flex: 1;
      min-width: 260px;
      max-width: 520px;
      border:1px solid var(--line);
      background: linear-gradient(180deg, #0f1630cc, #0b122bcc);
      border-radius: 999px;
      padding: 8px;
      box-shadow: 0 14px 35px rgba(0,0,0,.22);
      position:relative;
      overflow:hidden;
    }
    .progressBar{
      height: 14px;
      border-radius: 999px;
      width: 0%;
      background: linear-gradient(90deg, #4cc9f0, #06d6a0, #ffd166);
      box-shadow: 0 0 18px rgba(76,201,240,.35);
      transition: width .35s ease;
    }
    .progressText{
      position:absolute;
      inset:0;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size: 12px;
      color: #e9edff;
      text-shadow: 0 2px 12px rgba(0,0,0,.45);
      pointer-events:none;
      font-weight:700;
    }

    /* منطقة المرحلة والسؤال */
    .stageHeader{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      margin-bottom: 10px;
      flex-wrap:wrap;
    }
    .stageBadge{
      padding: 8px 12px;
      border-radius: 999px;
      border:1px solid #ffd16655;
      background: linear-gradient(180deg, #2b1f0bcc, #14100bcc);
      color: #ffe6a7;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: .3px;
      display:flex; align-items:center; gap:8px;
    }

    .arena{
      position:relative;
      border-radius: var(--radius);
      border: 1px solid var(--line);
      background:
        radial-gradient(900px 340px at 50% 10%, rgba(255,209,102,.10), transparent 60%),
        radial-gradient(700px 320px at 60% 60%, rgba(76,201,240,.10), transparent 60%),
        linear-gradient(180deg, #0b1030cc, #0b0f22cc);
      min-height: 320px;
      padding: 18px;
      overflow:hidden;
      box-shadow: var(--shadow);
    }

    /* شعلة متحركة */
    .torch{
      width: 220px;
      max-width: 90%;
      margin: 10px auto 8px;
      position:relative;
      filter: drop-shadow(0 16px 30px rgba(255,159,28,.22));
    }
    .flame{
      width: 170px;
      height: 210px;
      margin: 0 auto;
      position:relative;
    }
    .flame::before,
    .flame::after{
      content:"";
      position:absolute;
      inset:0;
      border-radius: 50% 50% 45% 45%;
      background:
        radial-gradient(circle at 50% 35%, rgba(255,255,255,.9), rgba(255,255,255,0) 42%),
        radial-gradient(circle at 50% 55%, rgba(255,209,102,.95), rgba(255,209,102,0) 62%),
        radial-gradient(circle at 50% 70%, rgba(255,159,28,.95), rgba(255,159,28,0) 70%),
        radial-gradient(circle at 50% 85%, rgba(239,71,111,.75), rgba(239,71,111,0) 72%);
      transform-origin: 50% 85%;
      animation: flameMove 1.25s ease-in-out infinite;
      opacity:.98;
    }
    .flame::after{
      inset: 18px 34px 40px;
      opacity:.9;
      filter: blur(1px);
      animation-duration: .95s;
      animation-direction: alternate-reverse;
    }

    @keyframes flameMove{
      0%   { transform: rotate(-2deg) scaleY(.98) scaleX(.98); }
      25%  { transform: rotate(2.5deg) scaleY(1.02) scaleX(1.0); }
      50%  { transform: rotate(-1deg) scaleY(1.03) scaleX(1.01); }
      75%  { transform: rotate(2deg) scaleY(.99) scaleX(1.02); }
      100% { transform: rotate(-2deg) scaleY(1.02) scaleX(.99); }
    }

    .handle{
      width: 110px;
      height: 70px;
      margin: -10px auto 0;
      border-radius: 16px 16px 18px 18px;
      background: linear-gradient(180deg, #2a2f44, #13182b);
      border:1px solid #3a4a9a55;
      position:relative;
      box-shadow: 0 12px 24px rgba(0,0,0,.35);
    }
    .handle::before{
      content:"";
      position:absolute;
      left: 14px; right: 14px;
      top: 16px; height: 10px;
      border-radius: 10px;
      background: linear-gradient(90deg, #4cc9f055, #ffd16655);
      filter: blur(.2px);
      opacity:.9;
    }

    .questionBubble{
      margin: 10px auto 0;
      max-width: 740px;
      padding: 14px 16px;
      border-radius: 16px;
      border:1px solid #ffd16655;
      background: linear-gradient(180deg, rgba(30,18,6,.55), rgba(12,12,24,.55));
      box-shadow: 0 18px 40px rgba(0,0,0,.35);
      position:relative;
    }
    .questionBubble::before{
      content:"";
      position:absolute;
      top:-12px;
      left: 60px;
      width: 26px; height: 26px;
      background: inherit;
      border-left:1px solid #ffd16655;
      border-top:1px solid #ffd16655;
      transform: rotate(45deg);
      border-radius: 4px;
    }
    .questionText{
      font-size: 20px;
      font-weight: 900;
      text-align:center;
      letter-spacing:.2px;
      line-height: 1.7;
    }
    @media (max-width: 520px){
      .questionText{ font-size: 18px; }
    }

    .choices{
      display:grid;
      grid-template-columns: repeat(5, 1fr);
      gap:10px;
      margin: 16px auto 0;
      max-width: 800px;
    }
    @media (max-width: 760px){
      .choices{ grid-template-columns: repeat(3, 1fr); }
    }
    @media (max-width: 520px){
      .choices{ grid-template-columns: repeat(2, 1fr); }
    }

    .choice{
      border:1px solid #3a4a9a66;
      background: linear-gradient(180deg, #141c3dcc, #0b1026cc);
      border-radius: 16px;
      padding: 12px 10px;
      font-size: 18px;
      font-weight: 900;
      color: var(--text);
      cursor:pointer;
      transition: transform .12s ease, border-color .12s ease, filter .12s ease;
      box-shadow: 0 12px 28px rgba(0,0,0,.25);
      position:relative;
      overflow:hidden;
    }
    .choice:hover{
      transform: translateY(-2px);
      border-color:#4cc9f0aa;
      filter: brightness(1.06);
    }
    .choice:active{ transform: translateY(-1px); filter: brightness(1.0); }

    .choice.correct{
      border-color: rgba(6,214,160,.9);
      box-shadow: 0 0 0 2px rgba(6,214,160,.18), 0 16px 34px rgba(6,214,160,.12);
    }
    .choice.wrong{
      border-color: rgba(239,71,111,.95);
      box-shadow: 0 0 0 2px rgba(239,71,111,.18), 0 16px 34px rgba(239,71,111,.12);
    }
    .choice.disabled{
      opacity:.75;
      cursor:not-allowed;
      transform:none !important;
      filter: none !important;
    }

    .feedback{
      margin: 14px auto 0;
      max-width: 740px;
      text-align:center;
      font-weight:800;
      color: var(--muted);
      min-height: 24px;
    }
    .feedback.good{ color: var(--accent2); }
    .feedback.bad{ color: var(--danger); }

    /* شاشة الشهادة */
    .certificateWrap{
      position:relative;
      padding: 14px;
    }
    .certificate{
      position:relative;
      z-index:2;
      background: linear-gradient(180deg, rgba(255,255,255,.94), rgba(245,248,255,.92));
      color:#1b1d2a;
      border-radius: 18px;
      border: 8px solid rgba(255,209,102,.85);
      box-shadow: 0 24px 70px rgba(0,0,0,.35);
      padding: 22px 18px;
      max-width: 860px;
      margin: 0 auto;
    }
    .certTop{
      display:flex; align-items:center; justify-content:space-between; gap:10px; flex-wrap:wrap;
    }
    .certSeal{
      width:64px; height:64px; border-radius: 999px;
      background: conic-gradient(from 210deg, #ff9f1c, #ffd166, #06d6a0, #4cc9f0, #ef476f, #ff9f1c);
      box-shadow: 0 12px 30px rgba(0,0,0,.2);
      position:relative;
    }
    .certSeal::after{
      content:"★";
      position:absolute; inset:0;
      display:flex; align-items:center; justify-content:center;
      font-size: 30px;
      color:#fff;
      text-shadow: 0 4px 18px rgba(0,0,0,.35);
    }
    .certTitle{
      margin: 0;
      font-size: 22px;
      font-weight: 900;
      letter-spacing:.3px;
    }
    .certSub{
      margin: 6px 0 0;
      color:#3a3f5a;
      font-weight:700;
    }
    .certBody{
      margin-top: 18px;
      border-top: 1px dashed rgba(30,40,90,.25);
      padding-top: 16px;
      line-height: 2;
      font-size: 16px;
      font-weight:700;
    }
    .certHighlight{
      background: rgba(255,209,102,.35);
      padding: 2px 8px;
      border-radius: 10px;
      font-weight: 900;
    }
    .certFooter{
      margin-top: 18px;
      display:flex; justify-content:space-between; gap:10px; flex-wrap:wrap;
      border-top: 1px dashed rgba(30,40,90,.25);
      padding-top: 14px;
      color:#3a3f5a;
      font-weight:700;
      font-size: 13px;
    }

    /* Canvas مفرقعات فوق الشهادة */
    #fireworks{
      position:absolute;
      inset: 0;
      width:100%;
      height:100%;
      z-index:3;
      pointer-events:none;
    }

    .center{ text-align:center; }

    /* للطباعة: نخفي عناصر اللعبة ونُظهر الشهادة فقط */
    @media print{
      body{ background:#fff !important; }
      header, .noPrint{ display:none !important; }
      .app{ padding:0 !important; max-width:100% !important; }
      .screen{ display:none !important; }
      #screenEnd{ display:block !important; }
      #fireworks{ display:none !important; }
      .certificate{ box-shadow:none !important; border-color:#d7b24a !important; }
    }
  </style>
</head>

<body>
  <div class="stars"></div>

  <div class="app">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div>
          <h1>مغامرة شعلة الاستفهام</h1>
          <div class="sub">لعبة تفاعلية – الصف الثاني – أدوات الاستفهام</div>
        </div>
      </div>

      <div class="topActions noPrint">
        <div class="pill" title="حالة الصوت">
          <span class="dot" id="audioDot"></span>
          <span id="audioStateText">الموسيقا: جاهزة</span>
        </div>
        <button class="btn small ghost" id="btnToggleMusic" title="تشغيل/إيقاف الموسيقا">
          🔊 <span>الموسيقا</span>
        </button>
      </div>
    </header>

    <!-- شاشة البداية -->
    <section class="screen active" id="screenStart">
      <div class="grid">
        <div class="card">
          <h2 class="cardTitle">ابدأ المغامرة!</h2>
          <p class="hint">
            اكتب اسمك وصفّك، ثم انطلق مع <b>شعلة الاستفهام</b> عبر 5 مراحل.
            اختر أداة الاستفهام الصحيحة لكل سؤال لتحصل على النقاط!
          </p>

          <div class="formRow">
            <div>
              <label for="studentName">اسم الطالب/ة</label>
              <input id="studentName" type="text" placeholder="مثال: سارة" maxlength="30" />
            </div>
            <div>
              <label for="studentClass">الصف</label>
              <input id="studentClass" type="text" placeholder="مثال: الثاني / 2A" maxlength="20" />
            </div>
          </div>

          <div class="startBanner">
            <button class="btn primary" id="btnStart">🚀 ابدأ المغامرة</button>
            <div class="pill">⭐ القاعدة: صحيح +10 | خطأ -5 (لا ينزل المجموع تحت 0)</div>
          </div>
        </div>

        <div class="card">
          <h2 class="cardTitle">هدف اللعبة</h2>
          <p class="hint">
            التمييز بين أدوات الاستفهام الأساسية للصف الثاني:
            <b>ما / أين / متى / ماذا / لماذا</b>.
          </p>
          <div class="hint" style="margin-top:12px;"><b>نصيحة:</b> اقرأ الجملة جيدًا، ثم اختر الأداة التي تناسب السؤال.</div>
          <div class="hint" style="margin-top:12px; border-top:1px dashed #2a3a7a66; padding-top:12px;">
            <b>ملاحظة تقنية:</b> الصوت يبدأ بعد الضغط على “ابدأ المغامرة”.
          </div>
        </div>
      </div>
    </section>

    <!-- شاشة اللعبة -->
    <section class="screen" id="screenGame">
      <div class="hud noPrint">
        <div class="stats">
          <div class="statBox">
            <div class="statLabel">المجموع</div>
            <div class="statValue sum" id="sumScore">0</div>
          </div>
          <div class="statBox">
            <div class="statLabel">نقاط مكتسبة</div>
            <div class="statValue good" id="gainedScore">0</div>
          </div>
          <div class="statBox">
            <div class="statLabel">نقاط مفقودة</div>
            <div class="statValue bad" id="lostScore">0</div>
          </div>
        </div>

        <div class="progressWrap" aria-label="شريط تقدم">
          <div class="progressBar" id="progressBar"></div>
          <div class="progressText" id="progressText">0 / 5</div>
        </div>
      </div>

      <div class="stageHeader noPrint">
        <div class="stageBadge" id="stageBadge">🗺️ المرحلة 1</div>
        <div class="pill" id="playerPill">👤 اللاعب: — | الصف: —</div>
      </div>

      <div class="arena">
        <div class="torch" aria-hidden="true">
          <div class="flame"></div>
          <div class="handle"></div>
        </div>

        <div class="questionBubble">
          <div class="questionText" id="questionText">...</div>
        </div>

        <div class="choices" id="choices"></div>

        <div class="feedback" id="feedback"></div>
      </div>

      <div class="center noPrint" style="margin-top: 14px;">
        <button class="btn ghost" id="btnRestartMid">🔁 إعادة من البداية</button>
      </div>
    </section>

    <!-- شاشة النهاية / الشهادة -->
    <section class="screen" id="screenEnd">
      <div class="card certificateWrap">
        <canvas id="fireworks"></canvas>

        <div class="certificate" id="certificate">
          <div class="certTop">
            <div>
              <h2 class="certTitle">شهادة شكر وتقدير</h2>
              <p class="certSub">مغامرة شعلة الاستفهام – أدوات الاستفهام</p>
            </div>
            <div class="certSeal" aria-hidden="true"></div>
          </div>

          <div class="certBody">
            نشهد بأن الطالب/ة: <span class="certHighlight" id="certName">—</span><br/>
            من الصف: <span class="certHighlight" id="certClass">—</span><br/>
            قد أنهى/أنهت المغامرة بنجاح، وحقق/حققت نتيجة نهائية قدرها:
            <span class="certHighlight" id="certScore">0</span> نقطة.<br/><br/>
            <span class="certHighlight">لك وافر الشكر والتقدير يا مجتهد.</span>
          </div>

          <div class="certFooter">
            <div>🗓️ التاريخ: <span id="certDate"></span></div>
            <div>🏅 استمر/استمري في التعلّم… أنت بطل الاستفهام!</div>
          </div>
        </div>

        <div class="center noPrint" style="margin-top: 14px; display:flex; gap:10px; justify-content:center; flex-wrap:wrap;">
          <button class="btn primary" id="btnPrint">🖨️ طباعة / حفظ PDF</button>
          <button class="btn" id="btnPlayAgain">🎮 العب مرة أخرى</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    /************************************************************
     * مغامرة شعلة الاستفهام
     * - ملف واحد: HTML + CSS + JS
     * - بدون مكتبات/ملفات خارجية
     * - Web Audio API (موسيقا حماسية مستمرة + مؤثرات)
     * - Canvas للمفرقعات
     ************************************************************/

    // ======= عناصر الواجهة =======
    const screenStart = document.getElementById('screenStart');
    const screenGame  = document.getElementById('screenGame');
    const screenEnd   = document.getElementById('screenEnd');

    const studentNameInput  = document.getElementById('studentName');
    const studentClassInput = document.getElementById('studentClass');
    const btnStart = document.getElementById('btnStart');

    const btnToggleMusic = document.getElementById('btnToggleMusic');

    const stageBadge = document.getElementById('stageBadge');
    const playerPill = document.getElementById('playerPill');

    const questionText = document.getElementById('questionText');
    const choicesWrap  = document.getElementById('choices');
    const feedback     = document.getElementById('feedback');

    const sumScoreEl    = document.getElementById('sumScore');
    const gainedScoreEl = document.getElementById('gainedScore');
    const lostScoreEl   = document.getElementById('lostScore');

    const progressBar  = document.getElementById('progressBar');
    const progressText = document.getElementById('progressText');

    const btnRestartMid = document.getElementById('btnRestartMid');

    const certName  = document.getElementById('certName');
    const certClass = document.getElementById('certClass');
    const certScore = document.getElementById('certScore');
    const certDate  = document.getElementById('certDate');

    const btnPrint     = document.getElementById('btnPrint');
    const btnPlayAgain = document.getElementById('btnPlayAgain');

    const fwCanvas = document.getElementById('fireworks');

    // ======= الأسئلة (مضبوطة كما طلبتِ) =======
    const QUESTIONS = [
      { text: "…… اسمك؟",           answer: "ما"     },
      { text: "…… تلعب الآن؟",      answer: "أين"    },
      { text: "…… تبدأ الحصة؟",     answer: "متى"    },
      { text: "…… تريد أن تأكل؟",   answer: "ماذا"   },
      { text: "…… تأخرت عن الدرس؟", answer: "لماذا"  },
    ];
    const ALL_CHOICES = ["ما", "أين", "متى", "ماذا", "لماذا"];

    // ======= حالة اللعبة =======
    let player = { name: "", class: "" };
    let idx = 0;
    let locked = false;
    let sum = 0, gained = 0, lost = 0;

    // ======= أدوات مساعدة =======
    function showScreen(which){
      screenStart.classList.remove('active');
      screenGame.classList.remove('active');
      screenEnd.classList.remove('active');
      which.classList.add('active');
    }

    function clampScore(){
      if(sum < 0) sum = 0;
    }

    function updateHUD(){
      sumScoreEl.textContent    = sum;
      gainedScoreEl.textContent = gained;
      lostScoreEl.textContent   = lost;

      const total = QUESTIONS.length;
      const done = idx;
      const pct = Math.round((done / total) * 100);
      progressBar.style.width = pct + "%";
      progressText.textContent = `${done} / ${total}`;

      stageBadge.textContent = `🗺️ المرحلة ${Math.min(idx+1, total)}`;
      playerPill.textContent = `👤 اللاعب: ${player.name || "—"} | الصف: ${player.class || "—"}`;
    }

    function setFeedback(msg, type){
      feedback.textContent = msg || "";
      feedback.classList.remove('good','bad');
      if(type === "good") feedback.classList.add('good');
      if(type === "bad")  feedback.classList.add('bad');
    }

    // ======= رسم السؤال والخيارات =======
    function renderQuestion(){
      locked = false;
      setFeedback("", "");
      const q = QUESTIONS[idx];
      questionText.textContent = q.text;

      choicesWrap.innerHTML = "";
      ALL_CHOICES.forEach(ch => {
        const b = document.createElement('button');
        b.className = "choice";
        b.textContent = ch;
        b.addEventListener('click', () => onChoose(ch));
        choicesWrap.appendChild(b);
      });

      updateHUD();
    }

    function disableChoices(){
      [...choicesWrap.querySelectorAll('.choice')].forEach(btn => {
        btn.classList.add('disabled');
        btn.disabled = true;
      });
    }

    function markCorrectWrong(selected, correct){
      [...choicesWrap.querySelectorAll('.choice')].forEach(btn => {
        if(btn.textContent === correct) btn.classList.add('correct');
        if(btn.textContent === selected && selected !== correct) btn.classList.add('wrong');
      });
    }

    // ======= منطق الإجابة =======
    function onChoose(choice){
      if(locked) return;
      locked = true;

      const q = QUESTIONS[idx];
      const isCorrect = (choice === q.answer);

      disableChoices();
      markCorrectWrong(choice, q.answer);

      if(isCorrect){
        gained += 10;
        sum += 10;
        setFeedback("✅ إجابة صحيحة! أحسنت/أحسنتِ (+10)", "good");
        AudioFX.playCorrect();
      }else{
        lost += 5;
        sum -= 5;
        clampScore();
        setFeedback(`❌ إجابة غير صحيحة. الإجابة الصحيحة هي: "${q.answer}" (-5)`, "bad");
        AudioFX.playWrong();
      }

      updateHUD();

      setTimeout(() => {
        idx++;
        if(idx >= QUESTIONS.length){
          endGame();
        }else{
          renderQuestion();
        }
      }, 900);
    }

    // ======= إنهاء اللعبة وإظهار الشهادة =======
    function endGame(){
      progressBar.style.width = "100%";
      progressText.textContent = `${QUESTIONS.length} / ${QUESTIONS.length}`;

      certName.textContent  = player.name || "—";
      certClass.textContent = player.class || "—";
      certScore.textContent = String(sum);

      const d = new Date();
      const yyyy = d.getFullYear();
      const mm = String(d.getMonth()+1).padStart(2,'0');
      const dd = String(d.getDate()).padStart(2,'0');
      certDate.textContent = `${dd}/${mm}/${yyyy}`;

      showScreen(screenEnd);

      Fireworks.startForSeconds(5.5);
    }

    function resetGame(){
      idx = 0;
      locked = false;
      sum = 0; gained = 0; lost = 0;
      updateHUD();
    }

    function restartAll(){
      resetGame();
      showScreen(screenStart);
      studentNameInput.focus();
    }

    /************************************************************
     * Web Audio API
     * موسيقا حماسية مستمرة طوال اللعبة + مؤثرات صح/خطأ
     ************************************************************/
    const AudioFX = (() => {
      let ctx = null;
      let masterGain = null;
      let musicGain  = null;
      let musicOn = false;

      // سيكوانسر
      let timer = null;
      let step = 0;
      let nextNoteTime = 0;
      const lookAhead = 0.12;
      const tickMs = 25;
      const bpm = 128;     // حماس
      const swing = 0.08;

      // Pad مستمر
      let padOscs = [];
      let padFilter = null;
      let padGain = null;
      let padLFO = null;

      function ensureContext(){
        if(!ctx){
          ctx = new (window.AudioContext || window.webkitAudioContext)();

          masterGain = ctx.createGain();
          musicGain  = ctx.createGain();

          masterGain.gain.value = 0.9;
          musicGain.gain.value  = 0.42;

          const comp = ctx.createDynamicsCompressor();
          comp.threshold.value = -18;
          comp.knee.value = 22;
          comp.ratio.value = 3.0;
          comp.attack.value = 0.01;
          comp.release.value = 0.12;

          musicGain.connect(comp);
          comp.connect(masterGain);
          masterGain.connect(ctx.destination);
        }
      }

      function setUIState(){
        const audioDot = document.getElementById("audioDot");
        const audioStateText = document.getElementById("audioStateText");

        if(musicOn){
          audioDot.style.background = "var(--accent2)";
          audioStateText.textContent = "الموسيقا: تعمل";
          btnToggleMusic.innerHTML = "🔊 <span>الموسيقا</span>";
        }else{
          audioDot.style.background = "var(--danger)";
          audioStateText.textContent = "الموسيقا: متوقفة";
          btnToggleMusic.innerHTML = "🔇 <span>الموسيقا</span>";
        }
      }

      // ===== أصوات الإيقاع =====
      function noiseBuffer(duration){
        const sr = ctx.sampleRate;
        const buffer = ctx.createBuffer(1, Math.floor(sr * duration), sr);
        const data = buffer.getChannelData(0);
        for(let i=0;i<data.length;i++) data[i] = (Math.random()*2 - 1);
        return buffer;
      }

      function kick(time){
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.type = "sine";
        o.frequency.setValueAtTime(165, time);
        o.frequency.exponentialRampToValueAtTime(55, time + 0.12);

        g.gain.setValueAtTime(0.0001, time);
        g.gain.exponentialRampToValueAtTime(0.95, time + 0.01);
        g.gain.exponentialRampToValueAtTime(0.0001, time + 0.18);

        o.connect(g);
        g.connect(musicGain);
        o.start(time);
        o.stop(time + 0.22);
      }

      function snare(time){
        const n = ctx.createBufferSource();
        n.buffer = noiseBuffer(0.25);

        const hp = ctx.createBiquadFilter();
        hp.type = "highpass";
        hp.frequency.value = 1400;

        const ng = ctx.createGain();
        ng.gain.setValueAtTime(0.0001, time);
        ng.gain.exponentialRampToValueAtTime(0.55, time + 0.01);
        ng.gain.exponentialRampToValueAtTime(0.0001, time + 0.20);

        n.connect(hp);
        hp.connect(ng);
        ng.connect(musicGain);

        const o = ctx.createOscillator();
        const og = ctx.createGain();
        o.type = "triangle";
        o.frequency.setValueAtTime(210, time);
        o.frequency.exponentialRampToValueAtTime(140, time + 0.08);

        og.gain.setValueAtTime(0.0001, time);
        og.gain.exponentialRampToValueAtTime(0.25, time + 0.01);
        og.gain.exponentialRampToValueAtTime(0.0001, time + 0.12);

        o.connect(og);
        og.connect(musicGain);

        n.start(time); n.stop(time + 0.25);
        o.start(time); o.stop(time + 0.14);
      }

      function hat(time, open=false){
        const n = ctx.createBufferSource();
        n.buffer = noiseBuffer(open ? 0.18 : 0.06);

        const bp = ctx.createBiquadFilter();
        bp.type = "bandpass";
        bp.frequency.value = 9500;
        bp.Q.value = 7;

        const g = ctx.createGain();
        g.gain.setValueAtTime(0.0001, time);
        g.gain.exponentialRampToValueAtTime(open ? 0.25 : 0.18, time + 0.005);
        g.gain.exponentialRampToValueAtTime(0.0001, time + (open ? 0.16 : 0.05));

        n.connect(bp);
        bp.connect(g);
        g.connect(musicGain);

        n.start(time);
        n.stop(time + (open ? 0.18 : 0.07));
      }

      function bass(time, freq, len=0.14){
        const o = ctx.createOscillator();
        const f = ctx.createBiquadFilter();
        const g = ctx.createGain();

        o.type = "sawtooth";
        o.frequency.setValueAtTime(freq, time);

        f.type = "lowpass";
        f.frequency.setValueAtTime(520, time);
        f.Q.value = 0.8;

        g.gain.setValueAtTime(0.0001, time);
        g.gain.exponentialRampToValueAtTime(0.22, time + 0.01);
        g.gain.exponentialRampToValueAtTime(0.0001, time + len);

        o.connect(f);
        f.connect(g);
        g.connect(musicGain);

        o.start(time);
        o.stop(time + len + 0.02);
      }

      // ===== Pad مستمر =====
      function startPad(){
        padFilter = ctx.createBiquadFilter();
        padFilter.type = "lowpass";
        padFilter.frequency.value = 720;
        padFilter.Q.value = 0.9;

        padGain = ctx.createGain();
        padGain.gain.value = 0.0001;

        padFilter.connect(padGain);
        padGain.connect(musicGain);

        const freqs = [220, 261.63, 329.63, 440]; // A3 C4 E4 A4
        padOscs = freqs.map((fr, i) => {
          const o = ctx.createOscillator();
          o.type = (i % 2 === 0) ? "sine" : "triangle";
          o.frequency.value = fr;
          o.connect(padFilter);
          o.start();
          return o;
        });

        padLFO = ctx.createOscillator();
        padLFO.type = "sine";
        padLFO.frequency.value = 0.09;

        const lfoGain = ctx.createGain();
        lfoGain.gain.value = 220;
        padLFO.connect(lfoGain);
        lfoGain.connect(padFilter.frequency);
        padLFO.start();

        const t = ctx.currentTime;
        padGain.gain.setValueAtTime(0.0001, t);
        padGain.gain.linearRampToValueAtTime(0.23, t + 1.0);
      }

      function stopPad(){
        if(!padGain) return;
        const t = ctx.currentTime;
        padGain.gain.cancelScheduledValues(t);
        padGain.gain.setValueAtTime(padGain.gain.value, t);
        padGain.gain.linearRampToValueAtTime(0.0001, t + 0.25);

        setTimeout(() => {
          padOscs.forEach(o => { try{o.stop();}catch(e){} });
          padOscs = [];
          try{ padLFO && padLFO.stop(); }catch(e){}
          padLFO = null;
          padFilter = null;
          padGain = null;
        }, 300);
      }

      // Patterns (16 خطوة)
      const KICK  = [1,0,0,0,  0,0,1,0,  1,0,0,0,  0,1,0,0];
      const SNARE = [0,0,0,0,  1,0,0,0,  0,0,0,0,  1,0,0,0];
      const HAT   = [1,0,1,0,  1,0,1,0,  1,0,1,0,  1,0,1,0];
      const BASSLINE = [
        110,0,110,0,  130.81,0,110,0,
        164.81,0,110,0,  98,0,110,0
      ];

      function scheduleStep(time, s){
        const secondsPerBeat = 60 / bpm;
        const secondsPerStep = secondsPerBeat / 4;
        const isOdd = (s % 2 === 1);
        const t = time + (isOdd ? swing * secondsPerStep : 0);

        if(KICK[s])  kick(t);
        if(SNARE[s]) snare(t);
        if(HAT[s])   hat(t, false);
        if(s === 15) hat(t, true);

        const b = BASSLINE[s];
        if(b) bass(t, b, 0.14);
      }

      function scheduler(){
        const secondsPerBeat = 60 / bpm;
        const secondsPerStep = secondsPerBeat / 4;

        while(nextNoteTime < ctx.currentTime + lookAhead){
          scheduleStep(nextNoteTime, step);
          nextNoteTime += secondsPerStep;
          step = (step + 1) % 16;
        }
      }

      function startMusic(){
        ensureContext();
        if(ctx.state === "suspended") ctx.resume();
        if(musicOn) return;

        musicOn = true;

        // Pad + سيكوانسر
        startPad();
        step = 0;
        nextNoteTime = ctx.currentTime + 0.05;
        timer = setInterval(scheduler, tickMs);

        // Fade in
        const t = ctx.currentTime;
        musicGain.gain.cancelScheduledValues(t);
        musicGain.gain.setValueAtTime(0.0001, t);
        musicGain.gain.exponentialRampToValueAtTime(0.42, t + 0.6);

        setUIState();
      }

      function stopMusic(){
        if(!ctx){ musicOn = false; setUIState(); return; }
        if(!musicOn){ setUIState(); return; }

        musicOn = false;

        if(timer) clearInterval(timer);
        timer = null;

        const t = ctx.currentTime;
        musicGain.gain.cancelScheduledValues(t);
        musicGain.gain.setValueAtTime(musicGain.gain.value, t);
        musicGain.gain.exponentialRampToValueAtTime(0.0001, t + 0.25);

        stopPad();
        setUIState();
      }

      function toggleMusic(){
        if(!musicOn) startMusic();
        else stopMusic();
      }

      // ===== مؤثرات الإجابة =====
      function noiseBurst(startTime, attack, release, cutoff, level){
        const duration = attack + release + 0.02;
        const sr = ctx.sampleRate;
        const buffer = ctx.createBuffer(1, Math.floor(sr*duration), sr);
        const data = buffer.getChannelData(0);
        for(let i=0;i<data.length;i++) data[i] = (Math.random()*2-1)*0.9;

        const src = ctx.createBufferSource();
        src.buffer = buffer;

        const g = ctx.createGain();
        g.gain.setValueAtTime(0.0001, startTime);
        g.gain.exponentialRampToValueAtTime(level, startTime + attack);
        g.gain.exponentialRampToValueAtTime(0.0001, startTime + attack + release);

        const f = ctx.createBiquadFilter();
        f.type = "lowpass";
        f.frequency.setValueAtTime(cutoff, startTime);

        src.connect(f);
        f.connect(g);
        g.connect(masterGain);

        src.start(startTime);
        src.stop(startTime + duration);
      }

      function playCorrect(){
        ensureContext();
        if(ctx.state === "suspended") ctx.resume();
        const now = ctx.currentTime;

        const o1 = ctx.createOscillator();
        const o2 = ctx.createOscillator();
        const g  = ctx.createGain();
        const hp = ctx.createBiquadFilter();

        o1.type="sine"; o2.type="triangle";
        o1.frequency.setValueAtTime(660, now);
        o2.frequency.setValueAtTime(990, now);

        hp.type="highpass"; hp.frequency.value=600;

        g.gain.setValueAtTime(0.0001, now);
        g.gain.exponentialRampToValueAtTime(0.6, now+0.02);
        g.gain.exponentialRampToValueAtTime(0.0001, now+0.25);

        o1.connect(hp); o2.connect(hp);
        hp.connect(g);
        g.connect(masterGain);

        o1.start(now); o2.start(now);
        o1.stop(now+0.28); o2.stop(now+0.28);

        noiseBurst(now, 0.10, 0.20, 1800, 0.5);
      }

      function playWrong(){
        ensureContext();
        if(ctx.state === "suspended") ctx.resume();
        const now = ctx.currentTime;

        const o = ctx.createOscillator();
        const g = ctx.createGain();
        const lp = ctx.createBiquadFilter();

        o.type="sawtooth";
        o.frequency.setValueAtTime(220, now);
        o.frequency.exponentialRampToValueAtTime(110, now+0.18);

        lp.type="lowpass";
        lp.frequency.setValueAtTime(900, now);
        lp.frequency.exponentialRampToValueAtTime(320, now+0.18);

        g.gain.setValueAtTime(0.0001, now);
        g.gain.exponentialRampToValueAtTime(0.55, now+0.02);
        g.gain.exponentialRampToValueAtTime(0.0001, now+0.22);

        o.connect(lp);
        lp.connect(g);
        g.connect(masterGain);

        o.start(now);
        o.stop(now+0.24);

        noiseBurst(now+0.01, 0.08, 0.18, 500, 0.35);
      }

      function initUI(){
        const audioDot = document.getElementById("audioDot");
        const audioStateText = document.getElementById("audioStateText");
        audioDot.style.background = "var(--accent2)";
        audioStateText.textContent = "الموسيقا: جاهزة";
        btnToggleMusic.innerHTML = "🔇 <span>الموسيقا</span>";
      }

      return { startMusic, stopMusic, toggleMusic, playCorrect, playWrong, initUI };
    })();

    // ======= مفرقعات Canvas =======
    const Fireworks = (() => {
      let ctx, w, h, raf = null;
      let particles = [];
      let running = false;

      function resize(){
        const rect = fwCanvas.getBoundingClientRect();
        fwCanvas.width  = Math.floor(rect.width * devicePixelRatio);
        fwCanvas.height = Math.floor(rect.height * devicePixelRatio);
        w = fwCanvas.width;
        h = fwCanvas.height;
        ctx = fwCanvas.getContext('2d');
      }

      function rand(min, max){ return Math.random() * (max - min) + min; }

      function launch(){
        const x = rand(w*0.2, w*0.8);
        const y = h * 0.85;
        const targetY = rand(h*0.15, h*0.45);
        particles.push({
          type: "rocket",
          x, y,
          vx: rand(-0.8, 0.8) * devicePixelRatio,
          vy: rand(-10, -13) * devicePixelRatio,
          ay: 0.18 * devicePixelRatio,
          targetY,
          life: 0
        });
      }

      function explode(x,y){
        const count = Math.floor(rand(45, 70));
        for(let i=0;i<count;i++){
          const a = rand(0, Math.PI*2);
          const sp = rand(2.2, 6.2) * devicePixelRatio;
          const life = rand(35, 70);
          particles.push({
            type:"spark",
            x, y,
            vx: Math.cos(a)*sp,
            vy: Math.sin(a)*sp,
            ay: 0.12 * devicePixelRatio,
            life,
            maxLife: life,
            size: rand(1.2, 2.6) * devicePixelRatio
          });
        }
      }

      function step(){
        if(!running) return;
        ctx.clearRect(0,0,w,h);

        if(Math.random() < 0.07) launch();

        for(let i=particles.length-1;i>=0;i--){
          const p = particles[i];

          if(p.type === "rocket"){
            p.life++;
            p.vy += p.ay;
            p.x += p.vx;
            p.y += p.vy;

            ctx.save();
            ctx.globalAlpha = 0.9;
            ctx.beginPath();
            ctx.arc(p.x, p.y, 2.4*devicePixelRatio, 0, Math.PI*2);
            ctx.fillStyle = "rgba(255,209,102,.95)";
            ctx.fill();
            ctx.restore();

            if(p.y <= p.targetY || p.life > 120){
              explode(p.x, p.y);
              particles.splice(i,1);
            }
          }else{
            p.life--;
            p.vy += p.ay;
            p.x += p.vx;
            p.y += p.vy;

            const fade = Math.max(p.life / p.maxLife, 0);
            const hue = (performance.now()*0.05 + (i*7)) % 360;

            ctx.save();
            ctx.globalAlpha = fade;
            ctx.beginPath();
            ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
            ctx.fillStyle = `hsl(${hue}, 95%, 65%)`;
            ctx.fill();
            ctx.restore();

            if(p.life <= 0 || p.y > h + 20*devicePixelRatio){
              particles.splice(i,1);
            }
          }
        }

        ctx.save();
        ctx.globalCompositeOperation = "lighter";
        ctx.globalAlpha = 0.08;
        ctx.fillStyle = "rgba(255,255,255,1)";
        ctx.fillRect(0,0,w,h);
        ctx.restore();

        raf = requestAnimationFrame(step);
      }

      function startForSeconds(seconds){
        resize();
        running = true;
        particles = [];
        cancelAnimationFrame(raf);
        step();

        setTimeout(() => {
          running = false;
          cancelAnimationFrame(raf);
          ctx.clearRect(0,0,w,h);
          particles = [];
        }, Math.max(1000, seconds * 1000));
      }

      window.addEventListener('resize', () => {
        if(screenEnd.classList.contains('active')) resize();
      });

      return { startForSeconds };
    })();

    // ======= أحداث =======
    AudioFX.initUI();

    btnToggleMusic.addEventListener('click', () => {
      AudioFX.toggleMusic();
    });

    btnStart.addEventListener('click', () => {
      const name = (studentNameInput.value || "").trim();
      const cls  = (studentClassInput.value || "").trim();

      player.name  = name || "طالب مجتهد";
      player.class = cls  || "الصف الثاني";

      // موسيقا حماسية تبدأ وتستمر طوال اللعبة
      AudioFX.startMusic();

      resetGame();
      showScreen(screenGame);
      renderQuestion();
    });

    btnRestartMid.addEventListener('click', () => {
      restartAll();
    });

    btnPrint.addEventListener('click', () => {
      window.print();
    });

    btnPlayAgain.addEventListener('click', () => {
      showScreen(screenStart);
      studentNameInput.value  = player.name === "طالب مجتهد" ? "" : player.name;
      studentClassInput.value = player.class === "الصف الثاني" ? "" : player.class;
      studentNameInput.focus();
    });

    [studentNameInput, studentClassInput].forEach(inp => {
      inp.addEventListener('keydown', (e) => {
        if(e.key === "Enter") btnStart.click();
      });
    });

  </script>
</body>
</html>
