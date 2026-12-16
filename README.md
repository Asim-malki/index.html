# index.html
خلية الحروف-Letters challenge
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>خلية الحروف</title>
<link href="https://fonts.googleapis.com/css2?family=Lalezar&family=Tajawal:wght@500;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #16324f;
    --card: #ffffff;
    --ink: #14213d;
    --cell: #fff6d6;
    --a: #12a37a;
    --b: #f26b2c;
  }
  * {
    box-sizing: border-box;
  }
  body {
    margin: 0;
    background: var(--bg);
    color: #fff;
    font-family: 'Tajawal', Tahoma, sans-serif;
    text-align: center;
    padding: 12px;
    min-height: 100vh;
  }
  h1 {
    font: 400 clamp(32px, 7vw, 54px) 'Lalezar', Tahoma, sans-serif;
    margin: 4px 0 12px;
    color: #ffd23f;
  }
  button, input {
    font: 800 17px 'Tajawal', Tahoma, sans-serif;
    border: 0;
    border-radius: 10px;
    padding: 10px 16px;
  }
  button {
    cursor: pointer;
    background: #ffd23f;
    color: #14213d;
    transition: transform 0.15s ease, opacity 0.15s ease;
  }
  button:active {
    transform: scale(0.96);
  }
  .teams {
    display: flex;
    gap: 10px;
    justify-content: center;
    flex-wrap: wrap;
  }
  .team {
    padding: 8px 14px;
    border-radius: 12px;
    border: 4px solid transparent;
    transition: border-color 0.2s, transform 0.2s;
  }
  .team.on {
    border-color: #fff;
    transform: scale(1.03);
  }
  .team input {
    width: 150px;
    background: rgba(255, 255, 255, 0.15);
    color: #fff;
    text-align: center;
    padding: 4px 8px;
    margin-bottom: 4px;
  }
  .team small {
    display: block;
    font-size: 13px;
    opacity: 0.95;
  }
  #A { background: var(--a); }
  #B { background: var(--b); }

  #frame {
    max-width: 520px;
    margin: 18px auto;
    padding: 20px 16px 28px;
    border-radius: 24px;
    border: 14px solid;
    border-color: var(--b) var(--a);
    background: rgba(0, 0, 0, 0.15);
  }
  .row {
    display: flex;
    direction: ltr;
    width: 90%;
    margin-top: -4.2%;
  }
  .row:first-child {
    margin-top: 0;
  }
  .row:nth-child(even) {
    margin-left: 9.5%;
  }
  .hex {
    width: 20%;
    height: 0;
    padding: 0 0 22% 0;
    position: relative;
    border-radius: 0;
    background: var(--cell);
    color: var(--ink);
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    -webkit-clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    transform: scale(0.94);
  }
  .hex span {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font: 400 clamp(26px, 7vw, 48px) 'Lalezar', Tahoma, sans-serif;
  }
  .hex.A { background: var(--a); color: #fff; }
  .hex.B { background: var(--b); color: #fff; }

  #msg {
    font-size: 20px;
    font-weight: 800;
    margin: 12px 0;
    min-height: 28px;
  }

  /* نافذة السؤال المخصصة بدلاً من dialog */
  .modal-backdrop {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.75);
    z-index: 999;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.open {
    display: flex;
  }
  .modal-box {
    width: min(94vw, 560px);
    border-radius: 18px;
    padding: 22px;
    text-align: center;
    background: var(--card);
    color: var(--ink);
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
  }
  #time {
    font: 400 42px 'Lalezar', sans-serif;
    color: #d90429;
    min-height: 46px;
  }
  #q {
    font-size: clamp(20px, 4.5vw, 28px);
    font-weight: 800;
    margin: 10px 0 16px;
    line-height: 1.4;
  }
  #opts {
    display: grid;
    gap: 8px;
    grid-template-columns: 1fr 1fr;
    margin-bottom: 12px;
  }
  #opts div {
    background: #eef2f7;
    border-radius: 10px;
    padding: 10px;
    font-size: 19px;
    font-weight: 800;
  }
  #ans {
    font-size: 24px;
    color: #0b7a5a;
    min-height: 32px;
    font-weight: 800;
    margin: 10px 0;
  }
  .btns {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    justify-content: center;
    margin-top: 12px;
  }
</style>
</head>
<body>

<h1>خلية الحروف</h1>

<div class="teams">
  <div class="team" id="A">
    <input value="الفريق الأخضر" aria-label="اسم الفريق الأخضر">
    <small>يوصل من اليمين لليسار</small>
  </div>
  <div class="team" id="B">
    <input value="الفريق البرتقالي" aria-label="اسم الفريق البرتقالي">
    <small>يوصل من فوق لتحت</small>
  </div>
</div>

<div id="frame"></div>
<p id="msg" aria-live="polite"></p>
<button id="newBtn">لعبة جديدة</button>

