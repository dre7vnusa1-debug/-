<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>شحن شدات ببجي</title>
<style>
  * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
  body { background: #0f172a; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 16px; }
  .card { background: #1e293b; padding: 28px; border-radius: 16px; width: 100%; max-width: 420px; color: #e2e8f0; box-shadow: 0 10px 40px rgba(0,0,0,.5); }
  h1 { font-size: 20px; color: #fbbf24; margin: 0 0 6px; }
  p.sub { font-size: 13px; color: #94a3b8; margin: 0 0 20px; }
  label { display: block; font-size: 14px; margin-bottom: 6px; color: #cbd5e1; }
  input, select { width: 100%; padding: 12px; border-radius: 10px; border: 1px solid #334155; background: #0f172a; color: #e2e8f0; font-size: 15px; margin-bottom: 14px; }
  button { width: 100%; padding: 14px; border: none; border-radius: 10px; background: #fbbf24; color: #0f172a; font-weight: bold; font-size: 16px; cursor: pointer; }
  .msg { padding: 12px; border-radius: 10px; margin-top: 14px; font-size: 14px; display: none; }
  .msg.err { background: #7f1d1d; color: #fca5a5; display: block; }
  .msg.ok { background: #064e3b; color: #6ee7b7; display: block; }
  .fake-step { display: none; }
  .box { background: #0f172a; border: 1px dashed #475569; border-radius: 10px; padding: 14px; font-size: 13px; color: #94a3b8; margin-bottom: 14px; line-height: 1.7; }
  .joke { display: none; text-align: center; }
  .joke h2 { color: #fbbf24; font-size: 26px; margin: 10px 0; }
  .joke p { color: #cbd5e1; font-size: 15px; line-height: 1.8; }
</style>
</head>
<body>
<div class="card">

  <!-- الخطوة 1 -->
  <div id="step1">
    <h1>شحن شدات PUBG Mobile</h1>
    <p class="sub">اختر الكمية ثم أدخل معرف اللاعب</p>
    <label>كمية الشدات</label>
    <select id="amount">
      <option value="60">60 شدة</option>
      <option value="325">325 شدة</option>
      <option value="660">660 شدة</option>
      <option value="1800">1800 شدة</option>
    </select>
    <label>معرف اللاعب (Player ID)</label>
    <input id="playerId" type="text" inputmode="numeric" placeholder="مثال: 5123456789">
    <button id="nextBtn">متابعة</button>
    <div id="msg" class="msg"></div>
  </div>

  <!-- الخطوة 2: تظهر كأنها تطلب بريد/كلمة سر لكنها لا تحتوي حقول إدخال -->
  <div id="step2" class="fake-step">
    <h1>الخطوة الأخيرة</h1>
    <p class="sub">لإتمام الشحن، نحتاج بريدك الإلكتروني وكلمة السر</p>
    <div class="box">
      🔒 في هذه النسخة التجريبية لا توجد حقول لإدخال البريد أو كلمة السر.<br>
      اضغط الزر بالأسفل لرؤية النتيجة.
    </div>
    <button id="jokeBtn">أكمل الشحن</button>
  </div>

  <!-- المقلب -->
  <div id="joke" class="joke">
    <h2>😄 مقلب!</h2>
    <p>لم يتم طلب بريدك أو كلمة سرك، ولم يتم حفظ أو إرسال أي شيء.<br>
    أي موقع يطلب كلمة سر حسابك هو موقع تصيد.</p>
    <button id="resetBtn">إعادة المحاولة</button>
  </div>

</div>

<script>
  const step1 = document.getElementById('step1');
  const step2 = document.getElementById('step2');
  const joke = document.getElementById('joke');
  const msg = document.getElementById('msg');

  document.getElementById('nextBtn').addEventListener('click', () => {
    const id = document.getElementById('playerId').value.trim();
    if (!/^\d{8,12}$/.test(id)) {
      msg.className = 'msg err';
      msg.textContent = 'أدخل معرف لاعب وهمي مكوّن من 8 إلى 12 رقمًا.';
      return;
    }
    msg.className = 'msg';
    step1.style.display = 'none';
    step2.style.display = 'block';
  });

  document.getElementById('jokeBtn').addEventListener('click', () => {
    step2.style.display = 'none';
    joke.style.display = 'block';
  });

  document.getElementById('resetBtn').addEventListener('click', () => {
    document.getElementById('playerId').value = '';
    joke.style.display = 'none';
    step1.style.display = 'block';
  });
</script>
</body>
</html># -
