# mehdi-ahmadi-deutsch 
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#10243b">
<title>Mehdi Ahmadi | Deutsch lernen</title>
<style>
:root{--bg:#f3f6fb;--card:#fff;--ink:#17283d;--muted:#64748b;--blue:#12304c;--cyan:#16a6c8;--line:#e4eaf1;--soft:#eaf7fb;--shadow:0 10px 28px #10243b12}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Tahoma,Arial,sans-serif;line-height:1.75}
header{background:linear-gradient(135deg,#10243b,#174568);color:white;padding:22px 16px 26px;border-radius:0 0 25px 25px}
.wrap{max-width:900px;margin:auto;padding:0 14px}.brand{display:flex;align-items:center;gap:12px}.logo{width:48px;height:48px;border-radius:15px;background:var(--cyan);display:grid;place-items:center;font-weight:bold;font-size:19px}.brand small{display:block;color:#c5dbea}.hero{margin-top:22px}.hero h1{font-size:25px;margin:0 0 4px}.hero p{margin:0;color:#d4e5ef}
nav{display:flex;gap:8px;overflow:auto;padding:14px 0 4px;position:sticky;top:0;background:var(--bg);z-index:5}
button,.btn{border:0;border-radius:12px;padding:10px 14px;font:inherit;cursor:pointer;background:var(--blue);color:white}
nav button{white-space:nowrap;background:#e4edf4;color:var(--ink)}nav button.active{background:var(--cyan);color:white}
main{padding-bottom:35px}.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:17px;margin:13px 0;box-shadow:var(--shadow)}
h2{font-size:19px;margin:0 0 12px}.muted{color:var(--muted);font-size:13px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px}
.letter{border:1px solid var(--line);border-radius:14px;padding:12px;text-align:center;background:#fff}.letter strong{display:block;font-size:27px;color:#12304c;direction:ltr}.letter span{display:block;font-size:13px;color:var(--muted)}.letter button{margin-top:7px;padding:6px 11px;background:var(--soft);color:#07566c}
input,select{width:100%;padding:12px;border:1px solid #d5dee8;border-radius:11px;font:inherit;background:white;color:var(--ink);margin:4px 0 10px}
label{font-size:13px;font-weight:bold}.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}.actions{display:flex;gap:8px;flex-wrap:wrap}.secondary{background:#e8eef4;color:#20364c}.cyan{background:var(--cyan)}.danger{background:#a33b46}
.word{display:flex;align-items:center;justify-content:space-between;gap:10px;border-bottom:1px solid var(--line);padding:10px 0}.word:last-child{border:0}.word b{direction:ltr;display:block;text-align:right}.word small{color:var(--muted)}
.pill{display:inline-block;background:var(--soft);color:#07566c;border-radius:99px;padding:2px 9px;font-size:12px}
.hidden{display:none!important}.quizbox{background:#f2f8fb;border-radius:14px;padding:16px;text-align:center}.quizbox h3{font-size:28px;direction:ltr}
footer{text-align:center;color:var(--muted);padding:20px;font-size:12px}
@media(max-width:520px){.row{grid-template-columns:1fr}.hero h1{font-size:22px}}
</style>
</head>
<body>
<header><div class="wrap">
 <div class="brand"><div class="logo">MA</div><div><b>MEHDI AHMADI</b><small>Deutsch lernen · آموزش آلمانی</small></div><div style="margin-right:auto">🇩🇪 🇦🇫 🇮🇷</div></div>
 <div class="hero"><h1>آلمانی را از صفر یاد بگیر!</h1><p>Deutsch · فارسی · دری | آموزش ساده، مرحله‌به‌مرحله و آفلاین</p><div class="actions" style="margin-top:12px"><button class="cyan" onclick="setLang('fa')">فارسی</button><button class="secondary" onclick="setLang('da')">دری</button></div></div>
</div></header>
<div class="wrap">
<nav>
 <button class="active" data-tab="alphabet">الفبا</button>
 <button data-tab="words">واژه‌ها</button>
 <button data-tab="add">افزودن واژه</button>
 <button data-tab="quiz">تمرین و آزمون</button>
 <button data-tab="offline">آفلاین</button>
</nav>
<main>
<section id="alphabet" class="page">
 <div class="card"><h2>🇩🇪 الفبای زبان آلمانی</h2><p class="muted">۲۶ حرف اصلی و ۴ نشانه/حرف ویژه. برای شنیدن نام هر حرف، دکمه صدا را بزن.</p>
 <div id="alphabetGrid" class="grid"></div></div>
 <div class="card"><h2>چهار حرف ویژه آلمانی</h2><div class="grid" id="specialGrid"></div><p class="muted">نکته: ß حرف بزرگ مستقل ندارد؛ شکل بزرگ آن در نوشتار رسمی ẞ است. Ä، Ö و Ü حروف دارای اوملات هستند.</p></div>
</section>
<section id="words" class="page hidden">
 <div class="card"><h2>📚 واژه‌ها و جمله‌ها</h2><input id="search" placeholder="جست‌وجوی واژه یا معنی..." oninput="renderWords()"><div class="actions"><button class="secondary" onclick="setFilter('all')">همه</button><button class="secondary" onclick="setFilter('word')">واژه‌ها</button><button class="secondary" onclick="setFilter('sentence')">جمله‌ها</button></div><div id="wordList"></div></div>
</section>
<section id="add" class="page hidden">
 <div class="card"><h2>＋ افزودن واژه یا جمله جدید</h2>
 <form id="addForm">
 <label>Deutsch / آلمانی</label><input id="de" required placeholder="z. B. Guten Morgen">
 <label>Persisch / فارسی</label><input id="fa" required placeholder="مثلاً صبح بخیر">
 <label>Dari / دری (اختیاری)</label><input id="da" placeholder="معنی به دری">
 <label>نوع / Typ</label><select id="type"><option value="word">واژه</option><option value="sentence">جمله</option></select>
 <div class="actions"><button class="cyan" type="submit">ذخیره · Speichern</button><button class="secondary" type="reset">پاک کردن</button></div>
 </form><p class="muted">واژه‌های افزوده‌شده در همین مرورگر گوشی ذخیره می‌شوند.</p></div>
</section>
<section id="quiz" class="page hidden">
 <div class="card"><h2>🧠 تمرین و آزمون</h2><p class="muted">معنی فارسی واژه آلمانی را انتخاب کن.</p><div class="quizbox"><span class="pill" id="quizCount">آماده‌ای؟</span><h3 id="quizWord">Hallo</h3><div id="quizOptions" class="grid"></div><p id="quizResult"></p><button class="cyan" onclick="newQuestion()">سؤال بعدی</button></div></div>
</section>
<section id="offline" class="page hidden">
 <div class="card"><h2>⬇ آموزش آفلاین</h2><p>این نسخه در یک فایل HTML ساخته شده و پس از دانلود، بدون اینترنت در مرورگر گوشی باز می‌شود. واژه‌های ذخیره‌شده در همان مرورگر و دستگاه باقی می‌مانند.</p><div class="actions"><button class="cyan" onclick="downloadApp()">دانلود نسخه HTML</button><button class="secondary" onclick="window.print()">چاپ / ذخیره PDF</button></div><p class="muted">برای نصب روی صفحه اصلی: فایل را در Chrome باز کن، منوی سه‌نقطه را بزن و «افزودن به صفحه اصلی» را انتخاب کن. تلفظ صوتی به صدای آلمانی نصب‌شده روی گوشی وابسته است.</p></div>
</section>
</main>
<footer>ساخته‌شده برای آموزش زبان آلمانی · MEHDI AHMADI</footer>
</div>
<script>
const letters=[
['A','a','آ'],['B','b','بِ'],['C','c','تسه'],['D','d','دِ'],['E','e','اِ'],['F','f','اِف'],['G','g','گِ'],['H','h','ها'],['I','i','ای'],['J','j','یوت'],['K','k','کا'],['L','l','اِل'],['M','m','اِم'],['N','n','اِن'],['O','o','او'],['P','p','پِ'],['Q','q','کو'],['R','r','اِر'],['S','s','اِس'],['T','t','تِ'],['U','u','او'],['V','v','فاو'],['W','w','وِ'],['X','x','ایکس'],['Y','y','اوپسيلون'],['Z','z','تسِت']
];
const specials=[['Ä','ä','اِ / اَ'],['Ö','ö','اُ با لب‌های گرد'],['Ü','ü','او با لب‌های گرد'],['ß','ẞ','اِس‌تسِت']];
function speak(t){if(!('speechSynthesis'in window)){alert('مرورگر گوشی از پخش صدا پشتیبانی نمی‌کند.');return}speechSynthesis.cancel();let u=new SpeechSynthesisUtterance(t);u.lang='de-DE';u.rate=.78;speechSynthesis.speak(u)}
function drawLetters(){document.getElementById('alphabetGrid').innerHTML=letters.map(x=>`<div class="letter"><strong>${x[0]} ${x[1]}</strong><span>تلفظ تقریبی: ${x[2]}</span><button onclick="speak('${x[0]}')">🔊 شنیدن</button></div>`).join('');document.getElementById('specialGrid').innerHTML=specials.map(x=>`<div class="letter"><strong>${x[0]} ${x[1]}</strong><span>${x[2]}</span><button onclick="speak('${x[0]}')">🔊 شنیدن</button></div>`).join('')}
const starter=[
{de:'Hallo',fa:'سلام',da:'سلام',type:'word'},{de:'Guten Morgen',fa:'صبح بخیر',da:'صبح بخیر',type:'sentence'},
{de:'Guten Tag',fa:'روز بخیر',da:'روز بخیر',type:'sentence'},{de:'Guten Abend',fa:'عصر بخیر',da:'عصر بخیر',type:'sentence'},
{de:'Danke',fa:'تشکر',da:'تشکر',type:'word'},{de:'Bitte',fa:'لطفاً / خواهش می‌کنم',da:'لطفاً / خواهش می‌کنم',type:'word'},
{de:'Auf Wiedersehen',fa:'خداحافظ',da:'خداحافظ',type:'sentence'},{de:'Ja',fa:'بله',da:'بلی',type:'word'},
{de:'Nein',fa:'نه',da:'نخیر',type:'word'},{de:'Wie geht es dir?',fa:'حالت چطور است؟',da:'حالت چطور است؟',type:'sentence'}
];
let items=[];try{items=JSON.parse(localStorage.getItem('maDeutschWords'))||starter.slice()}catch(e){items=starter.slice()}
let filter='all',qIndex=0,score=0,langMode='fa';
function setLang(v){langMode=v;renderWords();}
function save(){localStorage.setItem('maDeutschWords',JSON.stringify(items))}
function renderWords(){let q=(document.getElementById('search')?.value||'').toLowerCase();let list=items.filter(x=>(filter==='all'||x.type===filter)&&(`${x.de} ${x.fa} ${x.da||''}`).toLowerCase().includes(q));document.getElementById('wordList').innerHTML=list.length?list.map((x,i)=>`<div class="word"><div><b>${esc(x.de)}</b><small>${esc(langMode==='da'?(x.da||x.fa):x.fa)} <span class="pill">${x.type==='sentence'?'جمله':'واژه'}</span></small></div><div class="actions"><button class="secondary" onclick="speak(${JSON.stringify(x.de)})">🔊</button><button class="danger" onclick="removeWord(${items.indexOf(x)})">حذف</button></div></div>`).join(''):'<p class="muted">چیزی پیدا نشد.</p>'}
function esc(s){return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function setFilter(f){filter=f;renderWords()}
function removeWord(i){if(confirm('این مورد حذف شود؟')){items.splice(i,1);save();renderWords()}}
document.getElementById('addForm').addEventListener('submit',e=>{e.preventDefault();items.unshift({de:de.value.trim(),fa:fa.value.trim(),da:da.value.trim(),type:type.value});save();e.target.reset();alert('واژه با موفقیت ذخیره شد.');document.querySelector('[data-tab="words"]').click();renderWords()});
document.querySelectorAll('nav button').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));b.classList.add('active');document.querySelectorAll('.page').forEach(x=>x.classList.add('hidden'));document.getElementById(b.dataset.tab).classList.remove('hidden');if(b.dataset.tab==='words')renderWords()}));
function newQuestion(){if(items.length<2)return;let correct=items[Math.floor(Math.random()*items.length)];let opts=[correct];while(opts.length<Math.min(4,items.length)){let x=items[Math.floor(Math.random()*items.length)];if(!opts.includes(x))opts.push(x)}opts.sort(()=>Math.random()-.5);document.getElementById('quizWord').textContent=correct.de;document.getElementById('quizCount').textContent='پاسخ درست را انتخاب کن';document.getElementById('quizResult').textContent='';document.getElementById('quizOptions').innerHTML=opts.map(x=>`<button class="secondary" onclick="answer(this,${JSON.stringify(x.fa)},${JSON.stringify(correct.fa)})">${esc(x.fa)}</button>`).join('')}
function answer(btn,chosen,correct){document.querySelectorAll('#quizOptions button').forEach(b=>b.disabled=true);document.getElementById('quizResult').textContent=chosen===correct?'آفرین! پاسخ درست است. 🎉':'پاسخ درست: '+correct}
function downloadApp(){let blob=new Blob(['<!doctype html>\\n'+document.documentElement.outerHTML],{type:'text/html;charset=utf-8'});let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='Mehdi-Ahmadi-Deutsch.html';a.click();URL.revokeObjectURL(a.href)}
drawLetters();renderWords();newQuestion();
</script>
</body></html>