<div class="modal-backdrop" id="modal">
  <div class="modal-box">
    <div id="time"></div>
    <p id="q"></p>
    <div id="opts"></div>
    <p id="ans"></p>
    <div class="btns">
      <button id="showBtn">إظهار الجواب</button>
      <button id="otherBtn">سؤال اختيارات بداله</button>
      <button id="timerBtn">ابدأ 30 ثانية</button>
    </div>
    <div class="btns">
      <button id="waBtn" style="background:var(--a);color:#fff"></button>
      <button id="wbBtn" style="background:var(--b);color:#fff"></button>
      <button id="closeBtn" style="background:#dde3ea">ولا أحد</button>
    </div>
  </div>
</div>

<script>
const L = `أ|أكبر قارة في العالم؟|آسيا
ب|ما عاصمة العراق؟|بغداد
ت|دولة عربية في شمال أفريقيا عاصمتها تحمل اسمها؟|تونس
ث|حيوان مشهور بالمكر والدهاء؟|ثعلب
ج|حيوان يلقب بسفينة الصحراء؟|جمل
ح|ما أضخم حيوان يعيش على الأرض حاليًا؟|حوت (الأزرق)
خ|فصل تتساقط فيه أوراق الأشجار؟|خريف
د|ما عاصمة سوريا؟|دمشق
ذ|معدن ثمين رمزه الكيميائي Au؟|ذهب
ر|ما عاصمة السعودية؟|الرياض
ز|ما أطول حيوان في العالم؟|زرافة
س|ما عاصمة كوريا الجنوبية؟|سيول
ش|النجم الذي تدور حوله الأرض؟|الشمس
ص|ما عاصمة اليمن؟|صنعاء
ض|حيوان برمائي يبدأ حياته على شكل أبو ذنيبة؟|ضفدع
ط|ما عاصمة اليابان؟|طوكيو
ظ|اسم آخر للغزال؟|ظبي
ع|ما عاصمة الأردن؟|عمّان
غ|من أضخم أنواع القردة؟|غوريلا
ف|دولة يوجد فيها برج إيفل؟|فرنسا
ق|ما عاصمة مصر؟|القاهرة
ك|ما عاصمة أستراليا؟|كانبرا
ل|فاكهة حمضية صفراء؟|ليمون
م|الكوكب الأحمر؟|المريخ
ن|أشهر نهر يمر بمصر والسودان؟|النيل
هـ|أكبر دولة في العالم من حيث السكان؟|الهند
و|ما عاصمة الولايات المتحدة؟|واشنطن
ي|دولة عربية عاصمتها صنعاء؟|اليمن`.split('\n').map(s => s.split('|'));

const M = `أكبر دولة مساحة؟|الصين|كندا|روسيا|الولايات المتحدة|2
الكوكب الأحمر؟|الزهرة|المريخ|المشتري|زحل|1
مؤسس الدولة السعودية الأولى؟|الملك عبدالعزيز|الإمام تركي بن عبدالله|الإمام محمد بن سعود|الإمام فيصل بن تركي|2
عاصمة أستراليا؟|سيدني|ملبورن|كانبرا|بيرث|2
عدد عظام الإنسان البالغ؟|186|206|226|246|1
أكبر محيط؟|الأطلسي|الهندي|المتجمد الشمالي|الهادئ|3
من رسم الموناليزا؟|فان جوخ|بيكاسو|دافنشي|مايكل أنجلو|2
أين تقع إسطنبول؟|اليونان|تركيا|بلغاريا|إيطاليا|1
العنصر الذي رمزه O؟|الذهب|الأكسجين|الهيدروجين|الحديد|1
متى انتهت الحرب العالمية الثانية؟|1939|1942|1945|1950|2
أكبر صحراء حارة؟|الربع الخالي|الصحراء الكبرى|غوبي|كالاهاري|1
اللغة الرسمية في البرازيل؟|الإسبانية|الإنجليزية|البرتغالية|الفرنسية|2
أول إنسان صعد إلى الفضاء؟|أرمسترونغ|غاغارين|ألدرن|جون غلين|1
عدد كواكب المجموعة الشمسية؟|7|8|9|10|1
عاصمة اليابان؟|أوساكا|كيوتو|طوكيو|هيروشيما|2
سفينة الصحراء؟|الحصان|الجمل|الفيل|الغزال|1
من طوّر المصباح العملي؟|إديسون|نيوتن|أينشتاين|غراهام بيل|0
أطول سور في العالم؟|سور برلين|سور الصين العظيم|سور هادريان|سور القسطنطينية|1
عملة اليابان؟|اليوان|الوون|الين|الروبية|2
أكثر غاز في الغلاف الجوي؟|الأكسجين|ثاني أكسيد الكربون|النيتروجين|الهيدروجين|2
قارة الأرجنتين؟|أوروبا|أمريكا الجنوبية|آسيا|أفريقيا|1
أسرع حيوان بري؟|الأسد|الفهد|النمر|الحصان|1
صاحب قوانين الحركة الثلاثة؟|أينشتاين|غاليليو|نيوتن|تسلا|2
عاصمة كندا؟|تورونتو|فانكوفر|مونتريال|أوتاوا|3
عدد ألوان قوس قزح؟|5|6|7|8|2
بلاد الشمس المشرقة؟|الصين|اليابان|كوريا الجنوبية|تايلاند|1
أصغر كوكب؟|المريخ|عطارد|الزهرة|نبتون|1
مقر الأمم المتحدة الرئيسي؟|لندن|باريس|نيويورك|جنيف|2
المعدن السائل في حرارة الغرفة؟|الحديد|الزئبق|النحاس|الألمنيوم|1
أكثر دولة سكانًا؟|الولايات المتحدة|الصين|الهند|إندونيسيا|2`.split('\n').map(s => s.split('|'));

