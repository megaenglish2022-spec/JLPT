# JLPT
Ai
 <!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>N1 合格研究所</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f5fa;color:#203047;font-family:system-ui,sans-serif}
header{background:#245bd8;color:white;padding:25px 20px}
header h1{margin:0 0 15px;font-size:26px}
main{max-width:720px;margin:auto;padding:18px}
section{background:white;border:1px solid #dce3ef;border-radius:16px;padding:20px;margin-bottom:16px}
.daily{background:#effbf3;border:2px solid #31985a}
.review{background:#f8f1ff;border:2px solid #a56be0}
button{background:#245bd8;color:white;border:0;border-radius:10px;padding:14px;width:100%;font-size:16px;margin:5px 0;cursor:pointer}
.option{background:#edf2ff;color:#203047;text-align:left}
nav{display:grid;grid-template-columns:1fr 1fr;gap:8px}
small{color:#68758a}
h2{margin-top:0}
</style>
</head>
<body>
<header>
<h1>📚 N1 合格研究所</h1>
<div id="countdown"></div>
</header>
<main>
<h1>今日も頑張ろう！</h1>
<p>JLPT N1 個人化學習平台</p>
<section class="daily">
<h2>📅 每日試卷</h2>
<p id="today"></p>
<p>文字語彙・文法・閱讀</p>
<button onclick="start(false)">開始今日練習</button>
</section>
<section class="review">
<h2>📝 學習總評</h2>
<div id="summary"></div>
</section>
<nav>
<button onclick="start(true)">錯題複習</button>
<button onclick="progress()">學習紀錄</button>
</nav>
<section id="quiz" hidden></section>
</main>
<script>
const questions=[
{q:"彼の発言は誤解を（　）かねない。",o:["招き","招く","招いて","招いた"],a:0,e:"招きかねない：有可能招致誤解。動詞ます形去ます＋かねない。",t:"文法"},
{q:"彼女は周囲の反対を（　）、計画を実行した。",o:["よそに","もとに","めぐって","かねて"],a:0,e:"～をよそに：不顧周圍的反對，仍然執行計畫。",t:"文法"},
{q:"「顕著」の読み方は？",o:["けんちょ","けんしょう","げんちょ","けんじゃ"],a:0,e:"顕著（けんちょ）：顯著、明顯。顕著な変化。",t:"文字語彙"},
{q:"彼の努力は称賛に（　）。",o:["たえる","あたる","かける","わたる"],a:0,e:"称賛にたえる：值得讚賞。",t:"文法"},
{q:"「危惧」の意味は？",o:["期待","心配","安心","満足"],a:1,e:"危惧（きぐ）：擔憂、憂慮。将来を危惧する。",t:"文字語彙"},
{q:"結果の（　）を問わず、挑戦することに意義がある。",o:["いかん","かぎり","あまり","ついで"],a:0,e:"～のいかんを問わず：不論結果如何。",t:"文法"}
];
let records=JSON.parse(localStorage.getItem("jlptRecords")||"[]");
let queue=[],pos=0,score=0,started=0;
const quiz=document.getElementById("quiz");
const date=()=>new Date().toLocaleDateString("sv-SE");
document.getElementById("today").textContent=date();
const days=Math.max(0,Math.ceil((new Date("2027-07-04T00:00:00+08:00")-new Date())/86400000));
document.getElementById("countdown").textContent="⏳ 距離預定考試 "+days+" 天";
function wrong(){
return questions.map((q,i)=>i).filter(i=>{
const r=records.filter(x=>x.id===i);
let pending=null;
r.forEach(x=>{
if(!x.ok)pending=x.day;
else if(pending&&x.day>pending)pending=null;
});
return pending!==null;
});
}
function update(){
const n=records.length;
const correct=records.filter(r=>r.ok).length;
document.getElementById("summary").textContent=n?"累計 "+n+" 題｜正確率 "+Math.round(correct/n*100)+"%｜待複習 "+wrong().length+" 題":"尚未作答，完成練習後將顯示學習紀錄。";
}
function start(review){
queue=review?wrong():questions.map((q,i)=>i).sort(()=>Math.random()-.5).slice(0,5);
pos=0;score=0;quiz.hidden=false;
show();quiz.scrollIntoView({behavior:"smooth"});
}
function show(){
if(pos>=queue.length){
quiz.innerHTML="<h2>練習結束</h2><p>"+(queue.length?score+" / "+queue.length:"目前沒有待複習題目")+"</p>";
return;
}
const q=questions[queue[pos]];
quiz.innerHTML="<small>"+q.t+"｜"+(pos+1)+"/"+queue.length+"</small><h2>"+q.q+"</h2><div id='options'></div><div id='feedback'></div>";
q.o.forEach((o,i)=>{
const b=document.createElement("button");
b.className="option";b.textContent=(i+1)+". "+o;
b.onclick=()=>answer(i);
document.getElementById("options").appendChild(b);
});
started=Date.now();
}
function answer(i){
const id=queue[pos],q=questions[id],ok=i===q.a;
if(ok)score++;
records.push({id,ok,choice:i,seconds:Math.round((Date.now()-started)/1000),day:date()});
localStorage.setItem("jlptRecords",JSON.stringify(records));
document.querySelectorAll(".option").forEach((b,j)=>{
b.disabled=true;
if(j===q.a)b.style.background="#b9efca";
else if(j===i)b.style.background="#ffd1d1";
});
document.getElementById("feedback").innerHTML="<h3>"+(ok?"答對了！":"答錯了")+"</h3><p>"+q.e+"</p><button onclick='pos++;show()'>下一題</button>";
update();
}
function progress(){
quiz.hidden=false;
quiz.innerHTML="<h2>📊 學習紀錄</h2>";
["文字語彙","文法"].forEach(t=>{
const r=records.filter(x=>questions[x.id].t===t);
const p=r.length?Math.round(r.filter(x=>x.ok).length/r.length*100):0;
quiz.innerHTML+="<p>"+t+"："+(r.length?p+"%（"+r.length+"題）":"尚未作答")+"</p><progress max='100' value='"+p+"'></progress>";
});
quiz.scrollIntoView({behavior:"smooth"});
}
update();
</script>
</body>
</html>
