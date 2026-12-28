<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>CA Attempt Planner</title>
<meta name="claude:search" content="A study guide and planner for CA Foundation, Intermediate and Final students. Pick your attempt and groups to see a countdown, study phases, a weekly timetable and subject-wise strategy. Ledger-style look.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;800&family=Public+Sans:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f3f7f4;--card:#fff;--ink:#14261f;--mute:#53685f;--line:#bfd5ca;--acc:#1f4fbf;--on:#fff;--red:#b3261e}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0f1c18;--card:#162721;--ink:#e6f1eb;--mute:#9db5aa;--line:#2e493e;--acc:#8fb0ff;--on:#0f1c18;--red:#ff8a80}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0f1c18;--card:#162721;--ink:#e6f1eb;--mute:#9db5aa;--line:#2e493e;--acc:#8fb0ff;--on:#0f1c18;--red:#ff8a80}
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}*{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 'Public Sans',sans-serif}
main{max-width:860px;margin:auto;padding:28px 16px}
h1,h2{font-family:'Bricolage Grotesque',sans-serif;line-height:1.15;margin:0 0 10px}h1{font-size:2.2rem}h2{font-size:1.4rem;margin-top:36px;border-bottom:3px double var(--red);padding-bottom:6px}
.f{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px;margin-top:18px}
label{font-weight:600;font-size:.9rem}select{display:block;width:100%;padding:9px;margin-top:4px;font:inherit;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:4px}
#count{margin-top:20px;background:var(--acc);color:var(--on);padding:18px;border-radius:6px}#count b{font:800 3rem 'Bricolage Grotesque',sans-serif;display:block;line-height:1.1}
.scroll{overflow-x:auto}table{width:100%;border-collapse:collapse;background:var(--card);font-size:.92rem}td,th{border:1px solid var(--line);padding:8px;text-align:left;vertical-align:top}
details{background:var(--card);border:1px solid var(--line);border-radius:4px;margin:8px 0;padding:10px 14px}summary{font-weight:600;cursor:pointer}
details select{max-width:220px}.done label{display:inline-block;margin:4px 14px 0 0;font-weight:400}
small{color:var(--mute)}
:root,:root:not([data-theme=light]),:root[data-theme=dark]{--gold:#c8a45d}
:root{--bg:#f6f4ef;--card:#fff;--ink:#111c33;--mute:#59627a;--line:#ded7c6;--acc:#1b2a4e;--on:#fff;--red:#c8a45d}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0b1222;--card:#131d33;--ink:#eef0f6;--mute:#a7b0c6;--line:#2a3654;--acc:#d9b973;--on:#0b1222;--red:#c8a45d}}
:root[data-theme=dark]{--bg:#0b1222;--card:#131d33;--ink:#eef0f6;--mute:#a7b0c6;--line:#2a3654;--acc:#d9b973;--on:#0b1222}
h1,h2,#count b{font-family:'Fraunces',Georgia,serif}h2{border-bottom:1px solid var(--gold);margin-top:48px}
#count{background:#14213f;color:#fff;border:1px solid var(--gold);border-radius:14px;padding:24px}#count b{color:#e3c887}
details,select{border-radius:10px}th{background:#14213f;color:#e3c887}
#login{min-height:100vh;display:grid;place-items:center;padding:20px;background:radial-gradient(circle at 50% 0,#243761,#0b1222 70%)}
#login[hidden],#app[hidden],#lvbox,#tabs,.off{display:none!important}
nav{display:flex;flex-wrap:wrap;gap:6px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);padding:10px 0;border-bottom:1px solid var(--gold);margin-bottom:24px;z-index:2}nav a{padding:8px 14px;border-radius:10px;color:var(--ink);text-decoration:none;font-weight:600}nav a[aria-current=page]{background:var(--acc);color:var(--on)}
#login form{width:100%;max-width:420px;background:var(--card);border:1px solid var(--gold);border-radius:18px;padding:30px}
#login input[type=text]{display:block;width:100%;margin:4px 0 18px;padding:11px;font:inherit;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink)}
fieldset{border:0;padding:0;margin:0}.lv{display:block;border:1px solid var(--line);border-radius:10px;padding:12px;margin:8px 0;cursor:pointer}.lv:has(:checked){border-color:var(--gold);box-shadow:0 0 0 1px var(--gold)}.lv small{display:block;margin-left:24px;font-weight:400}
.btn{font:600 1rem 'Public Sans',sans-serif;background:var(--acc);color:var(--on);border:0;border-radius:10px;padding:12px;cursor:pointer}
#bar{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:24px}#bar .btn{padding:8px 14px;font-size:.9rem}
</style><link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600;700&display=swap" rel="stylesheet"></head><body>
<div id="login"><form id="lf">
<h1>CA Partner</h1><p>Tell us who you are and where you are in your CA journey.</p>
<label for="nm">Your name</label><input type="text" id="nm" required maxlength="40" autocomplete="given-name">
<fieldset><legend><b>Your level</b></legend>
<label class="lv"><input type="radio" name="l" value="Foundation" required> Foundation<small>Starting the CA course, 4 papers</small></label>
<label class="lv"><input type="radio" name="l" value="Intermediate"> Intermediate<small>Two groups, 6 papers</small></label>
<label class="lv"><input type="radio" name="l" value="Final"> Final<small>The last stage, 6 papers</small></label>
</fieldset><button class="btn" style="width:100%;margin-top:12px">Enter my study desk</button>
<p><small>No password needed. Your details stay in this browser.</small></p>
</form></div>
<main id="app" hidden>
<div id="bar"><b id="who"></b><button type="button" class="btn" id="out">Change student or level</button></div>
<h1>Plan your CA attempt, paper by paper</h1>
<div>Choose your level and attempt. Rate each paper, and your weekly hours shift towards the weak ones.</div>
<div class="f">
<label id="lvbox">Level<select id="lv"><option>Foundation</option><option selected>Intermediate</option><option>Final</option></select></label>
<label>Attempt<select id="at"></select></label>
<label id="gl">Groups<select id="gr"><option value="0">Both groups</option><option value="1">Group 1</option><option value="2">Group 2</option></select></label>
<label>Study hours a day<select id="hr"><option>4</option><option>6</option><option selected>8</option><option>10</option></select></label>
</div>
<div id="count" aria-live="polite"></div>
<h2>Your phases</h2><div class="scroll"><table id="ph"></table></div>
<h2>Your week</h2><div class="scroll"><table id="wk"></table></div>
<h2>Subject strategy</h2><small>Open a paper to rate it and tick off your rounds.</small><div id="sub"></div>
<h2 id="pyq">Past year questions</h2>
<div>Get the papers from ICAI, solve them timed, then tick them off here.</div>
<div id="tabs" style="display:flex;gap:8px;flex-wrap:wrap;margin:12px 0"></div>
<p id="tip"></p>
<p><a style="color:var(--acc);font-weight:600" href="https://boslive.icai.org/education_content.php" target="_blank" rel="noopener">Open ICAI Board of Studies (question papers, suggested answers, RTPs, mock tests)</a></p>
<div class="scroll"><table id="pq"></table></div>
<small>Each box has that subject’s links for that attempt. “Que.” and “Ans.” without a label open the PDF directly. “(page)” opens the attempt’s page and “(list)” opens ICAI’s list, where you choose the attempt and subject.</small>
<h2>Exam guide</h2>
<details><summary>Passing marks</summary>You need at least 40% in each paper and 50% aggregate in the group (or in all Foundation papers). Aim for 60 in your strong papers as a cushion.</details>
<details><summary>How to study every chapter</summary>Read the concept, solve ICAI Study Material questions without looking, note mistakes in one error book, then revise after 1, 7 and 30 days. Finish with RTPs, MTPs and past papers.</details>
<details><summary>In the exam hall</summary>Use reading time, where given, to pick your order. Give about 1.8 minutes per mark, start with your surest question, show working notes, and never leave a sub-part blank in descriptive papers.</details>
<details><summary>If you are doing articleship</summary>Pick 4 hours a day above. Do one concept slot before office and one practice slot after, and save mocks for weekends.</details>
<p><small>Dates for January and May 2027 follow ICAI’s announced schedules as reported in the press. Attempts marked “estimate” use the 1st of the month until ICAI announces dates. Confirm on icai.org, including any amendments for your attempt. This is an unofficial guide.</small></p>
</main>
<script>
const P={Foundation:[[1,'Accounting','Practise daily. Master journal entries, final accounts and partnership. Always balance and show workings.'],[1,'Business Laws','Learn provisions with keywords. Answer as: provision, facts, conclusion.'],[1,'Quantitative Aptitude','Keep a formula sheet and do timed MCQs. There is 0.25 negative marking.'],[1,'Business Economics','Understand graphs, then drill MCQs. There is 0.25 negative marking.']],
Intermediate:[[1,'Advanced Accounting','Cover Accounting Standards early and revise them weekly. Practise consolidation and company accounts with a timer.'],[1,'Corporate and Other Laws','Make section-wise short notes. Write full answers weekly using ICAI language.'],[1,'Taxation','Check which Finance Act and GST amendments apply to your attempt. Practise income computation and input tax credit.'],[2,'Cost and Management Accounting','Solve by hand, not by reading. Keep one format sheet per method.'],[2,'Auditing and Ethics','Read the Standards on Auditing repeatedly. Recall headings from memory.'],[2,'FM and Strategic Management','FM needs daily numericals. SM needs keywords and frameworks in short, structured points.']],
Final:[[1,'Financial Reporting','Ind AS is the core. Summarise each on one page and practise consolidation often.'],[1,'Advanced Financial Management','Build a formula book. Redo derivatives, forex and portfolio problems until the method is automatic.'],[1,'Advanced Auditing and Professional Ethics','Practise case studies. Link each answer to a Standard or ethics clause.'],[2,'Direct Tax and International Taxation','Study amendments and case laws for your attempt. Practise full computations.'],[2,'Indirect Tax Laws','Cover GST provision by provision, then Customs and FTP. Use flowcharts.'],[2,'Integrated Business Solutions','Open-book case study paper. Practise linking subjects, and index your material.']]};
const A={Foundation:['2027-01-03|January 2027','2027-05-15|May 2027','2027-09-01|September 2027 (estimate)','2028-01-01|January 2028 (estimate)','2028-05-01|May 2028 (estimate)','2028-09-01|September 2028 (estimate)'],Intermediate:['2027-01-02|January 2027','2027-05-04|May 2027','2027-09-01|September 2027 (estimate)','2028-01-01|January 2028 (estimate)','2028-05-01|May 2028 (estimate)','2028-09-01|September 2028 (estimate)'],Final:['2027-05-03|May 2027','2027-11-01|November 2027 (estimate)','2028-05-01|May 2028 (estimate)','2028-11-01|November 2028 (estimate)']};
const $=i=>document.getElementById(i);let S={};
try{S=JSON.parse(localStorage.getItem('ca'))||{}}catch(e){}
const save=()=>{try{localStorage.setItem('ca',JSON.stringify(S))}catch(e){}};
const day=d=>d.toLocaleDateString('en-IN',{day:'numeric',month:'short',year:'numeric'});
function attempts(){const l=$('lv').value;$('at').innerHTML=A[l].map(x=>{const[d,n]=x.split('|');return`<option value="${d}">${n}</option>`}).join('');$('at').selectedIndex=l=='Final'?0:1}
const papers=()=>P[$('lv').value].filter(p=>$('lv').value=='Foundation'||$('gr').value==0||p[0]==$('gr').value);
function plan(){
 $('gl').hidden=$('lv').value=='Foundation';
 const now=new Date();now.setHours(0,0,0,0);const ex=new Date($('at').value+'T00:00'),n=Math.max(0,Math.round((ex-now)/864e5));
 $('count').innerHTML=`<b>${n} days</b>until your first paper on ${day(ex)}. About ${n*$('hr').value} study hours left at your pace.`;
 const ph=n>75?[['First reading and practice',.6,'Finish the syllabus and make short notes.'],['First revision',.25,'Revise every paper; redo marked questions.'],['Mocks and final revision',.15,'At least two full mocks per paper.']]:n>20?[['Priority coverage',.5,'High-weight chapters first, using ICAI material.'],['Revision',.3,'Short notes and error book.'],['Mocks',.2,'Timed papers, then fix gaps.']]:[['Final revision',1,'No new topics. Short notes, formulas, amendments and sleep.']];
 let s=+now;$('ph').innerHTML='<tr><th>Phase</th><th>Dates</th><th>Goal</th></tr>'+ph.map(([t,f,g])=>{const e=s+f*(ex-now),r=`<tr><td>${t}</td><td>${day(new Date(s))} to ${day(new Date(e))}</td><td>${g}</td></tr>`;s=e;return r}).join('');
 const p=papers(),w=p.map(x=>+(S['r'+x[1]]||2)),sum=w.reduce((a,b)=>a+b),c=w.map(()=>0),slots=[];
 for(let i=0;i<12;i++){let k=0;w.forEach((v,j)=>{if(v/sum*(i+1)-c[j]>w[k]/sum*(i+1)-c[k])k=j});c[k]++;slots.push(p[k][1])}
 const h=$('hr').value/2;
 $('wk').innerHTML=`<tr><th>Day</th><th>Slot 1 (${h} h)</th><th>Slot 2 (${h} h)</th></tr>`+['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'].map((d,i)=>`<tr><td>${d}</td><td>${slots[2*i]}</td><td>${slots[2*i+1]}</td></tr>`).join('')+'<tr><td>Sunday</td><td>One timed test</td><td>Review errors, then rest</td></tr>';
}
function subjects(){
 $('sub').innerHTML=papers().map(([g,n,t])=>`<details><summary>${n}</summary><p>${t}</p><label>My confidence<select data-n="${n}"><option value="3">Weak</option><option value="2">Average</option><option value="1">Strong</option></select></label><div class="done">${['First reading','Revision 1','Revision 2','Mock test'].map(x=>`<label><input type="checkbox" data-k="${n+x}"${S[n+x]?' checked':''}> ${x}</label>`).join('')}</div></details>`).join('');
 document.querySelectorAll('[data-n]').forEach(e=>e.value=S['r'+e.dataset.n]||2);
}
$('sub').onchange=e=>{const t=e.target;if(t.dataset.n){S['r'+t.dataset.n]=t.value;plan()}else S[t.dataset.k]=t.checked;save()};
['lv','at','gr','hr'].forEach(i=>$(i).onchange=()=>{if(i=='lv')attempts();['lv','at','gr','hr'].forEach(k=>S[k]=$(k).value);save();plan();subjects()});
if(S.lv)$('lv').value=S.lv;attempts();['at','gr','hr'].forEach(k=>{if(S[k])$(k).value=S[k]});
if($('at').selectedIndex<0)$('at').selectedIndex=0;
plan();subjects();
const TIP={Foundation:'New to CA exams: finish a chapter first, then solve its past questions. Start full timed papers once half the syllabus is done.',Intermediate:'Solve past questions chapter by chapter during first reading, and keep full papers for revision. Mark every question you could not start.',Final:'Practise case-based questions and write complete answers. Check older answers against the law and standards that apply to your attempt.'};
const OLD=['May 2024','Sep 2024','Jan 2025','May 2025','Sep 2025','Jan 2026','May 2026','Sep 2026'];
const YR={Foundation:['Jun 2024',...OLD.slice(1)],Intermediate:OLD,Final:['May 2024','Nov 2024','May 2025','Sep 2025','Jan 2026','May 2026','Nov 2026']};
const R='https://resource.cdn.icai.org/',rr=(ids,p)=>ids.map((id,i)=>R+id+p+(i+1)+'.pdf');
const RP={Intermediate:{'Sep 2026':rr([92943,92944,93078,92945,92946,93044],'rtp-int-sep2026-')},Final:{'Nov 2026':rr([93963,93964,93965,93966,93967,93968],'bos-aps6169-rtp-nov2026-ch')}};
const LR={Foundation:rr([94700,94701,94702,94703],'bos-aps6578-p'),Intermediate:rr([94896,94897,94898,94899,94900,94901],'bos-aps6603-jan2027-p')};
let tab=$('lv').value;
function pyq(){$('tabs').innerHTML=Object.keys(P).map(l=>`<button data-l="${l}" aria-pressed="${l==tab}" style="font:inherit;padding:8px 16px;border-radius:4px;cursor:pointer;border:1px solid var(--acc);background:${l==tab?'var(--acc)':'var(--card)'};color:${l==tab?'var(--on)':'var(--ink)'}">${l}</button>`).join('');
$('tip').textContent=TIP[tab];
const I='https://www.icai.org/post/',C='https://resource.cdn.icai.org/';
const a=(u,t)=>`<a style="color:var(--acc);white-space:nowrap" href="${u}" target="_blank" rel="noopener">${t}</a>`;
const LIST={Foundation:I+'suggested-answer-foundation-course',Intermediate:I+'suggested-answer-intermediate',Final:I+'suggested-answer-final-course'};
const DIR={Foundation:{'Jan 2026':'fnd-jan2026','May 2026':'fnd-may2026','Sep 2026':'fnd-sep2026'},Intermediate:{'Jan 2026':'inter-jan2026','May 2026':'inter-may2026','Sep 2026':'inter-sep2026'},Final:{'Sep 2025':'final-sep2025','Jan 2026':'final-jan2026','May 2026':'final-may2026'}};
const ans=y=>{const s=(DIR[tab]||{})[y];if(tab=='Final'&&y=='Nov 2026')return'<small>Answers awaited</small>';return s?a(I+'sugg-ans-'+s,'Que. and Ans.'):a(LIST[tab],'ICAI list')};
const f=(ids,pre)=>ids.map((id,i)=>C+id+pre+(i+1)+'.pdf');
const QP={Foundation:{'Jan 2026':[...f([90640,90641],'bos-aps4047-fnd-jan2026-p'),C+'91185exam-aps4305-mcq-jan2026-fnd-p3.pdf',C+'91186exam-aps4305-mcq-jan2026-fnd-p4.pdf'],'May 2026':[...f([92236,92284],'bos-aps5106-p'),C+'93045exam-may2026-mcq-keys-fnd-p3.pdf',C+'93046exam-may2026-mcq-keys-fnd-p4.pdf'],'Sep 2026':f([94143,94162,94179,94331],'bos-aps6246-fnd-sep2026-p')},Intermediate:{'Jan 2026':f([90276,90277,90292,90301,90667,90369],'bos-aps3856-int-jan2026-p'),'May 2026':f([92099,92143,92144,92190,92223,92261],'bos-aps4903-int-may2026-p'),'Sep 2026':f([94131,94157,94185,94186,94207,94309],'bos-aps4903-int-sep2026-p')},Final:{'May 2026':f([92055,92056,92098,92141,92142,92220],'bos-aps4903-final-may2026-p'),'Nov 2026':f([94993,95256,95257,95258,95259,95260],'bos-aps6677-final-nov2026-p')}};
const AN={Foundation:{'Jan 2026':f([91195,91196,91197,91198],'bos-aps4356-sa-fnd-p'),'May 2026':f([93069,93070,93071,93072],'bos-aps5734-fnd-may2026-p'),'Sep 2026':['95040bos-accounting061126','95041bos-paper2-2061126','95042bos-paper3-2061126','95043bos-paper4-2061126'].map(x=>C+x+'.pdf')},Intermediate:{'Jan 2026':f([91199,91200,91201,91202,91203,91204],'bos-aps4356-sa-int-p'),'May 2026':f([92872,92873,92874,92875,92876,92877],'bos-sa-int-may2026-p'),'Sep 2026':f([94853,94854,94855,94856,94857,94858],'bos-aps6590-sep2026-sa')},Final:{'May 2026':[,,,C+'92768bos-sa-final-may2026-p4.pdf']}};
const RD={Intermediate:{'May 2024':'rtp-intermediate-course-may2024','Jan 2025':'rtp-intermediate-course-jan2025'},Final:{'May 2026':'rtp-final-course-may2026'}};
const rtp=y=>{const s=(RD[tab]||{})[y];return a(s?I+s:tab=='Foundation'?'https://boslive.icai.org/':'https://boslive.icai.org/education_content_rtp.php?c='+tab,s?'RTP':'RTP list')};
const mtp=a('https://boslive.icai.org/education_content.php?p=Mock%20Test%20Papers','MTP list');
const n=x=>C+x+'.pdf';
Object.assign(QP.Intermediate,{'Jan 2025':['84035bos67735','84075bos67789','84221bos67894-p3','84222bos67894-p4','84223bos67894-p5','84224bos67894-p6'].map(n),'May 2025':['85767bos-aps471-int-p1','85778bos-aps471-int-p2','85835bos-aps471-int-p3','86049bos-aps471-int-p4','86050bos-aps471-int-p5','86051bos-aps471-int-p6'].map(n),'Sep 2025':['88187bos-aps2271-int-p1-sep2025','88188bos-aps2271-int-p2-sep2025','88227bos-aps2271-int-p3-sep2025','88318bos-aps2271-int-p4-sep2025','88273bos-aps2271-int-p5-sep2025','88294bos160925'].map(n)});
Object.assign(AN.Intermediate,{'Jan 2025':['84875bos68360-p1','84876bos68360-p2','84877bos68360-p3','84878bos68360-p4','84879bos68360-p5','84880bos68360-p6'].map(n),'May 2025':[n('86851bos-sa-int-may2025-g1-p1'),n('86852bos-sa-int-may2025-g1-p2'),[n('87255bos-sa-int-may2025-g1-p3a'),n('87256bos-sa-int-may2025-g1-p3b')],n('86854bos-sa-int-may2025-g2-p4'),n('86855bos-sa-int-may2025-g2-p5'),[n('87257bos-sa-int-may2025-g2-p6a'),n('87258bos-sa-int-may2025-g2-p6b')]],'Sep 2025':['89270bos-aps3012-int-p1','89271bos-aps3012-int-p2','89272bos-aps3012-int-p3','89273bos-aps3012-int-p4','89274bos-aps3012-int-p5','89275bos-aps3012-int-p6'].map(n)});
const z=x=>'https://cdn.shopify.com/s/files/1/0023/3200/0311/files/'+x+'.pdf';
const six=['FR','AFM','Audit','DT','IDT','IBS'],m=(l,t)=>l.map(k=>z(t.replace('#',k)));
const it=['Adv_Accounts','Law','Tax','Cost','Audit','FM-SM'];
Object.assign(QP.Final,{'May 2024':m(six,'CA_Final_#_May_24_Question_Paper'),'Nov 2024':m(six,'CA_Final_#_Nov_24_Question_Paper'),'May 2025':f([85768,85769,85945,85946,85947,85948],'bos-aps471-final-p'),'Sep 2025':['88181bos-aps2265-final-p1','88182bos-aps2265-final-p2','88298bos-final160925-p3','88299bos-final160925-p4','88300bos-final160925-p5','88274bos-aps2265-final-p6'].map(n),'Jan 2026':f([90237,90270,90287,90293,90320,90368],'bos-aps3809-final-p')});
Object.assign(AN.Final,{'May 2024':m(six,'CA_Final_#_May_24_Suggested_Answer'),'Nov 2024':m(six,'#_Nov_24_Suggested_Answers'),'May 2025':['86857bos-sa-final-may2025-g1-p1','86858bos-sa-final-may2025-g1-p2','86859bos-sa-final-may2025-g1-p3','86860bos-sa-final-may2025-g2-p4','86861bos-sa-final-may2025-g2-p5','86862bos-sa-final-may2025-g2-p6'].map(n),'Sep 2025':f([89276,89277,89278,89279,89280,89281],'bos-aps3012-final-p'),'Jan 2026':f([91141,91147,91143,91144,91145,91146],'bos-aps4314-sa-jan2026-p'),'May 2026':f([92765,92766,92767,92768,92769,92770],'bos-sa-final-may2026-p')});
Object.assign(QP.Intermediate,{'May 2024':m(it,'CA_Inter_#_May_24_Question_Paper'),'Sep 2024':[...m(it.slice(0,4),'CA_Inter_#_Sep_24_Question_Paper'),n('82232bos66294'),z('CA_Inter_FM-SM_Sep_24_Question_Paper')]});
Object.assign(AN.Intermediate,{'May 2024':m(it,'CA_Inter_#_May_24_Suggested_Answer'),'Sep 2024':['A_Sep_24_A','L_Sep_A','T_Sep_A','C_Sep_A','Au_Sep_A','F_Sep_A'].map(z)});
Object.assign(QP.Foundation,{'Jun 2024':[z('CA_Foundation_Accounts_June_24_Question_Paper'),z('CA_Foundation_Law_Jun_24_Question_Paper')],'Sep 2024':m(['Accounts','Law'],'CA_Foundation_#_Sep_24_Question_Paper'),'Jan 2025':[z('F_Acs_Jan_25_Q'),z('F_Law_Jan_25_Q')],'May 2025':['85933bos-aps655-fnd-acc-p1','85949bos-aps655-fnd-bl-p1'].map(n),'Sep 2025':['88313bos-aps2395-fnd-sep2025-p1','88339bos-aps2395-fnd-sep2025-p2'].map(n)});
Object.assign(AN.Foundation,{'Jun 2024':m(['Accounts','Law'],'CA_Foundation_#_June_24_Suggested_Answer'),'Sep 2024':m(['Acs','Law'],'F_#_Sep_24_A'),'Jan 2025':[z('F_Acs_Jan_25_A'),n('84882bos68361-p2')],'May 2025':['86849bos-acc-sugg-ans-may2025-p1','86850bos-acc-sugg-ans-may2025-p2'].map(n),'Sep 2025':f([89266,89267],'bos-aps3012-fnd-p')});
$('pq').innerHTML='<tr><th>Paper</th>'+YR[tab].map(y=>`<th>${y}</th>`).join('')+'</tr>'+P[tab].map(([g,n],i)=>`<tr><td>${n}</td>${YR[tab].map(y=>{const k='q'+n+y,u=((QP[tab]||{})[y]||[])[i],v=((AN[tab]||{})[y]||[])[i];return`<td><input type="checkbox" data-k="${k}" aria-label="${n} ${y} solved"${S[k]?' checked':''}>${(()=>{const qp=tab=='Foundation'?'https://boslive.icai.org/':I+'question-papers-'+(tab=='Final'?'final':'intermediate')+'-course',s=(DIR[tab]||{})[y],r=(RD[tab]||{})[y];return[u?a(u,'Que.'):tab=='Foundation'&&i>1&&['Jun 2024','Sep 2024','Jan 2025','May 2025','Sep 2025'].includes(y)?'<small>Paper not there</small>':a(qp,'Que. (list)'),v?[].concat(v).map((h,j,all)=>a(h,'Ans.'+(all.length>1?' '+'AB'[j]:''))).join(' '):tab=='Final'&&y=='Nov 2026'?'<small>Ans. awaited</small>':s?a(I+'sugg-ans-'+s,'Ans. (page)'):a(LIST[tab],'Ans. (list)'),((RP[tab]||{})[y]||[])[i]?a(RP[tab][y][i],'RTP'):a(r?I+r:tab=='Foundation'?'https://boslive.icai.org/':'https://boslive.icai.org/education_content_rtp.php?c='+tab,r?'RTP (page)':'RTP (list)'),a('https://boslive.icai.org/education_content.php?p=Mock%20Test%20Papers','MTP (list)')].map(x=>'<br>'+x).join('')})()}</td>`}).join('')}</tr>`).join('')}
$('tabs').onclick=e=>{const l=e.target.dataset.l;if(l){tab=l;pyq()}};
$('pq').onchange=e=>{S[e.target.dataset.k]=e.target.checked;save()};
$('lv').addEventListener('change',()=>{tab=$('lv').value;pyq()});
pyq();
function enter(){$('login').hidden=true;$('app').hidden=false;$('who').textContent=S.name+', CA '+$('lv').value}
$('lf').onsubmit=e=>{e.preventDefault();const l=document.querySelector('[name=l]:checked').value;S.name=$('nm').value.trim()||'Student';S.lv=l;if($('lv').value!=l){$('lv').value=l;$('lv').dispatchEvent(new Event('change'))}save();enter();scrollTo(0,0)};
$('out').onclick=()=>{delete S.name;save();$('nm').value='';$('lf').reset();$('app').hidden=true;$('login').hidden=false};
if(S.name)enter();
const nav=document.createElement('nav');nav.innerHTML='<a href="#home">Home</a><a href="#details">Details</a><a href="#papers">Past year papers</a>';$('bar').after(nav);
let sec='home';const parts=[...$('app').children].filter(el=>el!=nav&&el.id!='bar');
parts.forEach(el=>{if(el.id=='pyq')sec='papers';else if(el.tagName=='H2')sec='details';if(el.tagName=='P'&&el==parts.at(-1))sec='home';el.dataset.s=sec});
function show(){const h=['details','papers'].includes(location.hash.slice(1))?location.hash.slice(1):'home';parts.forEach(el=>el.classList.toggle('off',el.dataset.s!=h));nav.querySelectorAll('a').forEach(a=>a.hash=='#'+h?a.setAttribute('aria-current','page'):a.removeAttribute('aria-current'));scrollTo(0,0)}
window.addEventListener('hashchange',show);show();
const add=(ref,html,s)=>{const d=document.createElement('div');d.innerHTML=html;d.dataset.s=s;ref.before(d);parts.push(d);return d};
const cards=add($('count'),'<h2>Your level</h2><div class="f">'+Object.keys(P).map(l=>`<button type="button" class="btn" data-l="${l}" style="padding:22px">CA ${l}<br><small style="color:inherit">Past papers, RTPs, MTPs and answers</small></button>`).join('')+'</div>','home');
cards.onclick=e=>{const b=e.target.closest('[data-l]');if(b){tab=b.dataset.l;pyq();location.hash='papers'}};
const perf=add(parts.at(-2),'','home');
function mine(){cards.querySelectorAll('[data-l]').forEach(b=>b.hidden=b.dataset.l!=$('lv').value);perf.innerHTML='<h2>My performance</h2>'+[$('lv').value].map(l=>{const t=P[l].length*YR[l].length,d=P[l].reduce((s,p)=>s+YR[l].filter(y=>S['q'+p[1]+y]).length,0);return`<p>CA ${l}: ${d} of ${t} past papers solved<br><progress max="${t}" value="${d}" style="width:100%"></progress></p>`}).join('')}
const tools=add($('pq').parentElement,'<p id="more"></p><input id="q" type="search" placeholder="Search a paper, e.g. tax" aria-label="Search papers" style="font:inherit;padding:10px;width:100%;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink)"><p><label><input type="checkbox" id="only"> Show bookmarked papers only</label></p>','papers');
function filter(){const q=$('q').value.toLowerCase();[...$('pq').rows].slice(1).forEach(r=>{const b=r.cells[0].querySelector('button');r.hidden=!r.cells[0].textContent.toLowerCase().includes(q)||($('only').checked&&!S[b.dataset.b])})}
function deco(){[...$('pq').rows].slice(1).forEach(r=>{const k='b'+r.cells[0].textContent,b=document.createElement('button');b.type='button';b.dataset.b=k;b.textContent=S[k]?'★':'☆';b.setAttribute('aria-label','Bookmark paper');b.setAttribute('aria-pressed',!!S[k]);b.style.cssText='border:0;background:none;color:var(--gold);font-size:1.2rem;cursor:pointer';r.cells[0].prepend(b)});
$('more').innerHTML=a(tab=='Foundation'?'https://boslive.icai.org/':'https://boslive.icai.org/education_content_rtp.php?c='+tab,'Revision Test Papers (RTP)')+' &nbsp; '+a('https://boslive.icai.org/education_content.php?p=Mock%20Test%20Papers','Mock Test Papers (MTP)')+(LR[tab]?'<br><br><b>January 2027 RTPs:</b> '+LR[tab].map((u,i)=>a(u,P[tab][i][1])).join(' \u00b7 '):'')+(tab=='Intermediate'?'<br><small>'+a(R+'95131bos-aps6603-p5-corrigendum.pdf','Auditing RTP correction (January 2027)')+'</small>':tab=='Final'?'<br><small>'+a(R+'94274bos-aps6169-rtp-nov2026-ch2-corrign.pdf','AFM RTP correction (November 2026)')+'</small>':'');filter()}
$('pq').addEventListener('click',e=>{const k=e.target.dataset.b;if(k){S[k]=!S[k];save();e.target.textContent=S[k]?'★':'☆';e.target.setAttribute('aria-pressed',S[k]);filter()}});
$('q').oninput=$('only').onchange=filter;new MutationObserver(deco).observe($('pq'),{childList:true});
const pick=add($('pq').parentElement,'<div class="f" style="margin-bottom:12px"><label>Attempt<select id="fa"></select></label><label>Document type<select id="ft"><option value="">All</option><option value="Que">Question papers</option><option value="Ans">Suggested answers</option><option value="RTP">RTP</option><option value="MTP">MTP</option></select></label></div>','papers');
function arrange(){const y=$('fa').value,t=$('ft').value;[...$('pq').rows].forEach(r=>[...r.cells].forEach((c,i)=>{if(i)c.hidden=!!y&&YR[tab][i-1]!=y}));$('pq').querySelectorAll('td a, td small').forEach(x=>{const off=!!t&&!x.textContent.startsWith(t)&&!(t=='Que'&&x.textContent=='Paper not there');x.style.display=off?'none':'';if(x.previousSibling&&x.previousSibling.nodeName=='BR')x.previousSibling.style.display=off?'none':''})}
function years(){$('fa').innerHTML='<option value="">All attempts</option>'+[...YR[tab]].reverse().map(y=>`<option>${y}</option>`).join('');arrange()}
$('fa').onchange=$('ft').onchange=arrange;new MutationObserver(years).observe($('pq'),{childList:true});
window.addEventListener('hashchange',mine);$('lf').addEventListener('submit',mine);mine();deco();years();show();
</script></body></html>