const $ = id => document.getElementById(id);
const mix = a => a.map(x => [Math.random(), x]).sort((p, q) => p[0] - q[0]).map(p => p[1]);

let cells, turn, cur, pool, answer, tick, over;
const teamName = t => $(t).querySelector('input').value || (t === 'A' ? 'الفريق الأخضر' : 'الفريق البرتقالي');

function status(text) {
  $('A').classList.toggle('on', !over && turn === 'A');
  $('B').classList.toggle('on', !over && turn === 'B');
  $('msg').textContent = text || ('الدور على ' + teamName(turn) + '، اختاروا حرف');
}

function startGame() {
  pool = mix(M);
  turn = 'A';
  over = false;
  $('frame').innerHTML = '';
  cells = mix(L).slice(0, 25).map((q, i) => {
    if (i % 5 === 0) {
      $('frame').insertAdjacentHTML('beforeend', '<div class="row"></div>');
    }
    const b = document.createElement('button');
    b.type = 'button';
    b.className = 'hex';
    b.innerHTML = '<span>' + q[0] + '</span>';
    b.onclick = () => openCell(i);
    $('frame').lastChild.appendChild(b);
    return { q, b, own: null };
  });
  status();
}

function stopTimer() {
  clearInterval(tick);
  $('time').textContent = '';
}

function openCell(i) {
  const c = cells[i];
  if (over || c.own) return;
  cur = c;
  stopTimer();
  $('q').textContent = 'حرف (' + c.q[0] + '): ' + c.q[1];
  answer = c.q[2];
  $('opts').innerHTML = '';
  $('ans').textContent = '';
  $('waBtn').textContent = 'صح: ' + teamName('A');
  $('wbBtn').textContent = 'صح: ' + teamName('B');
  $('modal').classList.add('open');
}

function closeModal() {
  stopTimer();
  $('modal').classList.remove('open');
}

$('showBtn').onclick = () => {
  $('ans').textContent = answer;
};

$('otherBtn').onclick = () => {
  stopTimer();
  if (!pool.length) pool = mix(M);
  const m = pool.pop();
  $('q').textContent = m[0];
  answer = m[1 + Number(m[5])];
  $('ans').textContent = '';
  $('opts').innerHTML = '';
  m.slice(1, 5).forEach(o => {
    const d = document.createElement('div');
    d.textContent = o;
    $('opts').appendChild(d);
  });
};

$('timerBtn').onclick = () => {
  stopTimer();
  let s = 30;
  $('time').textContent = s;
  tick = setInterval(() => {
    s--;
    $('time').textContent = s > 0 ? s : 'انتهى الوقت!';
    if (s <= 0) clearInterval(tick);
  }, 1000);
};

function checkWin(t) {
  const todo = [];
  for (let i = 0; i < 25; i++) {
    if (cells[i].own === t && (t === 'A' ? i % 5 === 4 : i < 5)) {
      todo.push(i);
    }
  }
  const seen = new Set(todo);
  while (todo.length) {
    const i = todo.pop();
    const r = Math.floor(i / 5);
    const x = i % 5;
    if (t === 'A' ? x === 0 : r === 4) return true;
    const s = r % 2 === 1 ? 0 : -1;
    const neighbors = [
      [r, x - 1], [r, x + 1],
      [r - 1, x + s], [r - 1, x + s + 1],
      [r + 1, x + s], [r + 1, x + s + 1]
    ];
    neighbors.forEach(([a, b]) => {
      const j = a * 5 + b;
      if (a >= 0 && a < 5 && b >= 0 && b < 5 && cells[j].own === t && !seen.has(j)) {
        seen.add(j);
        todo.push(j);
      }
    });
  }
  return false;
}

function awardTeam(t) {
  cur.own = t;
  cur.b.classList.add(t);
  closeModal();
  if (checkWin(t)) {
    over = true;
    status('مبروك! فاز ' + teamName(t) + ' 🎉');
  } else {
    turn = turn === 'A' ? 'B' : 'A';
    status();
  }
}

$('waBtn').onclick = () => awardTeam('A');
$('wbBtn').onclick = () => awardTeam('B');
$('closeBtn').onclick = () => {
  closeModal();
  turn = turn === 'A' ? 'B' : 'A';
  status();
};
$('newBtn').onclick = startGame;

startGame();
</script>
</body>
</html>
