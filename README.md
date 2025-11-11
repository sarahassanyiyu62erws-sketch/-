<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>متابعين ع قد الإيد — إصدار 3.2.11.0</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-1: #0d1117;
    --bg-2: #161b22;
    --card: rgba(22,27,34,0.95);
    --accent: #00ff88;
    --muted: #98a0a6;
    --text: #fff;
  }
  :root.light{
    --bg-1: #f6f8fa;
    --bg-2: #ffffff;
    --card: rgba(255,255,255,0.98);
    --accent: #0b74de;
    --muted: #4b5563;
    --text: #111827;
  }

  *{box-sizing:border-box}
  body{
    margin:0;padding:30px;font-family:'Cairo',sans-serif;
    background: radial-gradient(1200px 600px at 10% 10%, rgba(11,116,222,0.06), transparent 10%),
                linear-gradient(to bottom, var(--bg-1), var(--bg-2) 70%);
    color:var(--text);
    display:flex;justify-content:center;
    min-height:100vh;
  }

  .wrap{width:100%;max-width:980px;display:grid;grid-template-columns:1fr 380px;gap:20px;align-items:start}
  @media(max-width:980px){ .wrap{grid-template-columns:1fr; padding-bottom:40px} }

  .card{
    background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
    border-radius:14px;padding:22px;border:1px solid rgba(255,255,255,0.03);
    box-shadow:0 12px 40px rgba(2,6,23,0.6), inset 0 1px 0 rgba(255,255,255,0.02);
  }

  header.sitebar{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
  .brand{display:flex;align-items:center;gap:12px}
  .logo {
    display:flex;align-items:center;gap:12px;font-weight:900;font-size:20px;color:var(--accent);
  }
  .logo-3d{
    width:54px;height:54px;border-radius:12px;
    background:linear-gradient(145deg,#ffffff22, #ffffff05);
    display:grid;place-items:center;font-weight:900;color:var(--bg-2);
    position:relative;box-shadow:0 12px 30px rgba(2,6,23,0.6);
    transform: perspective(800px) rotateX(12deg) rotateY(-10deg);
  }
  .logo-3d .icon{
    font-size:20px;filter:drop-shadow(0 6px 20px rgba(0,0,0,0.5));
  }
  .meta{font-size:13px;color:var(--muted)}

  .controls{display:flex;gap:10px;align-items:center}
  .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--text);padding:8px 10px;border-radius:10px;cursor:pointer}
  .btn-primary{background:var(--accent);color:var(--bg-2);padding:10px 14px;border-radius:10px;border:none;cursor:pointer;font-weight:800}

  .hero{display:flex;gap:18px;align-items:center;padding:18px;border-radius:12px;margin-bottom:14px;background:linear-gradient(90deg, rgba(255,255,255,0.02), transparent);border:1px solid rgba(255,255,255,0.02)}
  .hero-left{flex:1}
  .hero h1{margin:0;font-size:22px;color:#58a6ff}
  .hero p{margin:6px 0 0;color:var(--muted);font-size:14px}

  .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin-top:10px}
  .svc{background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.02);font-weight:700;color:var(--muted);font-size:14px;text-align:center}

  .order{
    position:sticky;top:28px;
  }
  .order .card{padding:18px}
  label{display:block;margin:10px 0 6px;font-weight:800;color:var(--muted);font-size:13px}
  input[type="text"], input[type="number"], select{
    width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--text);
  }

  .price{margin:12px 0;padding:12px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));font-weight:900;text-align:center;color:var(--accent);font-size:18px;box-shadow:inset 0 1px 0 rgba(255,255,255,0.02)}
  .cash{margin-top:12px;padding:12px;border-radius:10px;text-align:center;background:linear-gradient(90deg, rgba(0,0,0,0.35), rgba(0,0,0,0.2));border:1px solid rgba(0,255,136,0.08);font-weight:900;color:var(--accent)}
  .submit{margin-top:12px}

  .result{margin-top:14px;padding:12px;border-radius:8px;background:linear-gradient(90deg, rgba(0,255,136,0.04), rgba(0,255,136,0.01));border-left:4px solid var(--accent);display:none}

  .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.5);display:none;align-items:center;justify-content:center;z-index:60}
  .modal{background:var(--card);padding:18px;border-radius:12px;width:320px;color:var(--text);box-shadow:0 20px 60px rgba(2,6,23,0.6)}
  .modal h3{margin:0 0 8px}
  .switch{display:flex;gap:10px;align-items:center;margin-top:10px}
  .theme-option{display:flex;gap:10px;align-items:center;padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);cursor:pointer}
  .small-muted{font-size:13px;color:var(--muted);margin-top:8px}
  footer.small{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
  .version{font-weight:900;color:var(--muted);font-size:13px;margin-top:6px}
</style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <div class="site-head" style="display:flex;justify-content:space-between;align-items:flex-start;">
        <div>
          <div class="brand" style="gap:10px">
            <div class="logo">
              <div class="logo-3d" aria-hidden><div class="icon">👥</div></div>
              متابعين ع قد الإيد
            </div>
            <div style="margin-top:6px" class="meta">خدمات نمو سريعة — تصميم احترافي</div>
          </div>
        </div>
        <div class="controls" aria-hidden>
          <button id="helpBtn" class="btn-ghost" title="مساعدة عبر واتساب">مساعدة</button>
          <button id="settingsBtn" class="btn-ghost" title="الإعدادات (اللون / إصدار)">⚙️</button>
        </div>
      </div>

      <div class="hero" role="region" aria-label="معلومات">
        <div class="hero-left">
          <h1>نما حسابك بسرعة وآمان</h1>
          <p>اختر المنصة والنوع والكمية وسيظهر السعر تلقائيًا. الدفع عبر فودافون كاش.</p>

          <div class="services" aria-hidden>
            <div class="svc">تيك توك — تعزز الظهور</div>
            <div class="svc">انستقرام — تفاعل سريع</div>
            <div class="svc">يوتيوب — مشاهدات ومشتركين</div>
            <div class="svc">فيسبوك — متابعين ومشاركة</div>
          </div>
        </div>
      </div>
    </div>

    <aside class="order">
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div style="font-weight:900">إنشاء طلب جديد</div>
          <div style="font-size:12px;color:var(--muted)">النسخة: <span style="font-weight:800">3.2.11.0</span></div>
        </div>

        <form id="orderForm" style="margin-top:12px">
          <label for="account">اسم الحساب أو الرابط</label>
          <input id="account" type="text" placeholder="@username أو رابط" required />
          <label for="platform">المنصة</label>
          <select id="platform" required>
            <option value="تيك توك">تيك توك</option>
            <option value="انستقرام">انستقرام</option>
            <option value="يوتيوب">يوتيوب</option>
            <option value="فيسبوك">فيسبوك</option>
          </select>
          <label for="type">النوع</label>
          <select id="type" required>
            <option value="فيك">فيك</option>
            <option value="حقيقي">حقيقي</option>
          </select>
          <label for="followers">عدد المتابعين (≥ 1000)</label>
          <input id="followers" type="number" min="1" value="1000" required />

          <div class="price" id="priceBox">السعر: 50 جنيه</div>
          <div class="cash">رقم الكاش للدفع: <div style="font-weight:900;margin-top:6px">01066802370</div></div>

          <label for="fromNumber">رقم الهاتف الذي تم التحويل منه</label>
          <input id="fromNumber" type="text" placeholder="مثال: 01XXXXXXXXX" required />

          <div class="submit">
            <button type="submit" class="btn-primary">تأكيد الطلب</button>
          </div>
        </form>

        <div class="result" id="resultBox" role="status" aria-live="polite"></div>
        <div style="margin-top:10px;text-align:center">
          <button id="copyBtn" class="btn-ghost">نسخ رقم الكاش</button>
        </div>
      </div>
    </aside>
  </div>

  <div id="modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-hidden="true">
    <div class="modal" role="document">
      <h3>إعدادات العرض</h3>
      <div class="small-muted">اختر مظهر الموقع:</div>
      <div class="switch" style="margin-top:10px">
        <div id="optDark" class="theme-option" data-theme="dark" style="flex:1">
          <input type="radio" name="theme" id="rDark" checked style="transform:scale(1.1)"/> <label for="rDark" style="margin:0;font-weight:700">داكن</label>
        </div>
        <div id="optLight" class="theme-option" data-theme="light" style="flex:1">
          <input type="radio" name="theme" id="rLight" style="transform:scale(1.1)"/> <label for="rLight" style="margin:0;font-weight:700">فاتح</label>
        </div>
      </div>
      <div class="small-muted">الإصدار الحالي: <span class="version">3.2.11.0</span></div>
      <div style="display:flex;gap:8px;margin-top:12px;justify-content:flex-end">
        <button id="closeModal" class="btn-ghost">إغلاق</button>
      </div>
    </div>
  </div>

<script>
const typeEl = document.getElementById('type');
const followersEl = document.getElementById('followers');
const priceBox = document.getElementById('priceBox');
const form = document.getElementById('orderForm');
const resultBox = document.getElementById('resultBox');
const copyBtn = document.getElementById('copyBtn');

function calcPrice(){
  let type = typeEl.value;
  let followers = parseInt(followersEl.value) || 0;

  if(followers < 1000){
    alert('الحد الأدنى 1000 متابع');
    priceBox.innerText = 'الرجاء إدخال رقم ≥1000';
    return 0;
  }

  let pricePerFollower = (type === 'فيك') ? 0.05 : 0.1;
  let price = followers * pricePerFollower;
  priceBox.innerText = `السعر: ${price.toFixed(1)} جنيه`;
  return price;
}

typeEl.addEventListener('change', calcPrice);
followersEl.addEventListener('input', calcPrice);

form.addEventListener('submit', function(e){
  e.preventDefault();
  const account = document.getElementById('account').value.trim();
  const platform = document.getElementById('platform').value;
  const type = document.getElementById('type').value;
  const followers = parseInt(document.getElementById('followers').value);
  const fromNumber = document.getElementById('fromNumber').value.trim();
  if(!account || !fromNumber) { alert('من فضلك املأ الحقول المطلوبة.'); return; }
  if(followers < 1000){ alert('الحد الأدنى 1000 متابع'); return; }
  const price = calcPrice();
  const date = new Date().toLocaleString('ar-EG');

  resultBox.innerHTML = `
    ✅ <strong>تم تسجيل طلبك بنجاح</strong><br><br>
    الحساب: ${escapeHtml(account)}<br>
    المنصة: ${escapeHtml(platform)}<br>
    النوع: ${escapeHtml(type)}<br>
    عدد المتابعين: ${followers}<br>
    السعر: ${price.toFixed(1)} جنيه<br>
    رقم التحويل: ${escapeHtml(fromNumber)}<br>
    تم الدفع إلى: <strong>01066802370</strong><br>
    التاريخ: ${date}
  `;
  resultBox.style.display = 'block';
  form.reset();
  followersEl.value = 1000;
  calcPrice();
});

copyBtn.addEventListener('click', function(){
  navigator.clipboard?.writeText('01066802370').then(()=>{
    copyBtn.innerText = 'تم النسخ ✓';
    setTimeout(()=> copyBtn.innerText = 'نسخ رقم الكاش', 1800);
  }).catch(()=> { alert('انسخ الرقم يدويًا: 01066802370'); });
});

function escapeHtml(s){ return String(s).replace(/[&<>"']/g, m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m])); }

const settingsBtn = document.getElementById('settingsBtn');
const modal = document.getElementById('modal');
const closeModal = document.getElementById('closeModal');
const rDark = document.getElementById('rDark');
const rLight = document.getElementById('rLight');

settingsBtn.addEventListener('click', ()=> modal.style.display='flex');
closeModal.addEventListener('click', ()=> modal.style.display='none');
modal.addEventListener('click', (e)=> { if(e.target===modal) modal.style.display='none'; });

rDark.addEventListener('change', ()=> document.documentElement.classList.remove('light'));
rLight.addEventListener('change', ()=> document.documentElement.classList.add('light'));
window.addEventListener('keyup', e=>{ if(e.key==='Escape' && modal.style.display==='flex') modal.style.display='none'; });

const helpBtn = document.getElementById('helpBtn');
helpBtn.addEventListener('click', function(){
  const num = '201064198870';
  const text = encodeURIComponent('السلام عليكم اريد مساعدة بخصوص طلب زيادة متابعين');
  window.open(`https://wa.me/${num}?text=${text}`, '_blank');
});

calcPrice();
</script>
</body>
</html># -
Followers as many as one hand 
