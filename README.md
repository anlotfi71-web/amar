<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="utf-8"/
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>🍃 مبل‌سازی رابیا</title>
<style>
  body{font-family:sans-serif;direction:rtl;background:#f8f8f8;margin:0;padding:0}
  header{background:#8b5a2b;color:#fff;padding:18px;text-align:center;font-size:18px}
  main{padding:18px;text-align:center}
  .button{background:#8b5a2b;color:#fff;border:none;padding:10px 16px;border-radius:8px;cursor:pointer;margin:8px}
  .button:hover{opacity:.95}
  input,textarea{width:92%;margin:8px auto;padding:8px;border-radius:8px;border:1px solid #ccc;display:block;font-family:inherit}
  .card{background:#fff;padding:12px;border-radius:10px;margin:12px 0;box-shadow:0 2px 8px rgba(0,0,0,.06);text-align:right}
  img{width:100%;border-radius:8px;display:block;margin-bottom:8px}
  .small{font-size:13px;color:#666;margin-top:8px}
  .notice{background:#fff3cd;border:1px solid #ffeeba;padding:10px;border-radius:6px;margin:10px 0;color:#856404;text-align:right}
</style>
</head>
<body>
<header>🍃 شرکت مبل‌سازی رابیا — نسخه آنلاین</header>

<main id="mainPage">
  <h3>لطفاً بخش را انتخاب کنید</h3>
  <button class="button" onclick="openCustomer()">👥 بخش مشتری</button>
  <button class="button" onclick="openAdmin()">🧰 پنل مدیریت</button>
</main>

<main id="customerPage" style="display:none">
  <div style="text-align:left;margin-bottom:8px"><button class="button" onclick="backHome()">⤺ بازگشت</button></div>
  <h3>📋 آگهی‌ها</h3>
  <div id="adsList">⏳ در حال بارگذاری...</div>
  <p class="small">آگهی‌ها از پایگاه داده آنلاین بارگذاری می‌شوند.</p>
</main>

<main id="adminLogin" style="display:none">
  <h3>ورود مدیر</h3>
  <input type="password" id="adminPass" placeholder="رمز عبور">
  <button class="button" onclick="checkLogin()">ورود</button>
  <div style="margin-top:8px"><button class="button" onclick="backHome()">بازگشت</button></div>
</main>

<main id="adminPanel" style="display:none">
  <h3>🧰 پنل مدیریت</h3>
  <div class="notice">
    ابتدا کلید و آدرس BIN را در کد قرار دهید، سپس می‌توانید آگهی اضافه یا حذف کنید.
  </div>

  <input id="imageUrl" placeholder="🔗 لینک تصویر (اختیاری)">
  <input type="file" id="imgFile" accept="image/*"/>
  <textarea id="descInput" placeholder="📝 توضیحات مبل..." rows="3"></textarea>
  <button class="button" onclick="addAd()">افزودن آگهی</button>
  <button class="button" onclick="loadAds(true)">بارگذاری مجدد آگهی‌ها</button>

  <div id="adminAds">⏳ در حال بارگذاری</div>
  <div style="margin-top:8px"><button class="button" onclick="backHome()">بازگشت</button></div>
</main>

<script>
/* ==== تنظیمات ==== */
const BIN_URL = "https://api.jsonbin.io/v3/b/68efcee5d0ea881f40a4d425";
const JSONBIN_API_KEY = "$2a$10$RfSeCk733oDEZJo3UeTcu.mlAtuh/3RBqcfvFq1iuZkwS/Ut2xDtm";

const PASSWORDS = ["رابیا۲۰۲۵۱۳۹۲","رابیا20251392"];

function hideAll(){ document.querySelectorAll("main").forEach(m=>m.style.display="none"); }
function backHome(){ hideAll(); document.getElementById("mainPage").style.display="block"; }
function openCustomer(){ hideAll(); document.getElementById("customerPage").style.display="block"; loadAds(false); }
function openAdmin(){ hideAll(); document.getElementById("adminLogin").style.display="block"; }
function checkLogin(){
  const p=document.getElementById("adminPass").value.trim();
  if(PASSWORDS.includes(p)) {
    hideAll();
    document.getElementById("adminPanel").style.display="block";
    loadAds(true);
  } else alert("رمز اشتباه است!");
}

/* ===== خواندن آگهی‌ها ===== */
async function loadAds(isAdmin=false){
  const target = isAdmin ? document.getElementById("adminAds") : document.getElementById("adsList");
  target.innerHTML = "⏳ در حال بارگذاری...";
  try{
    const res = await fetch(BIN_URL + "/latest", {
      headers: { "X-Access-Key": JSONBIN_API_KEY }
    });
    const j = await res.json();
    const arr = (j && j.record && Array.isArray(j.record)) ? j.record : [];
    if(arr.length === 0){ target.innerHTML = "<p>آگهی‌ای موجود نیست.</p>"; return; }
    target.innerHTML = "";
    arr.forEach((ad, idx) => {
      const card = document.createElement("div");
      card.className = "card";
      card.innerHTML = `${ad.image ? `<img src="${ad.image}" alt="عکس آگهی">` : ""}<p>${ad.text || ""}</p>`;
      if(isAdmin){
        const delBtn = document.createElement("button");
        delBtn.className = "button";
        delBtn.style.background = "#c0392b";
        delBtn.textContent = "🗑 حذف";
        delBtn.onclick = ()=>deleteAd(idx);
        card.appendChild(delBtn);
      }
      target.appendChild(card);
    });
  }catch(err){ target.innerHTML = "<p>خطا در بارگذاری آگهی‌ها</p>"; }
}

/* ===== افزودن آگهی ===== */
async function addAd(){
  if(!JSONBIN_API_KEY) return alert("کلید JSONBin را در کد وارد نکردی!");
  const file = document.getElementById("imgFile").files[0];
  const url = document.getElementById("imageUrl").value.trim();
  const text = document.getElementById("descInput").value.trim();
  if(!text) return alert("توضیحات را وارد کن!");
  let imageData = url || "";
  if(file){ imageData = await fileToBase64(file); }
  try{
    const getRes = await fetch(BIN_URL + "/latest", { headers: { "X-Access-Key": JSONBIN_API_KEY } });
    const getJson = await getRes.json();
    const current = (getJson && getJson.record && Array.isArray(getJson.record)) ? getJson.record : [];
    current.push({ image: imageData, text });
    await fetch(BIN_URL, {
      method: "PUT",
      headers: { "Content-Type": "application/json", "X-Access-Key": JSONBIN_API_KEY },
      body: JSON.stringify(current)
    });
    alert("✅ آگهی ثبت شد!");
    document.getElementById("descInput").value = "";
    document.getElementById("imageUrl").value = "";
    document.getElementById("imgFile").value = "";
    loadAds(true);
  }catch(err){ alert("خطا در ثبت آگهی"); }
}

/* ===== حذف آگهی ===== */
async function deleteAd(index){
  if(!confirm("حذف شود؟")) return;
  const getRes = await fetch(BIN_URL + "/latest", { headers: { "X-Access-Key": JSONBIN_API_KEY } });
  const getJson = await getRes.json();
  const current = (getJson && getJson.record && Array.isArray(getJson.record)) ? getJson.record : [];
  current.splice(index,1);
  await fetch(BIN_URL, {
    method: "PUT",
    headers: { "Content-Type": "application/json", "X-Access-Key": JSONBIN_API_KEY },
    body: JSON.stringify(current)
  });
  loadAds(true);
}

/* تبدیل فایل به Base64 */
function fileToBase64(file){
  return new Promise((resolve,reject)=>{
    const r = new FileReader();
    r.onload = ()=>resolve(r.result);
    r.onerror = e=>reject(e);
    r.readAsDataURL(file);
  });
}

document.addEventListener("DOMContentLoaded", ()=> backHome());
</script>
</body>
</html>
