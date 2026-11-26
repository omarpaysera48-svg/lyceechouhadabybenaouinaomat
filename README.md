<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>استعمال الزمن لحراسة الاختبارات</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap">
<style>
:root{--bg:#eef2f8;--card:#fff;--tx:#17233b;--mut:#5b6b86;--bd:#cfd8e6;--hd:#1f4e9c;--hdt:#fff;--g:#c6efce;--gt:#14532d;--y:#fff1a8;--yt:#6b4e00;--err:#b42318;--inp:#fff;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0e1625;--card:#162136;--tx:#e6ecf7;--mut:#9fb0cc;--bd:#2b3a57;--hd:#2d63b8;--g:#1d4d2e;--gt:#d4f5dd;--y:#5a4a0c;--yt:#fff0b0;--err:#ff8a7a;--inp:#0f192b}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#0e1625;--card:#162136;--tx:#e6ecf7;--mut:#9fb0cc;--bd:#2b3a57;--hd:#2d63b8;--g:#1d4d2e;--gt:#d4f5dd;--y:#5a4a0c;--yt:#fff0b0;--err:#ff8a7a;--inp:#0f192b}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:Cairo,Tahoma,Arial,sans-serif;font-size:15px;line-height:1.6}
header{background:var(--hd);color:var(--hdt);padding:18px 20px}
header h1{margin:0;font-size:22px;font-weight:800}
.hw{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;direction:ltr}.hw>div:first-child{direction:rtl;text-align:right;flex:1 1 280px}.by{direction:rtl;font-weight:700;font-size:14px;background:rgba(255,255,255,.18);padding:6px 14px;border-radius:20px;white-space:nowrap}
header p{margin:2px 0 0;opacity:.85;font-size:13px}
nav{display:flex;gap:4px;overflow-x:auto;background:var(--card);border-bottom:1px solid var(--bd);padding:0 12px}
nav button{border:0;background:none;color:var(--mut);font:inherit;font-weight:600;padding:12px 14px;cursor:pointer;white-space:nowrap;border-bottom:3px solid transparent}
nav button.on{color:var(--hd);border-bottom-color:var(--hd)}
main{max-width:1100px;margin:0 auto;padding:16px}
section{display:none}section.on{display:block}
.card{background:var(--card);border:1px solid var(--bd);border-radius:8px;padding:16px;margin-bottom:16px}
h2{margin:0 0 12px;font-size:18px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.stat b{display:block;font-size:26px;color:var(--hd)}
.stat span{color:var(--mut);font-size:13px}
label{display:block;font-size:13px;color:var(--mut)}
input,select{width:100%;font:inherit;color:var(--tx);background:var(--inp);border:1px solid var(--bd);border-radius:6px;padding:6px 8px}
input:focus-visible,select:focus-visible,button:focus-visible{outline:2px solid var(--hd);outline-offset:1px}
.btn{font:inherit;font-weight:600;border:1px solid var(--hd);background:var(--card);color:var(--hd);border-radius:6px;padding:9px 14px;cursor:pointer}
.btn.p{background:var(--hd);color:var(--hdt)}
.btn.d{border-color:var(--err);color:var(--err)}
.btns{display:flex;flex-wrap:wrap;gap:8px}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%}
th,td{border:1px solid var(--bd);padding:5px 7px;text-align:center}
th{background:var(--hd);color:var(--hdt);font-weight:600}
td.g{background:var(--g);color:var(--gt);font-weight:600}
td.y{background:var(--y);color:var(--yt);font-weight:600}
td input{min-width:90px}
td.x{width:40px}
td.x button{border:0;background:none;color:var(--err);cursor:pointer;font-size:16px}
#msg{margin-bottom:12px;padding:10px 14px;border-radius:6px;display:none;font-weight:600}
#msg.ok{display:block;background:var(--g);color:var(--gt)}
#msg.er{display:block;background:var(--y);color:var(--err);border:1px solid var(--err)}
.leg{display:flex;gap:14px;font-size:13px;margin:8px 0}
.leg i{display:inline-block;width:14px;height:14px;border-radius:3px;vertical-align:-2px;margin-inline-end:4px}
.rh{text-align:center;margin-bottom:10px}
.rh b{font-size:18px}
.day{margin-bottom:22px}
.empty{color:var(--mut);padding:20px;text-align:center}
@media print{
header,nav,.no-print,#msg{display:none!important}
body{background:#fff;color:#000}
main{padding:0;max-width:none}
.card{border:0;padding:0}
.day{page-break-after:always}
*{-webkit-print-color-adjust:exact;print-color-adjust:exact}
:root{--g:#c6efce;--gt:#14532d;--y:#fff1a8;--yt:#6b4e00;--hd:#1f4e9c;--hdt:#fff;--bd:#999;--tx:#000}
}
@media print{.by{display:none!important}}
.fl{border:0;border-bottom:1px dotted var(--tx);background:transparent;border-radius:0;width:100%}.ln{display:flex;gap:6px;align-items:end}.ln span{white-space:nowrap}.ta{width:100%;border:1px solid var(--bd);border-radius:6px;background:transparent;color:var(--tx);font:inherit;padding:6px}.sg td{height:46px}.sig{display:flex;justify-content:space-around;margin-top:26px;font-weight:700}
</style>
</head>
<body>
<header><div class="hw"><div><h1>استعمال الزمن لحراسة الاختبارات</h1><p>توزيع الحراسة آليا دون تعارض، مع العدالة والاحتياط</p></div><div class="by">من إعداد الأستاذ بن عوينة عمر</div></div></header>
<nav id="nav"></nav>
<main>
<div id="msg" role="status"></div>
<section id="s-dash"></section>
<section id="s-data"></section>
<section id="s-master"></section>
<section id="s-daily"></section>
<section id="s-indiv"></section>
<section id="s-proc"></section>
<section id="s-cheat"></section>
</main>
<script>
var TABS=[['dash','لوحة التحكم'],['data','إدخال المعطيات'],['master','الجدول الإجمالي'],['daily','الجداول اليومية'],['indiv','الجدول الفردي'],['proc','محضر التسليم'],['cheat','تقرير الغش']];
var PN=['صباحية 1','مسائية 1','صباحية 2','مسائية 2','صباحية 3','مسائية 3','صباحية 4','مسائية 4'],PO=[0,4,1,5,2,6,3,7];
var S=load();S.R=S.R||[];
var cur='dash',pick=0,armed=false;
function def(){return{inst:{name:'',dir:'',year:'',term:''},T:[],E:[],R:[],res:1,out:null}}
function load(){try{var v=localStorage.getItem('hirasa');if(v)return JSON.parse(v)}catch(e){}return def()}
function save(){try{localStorage.setItem('hirasa',JSON.stringify(S))}catch(e){}}
function esc(s){return String(s==null?'':s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function $(i){return document.getElementById(i)}
function msg(t,ok){var m=$('msg');m.className=ok?'ok':'er';m.textContent=t;window.scrollTo(0,0)}
function clr(){$('msg').className='';$('msg').textContent=''}
function dayName(d){if(!/^\d{4}-\d{2}-\d{2}$/.test(d||''))return '';var x=new Date(d+'T12:00:00');if(isNaN(x))return '';return x.toLocaleDateString('ar',{weekday:'long'})}
function go(t){cur=t;clr();render()}
function render(){
 $('nav').innerHTML=TABS.map(function(t){return '<button class="'+(t[0]==cur?'on':'')+'" onclick="go(\''+t[0]+'\')">'+t[1]+'</button>'}).join('');
 TABS.forEach(function(t){$('s-'+t[0]).className=t[0]==cur?'on':''});
 var f={dash:dash,data:data,master:master,daily:daily,indiv:indiv,proc:proc,cheat:cheat}[cur];$('s-'+cur).innerHTML=f();
}
function stats(){var q=0,sl=0;S.T.forEach(function(t){q+=+t.q||0});S.E.forEach(function(e){sl+=ndOf(e)});return{t:S.T.length,e:S.E.length,sl:sl,q:q}}
function dash(){var s=stats();
 return '<div class="card"><h2>الملخص</h2><div class="grid">'+
 '<div class="stat"><b>'+s.t+'</b><span>أستاذ</span></div><div class="stat"><b>'+s.e+'</b><span>فترة اختبار</span></div>'+
 '<div class="stat"><b>'+s.sl+'</b><span>حراسة مطلوبة (قاعات × فترات)</span></div><div class="stat"><b>'+s.q+'</b><span>مجموع الحجم الساعي للأساتذة</span></div></div></div>'+
 '<div class="card"><h2>الأوامر</h2><div class="btns">'+
 '<button class="btn" onclick="go(\'data\')">إدخال المعطيات</button>'+
 '<button class="btn p" onclick="gen()">توليد الجدول آليا</button>'+
 '<button class="btn" onclick="pr(\'master\')">تصدير وطباعة الجدول الإجمالي</button>'+
 '<button class="btn" onclick="pr(\'daily\')">طباعة الجدول اليومي</button>'+
 '<button class="btn" onclick="pr(\'indiv\')">طباعة الجدول الفردي للأستاذ</button>'+'<button class="btn" onclick="pr(\'proc\')">طباعة محضر التسليم والاستلام</button>'+'<button class="btn" onclick="go(\'cheat\')">تقرير الغش (نموذج للطباعة)</button>'+
 '<button class="btn" onclick="demo()">تحميل بيانات تجريبية</button>'+
 '<button class="btn d" onclick="reset()">'+(armed?'اضغط مرة أخرى للتأكيد':'تصفير البرنامج')+'</button></div></div>'+
 '<div class="card"><h2>القواعد المطبقة</h2><p>لا يحرس الأستاذ إلا قاعة واحدة في التوقيت الواحد، ويسمح بأي عدد من الحصص في اليوم الواحد وبنفس التوقيت، ولا يتجاوز حجمه الساعي. تملأ كل القاعات، ويمكن تحديد عدد الحراس في كل قاعة (1 أو 2 أو 3...) لكل حصة، ويفضل من بقي له أكبر عدد من الحراسات لتحقيق العدالة. يعين الاحتياط من الأساتذة غير المكلفين في التوقيت نفسه، بالتناوب. لا يحرس أستاذ المادة الممتحنة مادته، ولا يكلف أستاذ في يوم عطلته البيداغوجية (قابل للتعديل في صفحة المعطيات).</p></div>'
}
function data(){
 var i=S.inst,h='<div class="card"><h2>معلومات المؤسسة</h2><div class="grid">';
 [['name','اسم المؤسسة'],['dir','المدير'],['year','السنة الدراسية'],['term','الفصل']].forEach(function(f){
  h+='<label>'+f[1]+'<input value="'+esc(i[f[0]])+'" onchange="S.inst.'+f[0]+'=this.value;save()"></label>'});
 h+='<label>عدد الأساتذة الاحتياط في كل فترة<input type="number" min="0" value="'+S.res+'" onchange="S.res=Math.max(0,parseInt(this.value)||0);save()"></label></div></div>';
 h+=impCard();
 h+=roomsCard();
  h+='<div class="card"><h2>الأساتذة</h2><div class="tw"><table><tr><th>الاسم</th><th>المادة</th><th>القسم / المستوى</th><th>عدد الحراسات المطلوبة</th><th>يعمل</th><th>حد الصباح</th><th>حد المساء</th><th></th></tr>';
 S.T.forEach(function(t,k){h+='<tr><td><input value="'+esc(t.n)+'" onchange="U(\'T\','+k+',\'n\',this.value)"></td><td><input value="'+esc(t.s)+'" onchange="U(\'T\','+k+',\'s\',this.value)"></td><td><input value="'+esc(t.l)+'" onchange="U(\'T\','+k+',\'l\',this.value)"></td><td><input type="number" min="0" value="'+esc(t.q)+'" onchange="U(\'T\','+k+',\'q\',this.value)"></td><td><select onchange="U(\'T\','+k+',\'av\',this.value)"><option value=""'+(t.av?'':' selected')+'>صباحا ومساء</option><option value="m"'+(t.av=='m'?' selected':'')+'>صباحا فقط</option><option value="e"'+(t.av=='e'?' selected':'')+'>مساء فقط</option></select></td><td><input type="number" min="0" value="'+esc(t.qm)+'" onchange="U(\'T\','+k+',\'qm\',this.value)"></td><td><input type="number" min="0" value="'+esc(t.qe)+'" onchange="U(\'T\','+k+',\'qe\',this.value)"></td><td class="x"><button onclick="del(\'T\','+k+')" aria-label="حذف">✕</button></td></tr>'});
 h+='</table></div><p><button class="btn" onclick="add(\'T\')">إضافة أستاذ</button></p></div>';
 h+='<div class="card"><h2>يوم العطلة البيداغوجية الأسبوعية (حسب المادة)</h2><p>أساتذة المواد المذكورة لا يكلفون بالحراسة في اليوم المقابل. افصل بين المواد بفاصلة، ويمكنك إضافة تسميات أخرى للمادة نفسها.</p><div class="grid">';
 DN.forEach(function(n,k){h+='<label>'+n+'<input value="'+esc(offs()[k])+'" onchange="offs()['+k+']=this.value;S.out=null;save()"></label>'});
 h+='</div></div>';
 [1,2,3].forEach(function(lv){
  h+='<div class="card"><h2>الاختبارات والقاعات الخاصة بالسنة '+['','الأولى','الثانية','الثالثة'][lv]+' ثانوي</h2><div class="tw"><table><tr><th>التاريخ</th><th>اليوم</th><th>التوقيت</th><th>المادة</th><th>عدد الأفواج</th><th>دمج فوجين في قاعة</th><th>الحراس في كل قاعة</th><th>قاعات بحراسة مضاعفة</th><th></th></tr>';
  S.E.forEach(function(e,k){if((e.lv||1)!=lv)return;h+='<tr><td><input type="date" value="'+esc(e.d)+'" onchange="U(\'E\','+k+',\'d\',this.value)"></td><td id="dn'+k+'">'+dayName(e.d)+'</td><td><input value="'+esc(e.t)+'" placeholder="08:00 - 10:00" onchange="U(\'E\','+k+',\'t\',this.value)"></td><td><input value="'+esc(e.sub)+'" onchange="U(\'E\','+k+',\'sub\',this.value)"></td><td><input type="number" min="1" value="'+esc(e.r)+'" onchange="U(\'E\','+k+',\'r\',this.value)"></td><td><select onchange="U(\'E\','+k+',\'m\',this.value)"><option value=""'+(e.m?'':' selected')+'>لا</option><option value="1"'+(e.m?' selected':'')+'>نعم</option></select></td><td><input type="number" min="1" value="'+esc(e.g||1)+'" onchange="U(\'E\','+k+',\'g\',this.value)"></td><td><input type="number" min="0" value="'+esc(e.dx||0)+'" onchange="U(\'E\','+k+',\'dx\',this.value)"></td><td class="x"><button onclick="del(\'E\','+k+')" aria-label="حذف">✕</button></td></tr>'});
  h+='</table></div><p><button class="btn" onclick="add(\'E\','+lv+')">إضافة فترة اختبار</button>'+(lv==3?' <button class="btn p" onclick="gen()">توليد الجدول آليا</button>':'')+'</p></div>'});
 return h}
var imp=null,XLSX_URL='https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js';
function csvParse(t){t=String(t||'').replace(/^\uFEFF/,'');var f=t.split(/\r?\n/)[0]||'',d=[['\t',f.split('\t').length],[';',f.split(';').length],[',',f.split(',').length]].sort(function(a,b){return b[1]-a[1]})[0][0],rows=[],r=[],c='',q=false,i,ch;
 for(i=0;i<t.length;i++){ch=t[i];
  if(q){if(ch=='"'){if(t[i+1]=='"'){c+='"';i++}else q=false}else c+=ch}
  else if(ch=='"')q=true;
  else if(ch==d){r.push(c);c=''}
  else if(ch=='\n'||ch=='\r'){if(ch=='\r'&&t[i+1]=='\n')i++;r.push(c);rows.push(r);r=[];c=''}
  else c+=ch}
 if(c!==''||r.length){r.push(c);rows.push(r)}return rows}
function impSet(rows){
 rows=rows.filter(function(r){return r.some(function(x){return String(x).trim()!==''})});
 if(rows.length<2)return msg('الملف فارغ أو لا يحتوي سطر عناوين وبيانات.');
 var K=['اسم','لقب','ماده','تخصص','قسم','حجم','حراس'],hi=0,best=0,i;
 for(i=0;i<Math.min(10,rows.length);i++){var sc=0;rows[i].forEach(function(x){var z=nz(x);if(K.some(function(k){return z.indexOf(k)>=0}))sc++});if(sc>best){best=sc;hi=i}}
 var w=Math.max.apply(null,rows.map(function(r){return r.length})),head=[];
 for(i=0;i<w;i++)head.push(String(rows[hi][i]||'').trim()||('عمود '+(i+1)));
 var m={n:-1,ln:-1,s:-1,l:-1,q:-1};
 head.forEach(function(x,i){var z=nz(x);
  if(z.indexOf('لقب')>=0&&z.indexOf('اسم')>=0){if(m.n<0)m.n=i}
  else if(z.indexOf('لقب')>=0){if(m.ln<0)m.ln=i}
  else if(z.indexOf('اسم')>=0){if(m.n<0)m.n=i}
  else if(z.indexOf('ماده')>=0||z.indexOf('تخصص')>=0){if(m.s<0)m.s=i}
  else if(z.indexOf('قسم')>=0||z.indexOf('مستوي')>=0){if(m.l<0)m.l=i}
  else if(z.indexOf('حراس')>=0){if(m.q<0)m.q=i}});
 imp={head:head,rows:rows.slice(hi+1),map:m};render();msg('تمت قراءة الملف. راجع الأعمدة ثم اضغط «إضافة» أو «استبدال».')}
function impFile(f){
 if(!f)return;var nm=f.name.toLowerCase(),rd=new FileReader();
 if(/\.(csv|txt|tsv)$/.test(nm)){rd.onload=function(){impSet(csvParse(rd.result))};rd.readAsText(f,'utf-8');return}
 function go(){rd.onload=function(){try{var wb=XLSX.read(new Uint8Array(rd.result),{type:'array'}),ws=wb.Sheets[wb.SheetNames[0]];impSet(XLSX.utils.sheet_to_json(ws,{header:1,defval:''}))}catch(e){msg('تعذرت قراءة الملف. جرب حفظه بصيغة CSV أو الصق الجدول في المربع.')}};rd.readAsArrayBuffer(f)}
 if(window.XLSX)return go();
 var sc=document.createElement('script');sc.src=XLSX_URL;sc.onload=go;sc.onerror=function(){msg('تعذر تحميل مكتبة قراءة ملفات إكسيل (تحتاج اتصالا بالإنترنت). احفظ الملف بصيغة CSV من إكسيل أو الصق الجدول في المربع.')};document.head.appendChild(sc)}
function impPaste(){var t=document.getElementById('impt').value;if(!t.trim())return msg('الصق الجدول أولا.');impSet(csvParse(t))}
function impBuild(all){
 var m=imp.map,dq=parseInt((document.getElementById('impq')||{}).value),out=[],seen={};if(isNaN(dq))dq=3;
 function g(r,i){return i>=0?String(r[i]===undefined?'':r[i]).trim():''}
 imp.rows.forEach(function(r){var n=(g(r,m.ln)+' '+g(r,m.n)).trim();if(!n||seen[nz(n)])return;if(!all&&window.impOS!==false&&m.s>=0&&/^[-–\/.0\s]*$/.test(g(r,m.s)))return;seen[nz(n)]=1;
  var q=parseInt(g(r,m.q));out.push({n:n,s:g(r,m.s),l:g(r,m.l),q:isNaN(q)?dq:q})});return out}
function impApply(add){
 var L=impBuild();if(!L.length)return msg('لم يتم العثور على أسماء. تأكد من اختيار عمود الاسم.');
 var c=L.length;
 if(add){var have={};S.T.forEach(function(t){have[nz(t.n)]=1});L=L.filter(function(t){return !have[nz(t.n)]});S.T=S.T.concat(L)}else S.T=L;
 S.out=null;save();imp=null;render();msg('تم استيراد '+(add?L.length+' أستاذا جديدا (من '+c+')':c+' أستاذا')+'. راجع الجدول ثم أكمل المعطيات.')}
function impCard(){
 var h='<div class="card no-print"><h2>استيراد الأساتذة من ملف إكسيل (الرقمنة)</h2><p>اختيار ثان: ارفع ملف إكسيل أو CSV بقائمة الأساتذة، أو الصق الجدول، أو املأ الجدول أدناه يدويا.</p><div class="grid"><label>ملف إكسيل (xlsx / xls) أو CSV<input type="file" accept=".xlsx,.xls,.csv,.tsv,.txt" onchange="impFile(this.files[0]);this.value=\'\'"></label><label>عدد الحراسات لكل أستاذ (إن لم يوجد عمود له)<input type="number" min="0" id="impq" value="'+(window.impq||3)+'" onchange="window.impq=this.value"></label><label><input type="checkbox" style="width:auto" '+(window.impOS===false?'':'checked')+' onchange="window.impOS=this.checked;render()"> استيراد الأساتذة الذين لديهم مادة فقط (تجاهل الأسطر بلا مادة)</label></div><p>أو الصق الجدول المنسوخ من إكسيل:</p><textarea id="impt" rows="3" style="width:100%;font:inherit;border:1px solid var(--bd);border-radius:8px;padding:8px;background:var(--card);color:var(--tx)"></textarea><p><button class="btn" onclick="impPaste()">قراءة النص الملصق</button></p>';
 if(imp){
  var L=[['n','الاسم (أو الاسم واللقب)'],['ln','اللقب (اختياري)'],['s','المادة'],['l','القسم / المستوى'],['q','الحجم الساعي / الحراسات']];
  h+='<h2>مطابقة الأعمدة</h2><div class="grid">';
  L.forEach(function(x){h+='<label>'+x[1]+'<select onchange="imp.map.'+x[0]+'=+this.value;render()"><option value="-1">— لا شيء —</option>'+imp.head.map(function(c,i){return '<option value="'+i+'"'+(imp.map[x[0]]==i?' selected':'')+'>'+esc(c)+'</option>'}).join('')+'</select></label>'});
  var B=impBuild(),A=impBuild(true);
  h+='</div><p>سيتم استيراد <b>'+B.length+'</b> أستاذ'+(A.length>B.length?' (تم تجاهل '+(A.length-B.length)+' سطر بلا مادة)':'')+(imp.map.s<0?' — اختر عمود المادة ليعمل التصفية':'')+'. معاينة أول 5:</p><div class="tw"><table><tr><th>الاسم</th><th>المادة</th><th>القسم</th><th>الحراسات</th></tr>'+B.slice(0,5).map(function(t){return '<tr><td>'+esc(t.n)+'</td><td>'+esc(t.s)+'</td><td>'+esc(t.l)+'</td><td>'+t.q+'</td></tr>'}).join('')+'</table></div><p><button class="btn p" onclick="impApply(true)">إضافة إلى القائمة</button> <button class="btn d" onclick="impApply(false)">استبدال القائمة</button> <button class="btn" onclick="imp=null;render()">إلغاء</button></p>'}
 return h+'</div>'}
function nrOf(e){return e.m?Math.ceil((+e.r||0)/2):(+e.r||0)}
function ndOf(e){var g=+e.g||1,nr=nrOf(e);return nr*g+Math.min(+e.dx||0,nr)*g}
function TM(e){var m=String(e.t||'').match(/(\d{1,2})\s*[:hH.]\s*(\d{2})\D+(\d{1,2})\s*[:hH.]\s*(\d{2})/);return{a:m?+m[1]*60+ +m[2]:null,b:m?+m[3]*60+ +m[4]:null,k:String(e.t||'').replace(/\s+/g,'')}}
function CL(x,y){if(x.a!==null&&y.a!==null)return x.a<y.b&&y.a<x.b;return x.k===y.k}
function rl(n){n=String(n==null?'':n);return /^\d+$/.test(n)?'قاعة '+n:n}
function roomsCard(){var h='<div class="card no-print"><h2>القاعات المتوفرة في المؤسسة</h2><p>أضف قاعات مؤسستك بالرقم أو بالاسم (مخبر، قاعة الإعلام الآلي...). إن تركت القائمة فارغة تُرقَّم القاعات تلقائيا. لا تُستعمل القاعة في حصتين متزامنتين.</p><div class="grid"><label>عدد القاعات المرقمة<input type="number" min="1" id="nrm" value="10"></label><label>&nbsp;<button class="btn" onclick="genRooms()">إنشاء قاعات مرقمة</button></label></div><div class="grid" style="margin-top:8px">';
 S.R.forEach(function(r,k){h+='<div style="display:flex;gap:4px"><input value="'+esc(r.n)+'" onchange="S.R['+k+'].n=this.value.trim();S.out=null;save()"><button class="btn d" onclick="delRoom('+k+')">✕</button></div>'});
 return h+'</div><p><button class="btn" onclick="addRoom()">إضافة قاعة</button></p></div>'}
function genRooms(){var n=parseInt($('nrm').value)||0;if(n<1)return msg('أدخل عدد قاعات صحيحا.');S.R=[];for(var i=1;i<=n;i++)S.R.push({n:String(i)});S.out=null;save();render()}
function addRoom(){S.R.push({n:''});S.out=null;save();render()}
function delRoom(k){S.R.splice(k,1);S.out=null;save();render()}
function busyAt(j,oi){var o=S.out[oi],a=TM(o.e);return S.out.some(function(p,pi){return pi!=oi&&p.e.d==o.e.d&&CL(a,TM(p.e))&&inSess(j,p)})}
function inSess(j,o){return o.res.indexOf(j)>=0||o.rooms.some(function(g){return g.indexOf(j)>=0})}
function setSlot(oi,kind,ri,pi,j){var o=S.out[oi];if(kind=='g')o.rooms[ri][pi]=j;else o.res[pi]=j}
function okSet(oi,j){var o=S.out[oi],e=o.e,w=[];if(busyAt(j,oi)){msg('هذا الأستاذ مشغول في توقيت متداخل ذلك اليوم.');return 0}if(inSess(j,o)){msg('الأستاذ موجود أصلا في هذه الحصة.');return 0}
 var t=S.T[j];if(sameSub(t.s,e.sub))w.push('مادته هي المادة الممتحنة');if(offDay(t.s)==new Date(e.d+'T12:00:00').getDay())w.push('اليوم عطلته البيداغوجية');if(t.av&&t.av!=((TM(e).a===null||TM(e).a<780)?'m':'e'))w.push('لا يعمل في هذه الفترة');
 return w.length&&!confirm('تنبيه: '+w.join('، ')+'. هل تتابع؟')?0:1}
function swap(oi,v){if(!v)return;var j=+v,o=S.out[oi],kind='r',ri=0,pi=o.res.indexOf(pick);o.rooms.forEach(function(g,x){var p=g.indexOf(pick);if(p>=0){kind='g';ri=x;pi=p}});if(!okSet(oi,j))return render();setSlot(oi,kind,ri,pi,j);S.edited=1;save();render();msg('تم الاستبدال.',true)}
function addManual(v){if(!v)return;var a=v.split('|'),oi=+a[0];if(!okSet(oi,pick))return render();setSlot(oi,a[1],+a[2],+a[3],pick);S.edited=1;save();render();msg('تمت إضافة الحراسة، وحل الأستاذ محل من كان فيها.',true)}
function swOpts(oi){return S.T.map(function(t,j){return j==pick||busyAt(j,oi)||inSess(j,S.out[oi])?'':'<option value="'+j+'">'+esc(t.n)+'</option>'}).join('')}
function addOpts(){var h='';S.out.forEach(function(o,oi){if(busyAt(pick,oi)||inSess(pick,o))return;var lb=esc(o.e.d)+' '+esc(o.e.t)+' '+esc(o.e.sub)+' ('+LS(o.e)+') - ';
 o.rooms.forEach(function(g,ri){g.forEach(function(x,pi){h+='<option value="'+oi+'|g|'+ri+'|'+pi+'">'+lb+rl(o.rn&&o.rn[ri])+' بدل '+nm(x)+'</option>'})});
 o.res.forEach(function(x,pi){h+='<option value="'+oi+'|r|0|'+pi+'">'+lb+'احتياط بدل '+nm(x)+'</option>'})});return h}
function proc(){if(!S.out)return none();return S.out.map(function(o){var e=o.e;
 var h='<div class="card day">'+hdr('محضر تسليم واستلام أوراق التلاميذ بين الأمانة والأساتذة الحراس')+'<p style="text-align:center">'+esc(e.d)+' ('+dayName(e.d)+') | '+esc(e.t)+' | المادة: '+esc(e.sub)+' | المستوى: '+LS(e)+'</p><div class="tw"><table class="sg"><tr><th>القاعة</th><th>الأستاذ(ة) الحارس(ة)</th><th>الحاضرون</th><th>الغائبون</th><th>الأوراق المستلمة من الأمانة</th><th>الأوراق المسلمة للأمانة</th><th>توقيت التسليم</th><th>إمضاء الحارس</th><th>إمضاء الأمانة</th></tr>';
 o.rooms.forEach(function(g,r){h+='<tr><td>'+rl(o.rn&&o.rn[r])+'</td><td>'+g.map(nm).join(' + ')+'</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>'});
 return h+'</table></div><p>ملاحظات: ..............................................................................</p><div class="sig"><span>أمين المؤسسة</span><span>المدير</span></div></div>'}).join('')}
function cheat(){function L(t){return '<label class="ln"><span>'+t+'</span><input class="fl"></label>'}function A(t,r){return '<label>'+t+'<textarea class="ta" rows="'+r+'"></textarea></label>'}
 return '<div class="card">'+hdr('تقرير عن حالة غش')+'<p class="no-print" style="color:var(--mut)">اكتب على الشاشة ثم اطبع، أو اطبع النموذج فارغا. الحقول لا تُحفظ.</p><div class="grid">'+L('التاريخ')+L('التوقيت')+L('المستوى / القسم')+L('المادة')+L('القاعة')+L('الأستاذ(ة) الحارس(ة)')+L('اسم ولقب التلميذ(ة)')+L('رقم التسجيل')+'</div>'+A('وصف الواقعة',4)+A('وسيلة الغش المحجوزة',3)+A('إفادة التلميذ(ة)',3)+A('رأي الأستاذ الحارس',3)+A('قرار / إجراء الإدارة',3)+'<div class="sig"><span>الأستاذ الحارس</span><span>التلميذ(ة)</span><span>المدير</span></div><p class="no-print"><button class="btn" onclick="window.print()">طباعة التقرير</button></p></div>'}
function U(a,k,f,v){if(f=='p'||f=='r'||f=='q'||f=='g'||f=='dx'||f=='qm'||f=='qe')v=v===''?'':parseInt(v);S[a][k][f]=v;S.out=null;save();if(a=='E'&&f=='d'){var c=$('dn'+k);if(c)c.textContent=dayName(v)}}
function LS(e){return ['','أولى ثانوي','ثانية ثانوي','ثالثة ثانوي'][e.lv||1]}
function add(a,lv){S[a].push(a=='T'?{n:'',s:'',l:'',q:''}:{d:'',p:0,t:'',sub:'',r:'',lv:lv||1});S.out=null;save();render()}
function del(a,k){S[a].splice(k,1);S.out=null;save();render()}
function reset(){if(!armed){armed=true;render();setTimeout(function(){armed=false;if(cur=='dash')render()},4000);return}armed=false;S=def();save();pick=0;render();msg('تم تصفير البرنامج.',true)}
function demo(){
 var n=['بن عيسى','حمداني','مرابط','سعدي','بلقاسم','عمراني','زروقي','خليل','منصوري','بوزيد','قادري','فرحات'];
 var m=['رياضيات','عربية','فرنسية','إنجليزية','فيزياء','علوم','تاريخ','جغرافيا','فلسفة','رياضيات','عربية','فيزياء'];
 S=def();S.inst={name:'ثانوية الأمير عبد القادر',dir:'السيد المدير',year:'2026 / 2027',term:'الفصل الأول'};
 S.T=n.map(function(x,i){return{n:'الأستاذ '+x,s:m[i],l:'السنة '+(1+i%3)+' ثانوي',q:3}});
 var ds=['2026-12-13','2026-12-14','2026-12-15'];
 ds.forEach(function(d,i){S.E.push({d:d,p:0,t:'08:00 - 10:00',sub:m[i],r:3});S.E.push({d:d,p:1,t:'13:00 - 15:00',sub:m[i+3],r:3})});S.E.push({d:ds[0],p:0,t:'08:00 - 10:00',sub:m[2],r:2});
 S.E.push({d:ds[0],p:2,t:'10:30 - 12:30',sub:m[6],r:3});S.E.push({d:ds[0],p:3,t:'15:30 - 17:30',sub:m[7],r:3});
 S.E.forEach(function(e,i){e.lv=1+i%3});S.res=1;save();render();msg('تم تحميل بيانات تجريبية. اضغط توليد الجدول.',true)}
var DN=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس'];
function offs(){if(!S.off)S.off=['التاريخ','العلوم الإسلامية، التربية الإسلامية، الإسلامية، اللغة العربية، العربية','الفلسفة، التربية البدنية، البدنية، اللغة الفرنسية، الفرنسية، اللغة الإنجليزية، الإنجليزية','الفيزياء، الفيزيائية، علوم الطبيعة والحياة، العلوم الطبيعية، العلوم','المعلوماتية، الاقتصاد، الرياضيات'];return S.off}
function nz(s){return String(s||'').replace(/[\u064B-\u0652\u0640]/g,'').replace(/[أإآ]/g,'ا').replace(/ة/g,'ه').replace(/ى/g,'ي').replace(/[.\-_,،؛;\/]/g,' ').split(/\s+/).filter(Boolean).map(function(w){return w.length>3&&w.indexOf('ال')==0?w.slice(2):w}).join(' ')}
function hasW(a,b){return b!==''&&(' '+a+' ').indexOf(' '+b+' ')>=0}
function sameSub(a,b){a=nz(a);b=nz(b);return a!==''&&b!==''&&(a==b||hasW(a,b)||hasW(b,a))}
function offDay(sub){var a=nz(sub),best=-1,bl=0;if(!a)return -1;
 offs().forEach(function(txt,d){String(txt||'').split(/[،,؛;\n]/).forEach(function(k){k=nz(k);if(k&&hasW(a,k)&&k.length>bl){bl=k.length;best=d}})});return best}
function gen(){
 var T=S.T,E=S.E,n=T.length,k;
 if(!n)return msg('لم تدخل أي أستاذ. أضف الأساتذة في صفحة المعطيات.');
 if(!E.length)return msg('لم تدخل أي فترة اختبار.');
 var seen={};
 for(k=0;k<n;k++){var nm=(T[k].n||'').trim();if(!nm)return msg('اسم الأستاذ في السطر '+(k+1)+' فارغ.');if(seen[nm])return msg('الاسم مكرر: '+nm+'. اجعل كل اسم فريدا.');seen[nm]=1;if(T[k].q===''||isNaN(T[k].q)||T[k].q<0)return msg('الحجم الساعي للأستاذ '+nm+' غير صحيح.')}
 var keys={},sl=0,q=0,mx=0;
 for(k=0;k<E.length;k++){var e=E[k];
  if(!/^\d{4}-\d{2}-\d{2}$/.test(e.d||'')||!dayName(e.d))return msg('التاريخ في سطر الاختبار '+(k+1)+' غير صحيح.');
  if(!e.r||e.r<1)return msg('عدد القاعات في سطر الاختبار '+(k+1)+' فارغ أو غير صحيح.');
  if(tm(e).a===null)return msg('اكتب توقيت الحصة بصيغة 08:00-10:00 (التاريخ: '+e.d+').');if(e.g!==undefined&&e.g!==''&&!(e.g>=1))return msg('عدد الحراس في كل قاعة في سطر الاختبار '+(k+1)+' غير صحيح.');var nd0=ndOf(e);sl+=nd0;if(nd0>mx)mx=nd0}
 T.forEach(function(t){q+=t.q});
 if(n<mx)return msg('عدد الأساتذة ('+n+') أقل من عدد الحراس اللازمين في أكبر حصة ('+mx+').');
 if(q<sl)return msg('الحجم الساعي غير كاف: المطلوب '+sl+' حراسة والمتاح '+q+'. زد الحصص أو قلل القاعات.');
 var ord=E.map(function(e,i){return i}).sort(function(a,b){return E[a].d.localeCompare(E[b].d)||(tm(E[a]).a||0)-(tm(E[b]).a||0)||a-b});
 var offT=T.map(function(t){return offDay(t.s)}),out=null,rem,err='',att;
 function tm(e){var m=String(e.t||'').match(/(\d{1,2})\s*[:hH.]\s*(\d{2})\D+(\d{1,2})\s*[:hH.]\s*(\d{2})/);return{a:m?+m[1]*60+ +m[2]:null,b:m?+m[3]*60+ +m[4]:null,k:String(e.t||'').replace(/\s+/g,'')}}
 function clash(x,y){if(x.a!==null&&y.a!==null)return x.a<y.b&&y.a<x.b;return x.k===y.k}
 function tryGen(seed){
  var rem=T.map(function(t){return t.q}),cnt=T.map(function(){return 0}),rc=T.map(function(){return 0}),out=[],busy=T.map(function(){return []}),cm=T.map(function(){return 0}),ce=T.map(function(){return 0}),rb=[];
  for(var s=0;s<ord.length;s++){var ex=E[ord[s]],av=[],ot=[],i,dw=new Date(ex.d+'T12:00:00').getDay(),j=T.map(function(){return seed?Math.random():0});
   var xt=tm(ex);
   function free(i){return busy[i].every(function(b){return b.d!==ex.d||!clash(b.t,xt)})}
   function mark(i){busy[i].push({d:ex.d,t:xt})}
   var hh=(xt.a===null||xt.a<780)?'m':'e';function can(i){return offT[i]!==dw&&!sameSub(T[i].s,ex.sub)&&free(i)&&(!T[i].av||T[i].av==hh)&&(hh=='m'?(!T[i].qm||cm[i]<T[i].qm):(!T[i].qe||ce[i]<T[i].qe))}
   for(i=0;i<n;i++)if(rem[i]>0&&can(i))av.push(i);
   var nd=ndOf(ex);if(av.length<nd)return{err:'تعذر ملء قاعات '+ex.d+' ('+ex.t+'): المتاح '+av.length+' أستاذ فقط والمطلوب '+nd+' بعد استبعاد أساتذة المادة الممتحنة وأساتذة يوم العطلة البيداغوجية ومن استنفد حجمه أو بلغ حده الصباحي/المسائي أو لا يعمل في هذه الفترة ومن هو مشغول في نفس التوقيت.'};
   av.sort(function(a,b){return rem[b]-rem[a]||cnt[a]-cnt[b]||j[a]-j[b]||((a+s)%n)-((b+s)%n)});
   var ch=av.slice(0,nd);ch.forEach(function(i){rem[i]--;cnt[i]++;mark(i);if(hh=='m')cm[i]++;else ce[i]++});
   var gg=ex.g||1,nr=nrOf(ex),rm=[],p0=0,q,sz,rn=[],kk=0,used=rb.filter(function(b){return b.d==ex.d&&clash(b.t,xt)}).map(function(b){return b.n}),pool=S.R.map(function(x){return String(x.n).trim()}).filter(function(x,ix,ar){return x&&ar.indexOf(x)==ix});
    for(q=0;q<nr;q++){sz=q<(+ex.dx||0)?gg*2:gg;rm.push(ch.slice(p0,p0+sz));p0+=sz}
    if(pool.length){pool.forEach(function(x){if(rn.length<nr&&used.indexOf(x)<0)rn.push(x)});if(rn.length<nr)return{err:'القاعات المتاحة غير كافية في '+ex.d+' ('+ex.t+'): المطلوب '+nr+' قاعة والمتاح '+rn.length+' بعد استبعاد القاعات المستعملة في حصص متزامنة. أضف قاعات في صفحة المعطيات.'}}
    else while(rn.length<nr){kk++;if(used.indexOf(String(kk))<0)rn.push(String(kk))}
    rn.forEach(function(x){rb.push({d:ex.d,t:xt,n:x})});
    out.push({e:ex,rooms:rm,rn:rn,res:[]})}
   out.forEach(function(o,s2){var ex=o.e,xt=tm(ex),dw=new Date(ex.d+'T12:00:00').getDay(),ot=[],i;
    function ok(i){return offT[i]!==dw&&!sameSub(T[i].s,ex.sub)&&(!T[i].av||T[i].av==((xt.a===null||xt.a<780)?'m':'e'))&&busy[i].every(function(b){return b.d!==ex.d||!clash(b.t,xt)})}
    for(i=0;i<n;i++)if(ok(i))ot.push(i);
    ot.sort(function(a,b){return rc[a]-rc[b]||cnt[a]-cnt[b]||((a+s2)%n)-((b+s2)%n)});
    o.res=ot.slice(0,S.res);o.res.forEach(function(i){rc[i]++;busy[i].push({d:ex.d,t:xt})})});
   return{out:out,rem:rem}}
 for(att=0;att<300&&!out;att++){var r0=tryGen(att);if(r0.out){out=r0.out;rem=r0.rem}else err=r0.err}
 if(!out)return msg(err);
 S.out=out;save();
 var left=rem.reduce(function(a,b){return a+b},0);
 msg('تم التوزيع بنجاح: '+sl+' حراسة على '+out.length+' فترة.'+(left?' بقي '+left+' حصة غير مستعملة لأن الحجم الساعي يفوق المطلوب.':''),true);
 cur='master';render()}
function hdr(t){var i=S.inst;return '<div class="rh"><b>'+esc(i.name||'المؤسسة')+'</b><div>'+esc([i.year,i.term].filter(Boolean).join(' - '))+'</div><div><b>'+t+'</b></div></div>'}
function leg(){return '<div class="leg no-print"><span><i style="background:var(--g)"></i>حراسة</span><span><i style="background:var(--y)"></i>احتياط</span></div>'}
function nm(i){return esc(S.T[i].n)}
function none(){return '<div class="card"><div class="empty">لا يوجد توزيع بعد. أدخل المعطيات ثم اضغط توليد الجدول.</div></div>'}
function master(){
 if(!S.out)return none();var mx=0;S.out.forEach(function(o){if(o.rooms.length>mx)mx=o.rooms.length});
 var h='<div class="card">'+hdr('الجدول الإجمالي لحراسة الاختبارات')+leg()+'<div class="tw"><table><tr><th>التاريخ</th><th>اليوم</th><th>التوقيت</th><th>المادة</th><th>المستوى</th>';
 for(var r=1;r<=mx;r++)h+='<th>'+r+'</th>';h+='<th>الاحتياط</th></tr>';
 S.out.forEach(function(o){var e=o.e;h+='<tr><td>'+esc(e.d)+'</td><td>'+dayName(e.d)+'</td><td>'+esc(e.t)+'</td><td>'+esc(e.sub)+'</td><td>'+LS(e)+'</td>';
  for(var r=0;r<mx;r++)h+=r<o.rooms.length?'<td class="g"><small>'+rl(o.rn&&o.rn[r])+(o.e.m?' • فوجان':'')+'</small><br>'+o.rooms[r].map(nm).join(' + ')+'</td>':'<td></td>';
  h+='<td class="y">'+(o.res.map(nm).join('، ')||'-')+'</td></tr>'});
 return h+'</table></div></div>'}
function daily(){
 if(!S.out)return none();var days=[];S.out.forEach(function(o){if(days.indexOf(o.e.d)<0)days.push(o.e.d)});
 return days.map(function(d){var rows=S.out.filter(function(o){return o.e.d==d}),mx=0;rows.forEach(function(o){if(o.rooms.length>mx)mx=o.rooms.length});
  var h='<div class="card day">'+hdr('جدول الحراسة ليوم '+dayName(d)+' '+d)+leg()+'<div class="tw"><table><tr><th>التوقيت</th><th>المادة</th><th>المستوى</th>';
  for(var r=1;r<=mx;r++)h+='<th>'+r+'</th>';h+='<th>الاحتياط</th></tr>';
  rows.forEach(function(o){h+='<tr><td>'+esc(o.e.t)+'</td><td>'+esc(o.e.sub)+'</td><td>'+LS(o.e)+'</td>';
   for(var r=0;r<mx;r++)h+=r<o.rooms.length?'<td class="g"><small>'+rl(o.rn&&o.rn[r])+(o.e.m?' • فوجان':'')+'</small><br>'+o.rooms[r].map(nm).join(' + ')+'</td>':'<td></td>';
   h+='<td class="y">'+(o.res.map(nm).join('، ')||'-')+'</td></tr>'});
  return h+'</table></div></div>'}).join('')}
function indiv(){
 if(!S.out)return none();if(pick>=S.T.length)pick=0;
 var h='<div class="card no-print"><label>اختر الأستاذ<select onchange="pick=+this.value;render()">'+S.T.map(function(t,i){return '<option value="'+i+'"'+(i==pick?' selected':'')+'>'+esc(t.n)+'</option>'}).join('')+'</select></label></div>';
 var t=S.T[pick],g=0,rv=0,rows='';
 S.out.forEach(function(o,oi){var r=-1,v=o.res.indexOf(pick);o.rooms.forEach(function(g,x){if(g.indexOf(pick)>=0)r=x});if(r<0&&v<0)return;
  if(r>=0)g++;else rv++;
  rows+='<tr><td>'+esc(o.e.d)+'</td><td>'+dayName(o.e.d)+'</td><td>'+esc(o.e.t)+'</td><td>'+esc(o.e.sub)+'</td><td>'+LS(o.e)+'</td><td class="'+(r>=0?'g':'y')+'">'+(r>=0?rl(o.rn&&o.rn[r]):'احتياط')+'</td><td class="no-print"><select onchange="swap('+oi+',this.value)"><option value="">استبدال...</option>'+swOpts(oi)+'</select></td></tr>'});
 h+='<div class="card">'+hdr('جدول حراسة الأستاذ: '+esc(t.n))+'<p style="text-align:center">'+esc([t.s,t.l].filter(Boolean).join(' - '))+' | حراسات: '+g+' من '+t.q+' | احتياط: '+rv+'</p>';
 h+=rows?'<div class="tw"><table><tr><th>التاريخ</th><th>اليوم</th><th>التوقيت</th><th>المادة</th><th>المستوى</th><th>المهمة</th><th class="no-print">تعديل يدوي</th></tr>'+rows+'</table></div>':'<div class="empty">لا توجد حراسات لهذا الأستاذ.</div>';
 h+='</div><div class="card no-print"><h2>إضافة حراسة يدويا لهذا الأستاذ</h2><label>اختر الحصة والقاعة (يحل محل الأستاذ المذكور)<select onchange="addManual(this.value)"><option value="">اختر...</option>'+addOpts()+'</select></label></div>';return h}
function pr(v){if(!S.out){msg('ولد الجدول أولا قبل الطباعة.');return}cur=v;clr();render();setTimeout(function(){try{window.print()}catch(e){msg('تعذرت الطباعة من هذه الصفحة. افتح الرابط في متصفح ثم اطبع.')}},80)}
if(S.out&&S.out.some(function(o){return !o.rn||o.rooms.some(function(g){return !Array.isArray(g)})}))S.out=null;
render();
</script>
</body>
</html>
