[index.html](https://github.com/user-attachments/files/35865563/index.html)
# Nivaan-s-Discipline
Life Improvement
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><meta name="theme-color" content="#173b66"><title>My Discipline Champion</title>
<style>
:root{--navy:#173b66;--green:#16865b;--gold:#d69b22;--bg:#f3f6fa;--ink:#172638;--muted:#667789;--line:#e2e8f0}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px system-ui,-apple-system,Segoe UI,sans-serif}
header{background:var(--navy);color:white;padding:22px max(18px,calc((100% - 1080px)/2));display:flex;justify-content:space-between;align-items:center;gap:12px}
header h1{font-size:20px;margin:0}header small{color:#d8e6f5}.wrap{max-width:1080px;margin:24px auto;padding:0 16px}.card{background:white;border:1px solid var(--line);border-radius:16px;padding:20px;margin-bottom:16px;box-shadow:0 4px 16px #193b6410}
h2{font-size:20px;margin:0 0 14px}h3{font-size:16px;margin:0 0 8px}.muted{color:var(--muted);font-size:14px}.row{display:flex;gap:12px;align-items:center;justify-content:space-between;flex-wrap:wrap}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.stat{background:#f4f7fa;border-radius:12px;padding:14px}.stat strong{font-size:28px;color:var(--green);display:block}.btn{border:0;border-radius:10px;padding:11px 15px;background:var(--green);color:white;font-weight:650;cursor:pointer}.btn.secondary{background:#eaf0f6;color:var(--navy)}.btn.danger{background:#fff0f0;color:#a12d2d}.btn:disabled{opacity:.5;cursor:not-allowed}
input,select{width:100%;padding:11px;border:1px solid #ccd6e0;border-radius:9px;margin:5px 0 12px;font:inherit;background:white}label{font-size:13px;font-weight:650;color:#526274}
.task{border:1px solid var(--line);border-radius:12px;padding:13px;margin:9px 0}.pill{font-size:12px;border-radius:30px;padding:5px 9px;background:#edf2f7;color:#506174}.ok{background:#e6f6ed;color:#147449}.wait{background:#fff4dc;color:#946400}.hidden{display:none!important}.notice{padding:12px;border-radius:10px;background:#eef5ff;color:#234e7c;margin:10px 0}.error{background:#fff0f0;color:#9d2525}.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}.tabs button{border:1px solid var(--line);background:white;color:var(--ink)}.tabs button.active{background:var(--navy);color:white}.task-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}.footer{font-size:12px;color:var(--muted);text-align:center;padding:24px}
@media(max-width:600px){header{align-items:flex-start;flex-direction:column}.wrap{margin:14px auto}.card{padding:15px}}
</style></head><body>
<header><div><h1>🏆 My Discipline Champion</h1><small>Dream big · Stay disciplined · Earn your success</small></div><div id="account" class="hidden"><span id="who"></span> <button class="btn secondary" id="logout">Sign out</button></div></header>
<main class="wrap">
<section id="loading" class="card">Loading your family app…</section>
<section id="setup" class="card hidden"><h2>Set up your family</h2><p class="muted">Create the family and all three secure accounts. This one-time setup is available only before the first family is created.</p><div id="setupMsg"></div>
<form id="setupForm"><div class="grid">
<div><label>Family name</label><input name="familyName" placeholder="Our Family" required></div>
<div><label>Child's name</label><input name="childName" required><label>Child username</label><input name="childUsername" required><label>Child PIN (4–8 digits)</label><input name="childPin" inputmode="numeric" pattern="[0-9]{4,8}" required></div>
<div><label>Parent 1 name</label><input name="parent1Name" required><label>Parent 1 username</label><input name="parent1Username" required><label>Parent 1 password (10+ characters)</label><input name="parent1Password" type="password" minlength="10" required></div>
<div><label>Parent 2 name</label><input name="parent2Name" required><label>Parent 2 username</label><input name="parent2Username" required><label>Parent 2 password (10+ characters)</label><input name="parent2Password" type="password" minlength="10" required></div>
</div><button class="btn">Create family accounts</button></form></section>
<section id="login" class="card hidden"><h2>Welcome back</h2><p class="muted">Sign in with your family username. Your son uses his PIN; parents use their password.</p><div id="loginMsg"></div><form id="loginForm"><label>Username</label><input name="username" autocomplete="username" required><label>Password or PIN</label><input name="password" type="password" autocomplete="current-password" required><button class="btn">Sign in</button></form></section>
<section id="app" class="hidden">
<div class="row" style="margin-bottom:14px"><div><h2 id="greeting">Hello, Champion!</h2><div class="muted" id="roleCaption"></div></div><div class="pill">Family workspace</div></div>
<div id="stats" class="grid"></div>
<div id="childPanel" class="hidden">
<div class="card"><div class="row"><h2>My daily missions</h2><select id="dayFilter" style="max-width:180px"><option>All</option><option>School days</option><option>Weekends</option><option>Every day</option></select></div><div id="tasks"></div></div>
<div class="card"><h2>My goals</h2><div id="goals"></div></div>
</div>
<div id="parentPanel" class="hidden">
<div class="card"><h2>Task approval centre</h2><p class="muted">Review each submission. Points are only awarded after approval.</p><div id="reviews"></div></div>
<div class="card"><h2>Manage daily tasks</h2><form id="taskForm"><div class="grid"><div><label>Task name</label><input name="name" required></div><div><label>Time</label><input name="time" placeholder="5:00 PM"></div><div><label>Duration</label><input name="duration" placeholder="30 minutes"></div><div><label>Points</label><input name="points" type="number" min="1" max="100" value="10" required></div><div><label>Frequency</label><select name="frequency"><option>Every day</option><option>School days</option><option>Weekends</option></select></div></div><button class="btn">Add task</button></form><div id="manageTasks"></div></div>
<div class="card"><h2>Long-term goals</h2><form id="goalForm"><div class="grid"><div><label>Goal title</label><input name="title" required></div><div><label>Duration in days</label><input name="durationDays" type="number" value="30" min="1"></div><div><label>Description</label><input name="description"></div></div><button class="btn">Add goal</button></form></div>
<div class="card"><h2>Weekly report</h2><div id="weekly"></div></div>
</div></section>
<div class="footer">A family project to build responsibility, confidence and consistency.</div>
</main>
<script>
const $=id=>document.getElementById(id);
let me=null,tasks=[],goals=[];
async function api(url,opts={}){const r=await fetch('/api'+url,{...opts,headers:{'Content-Type':'application/json',...(opts.headers||{})}});const d=await r.json().catch(()=>({}));if(!r.ok)throw Error(d.error||'Something went wrong');return d}
function show(id){['loading','setup','login','app'].forEach(x=>$(x).classList.toggle('hidden',x!==id))}
function msg(id,s,bad=false){$(id).innerHTML=s?`<div class="notice ${bad?'error':''}">${esc(s)}</div>`:''}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
async function init(){try{const s=await api('/status');if(!s.setupComplete){show('setup');return}try{const d=await api('/me');me=d.user;await render()}catch{show('login')}}catch(e){show('login');msg('loginMsg',e.message,true)}}
$('setupForm').onsubmit=async e=>{e.preventDefault();const body=Object.fromEntries(new FormData(e.target));try{await api('/setup',{method:'POST',body:JSON.stringify(body)});msg('setupMsg','Family created. Please sign in.');show('login')}catch(x){msg('setupMsg',x.message,true)}};
$('loginForm').onsubmit=async e=>{e.preventDefault();const body=Object.fromEntries(new FormData(e.target));try{const d=await api('/login',{method:'POST',body:JSON.stringify(body)});me=d.user;await render()}catch(x){msg('loginMsg',x.message,true)}};
$('logout').onclick=async()=>{await api('/logout',{method:'POST'});me=null;show('login')};
async function render(){show('app');$('account').classList.remove('hidden');$('who').textContent=me.displayName+' · '+(me.role==='parent'?'Parent':'Child');$('greeting').textContent='Hello, '+me.displayName+'!';$('roleCaption').textContent=me.role==='parent'?'Parent administration and family progress':'Your missions, music practice and achievements';$('childPanel').classList.toggle('hidden',me.role!=='child');$('parentPanel').classList.toggle('hidden',me.role!=='parent');await Promise.all([loadTasks(),loadGoals(),loadSummary()]);if(me.role==='parent')await Promise.all([loadReviews(),loadWeekly()])}
async function loadSummary(){const d=await api('/summary');$('stats').innerHTML=`<div class="stat"><strong>${d.earned}</strong><span class="muted">Approved points today</span></div><div class="stat"><strong>${d.approved}</strong><span class="muted">Tasks approved</span></div><div class="stat"><strong>${d.pending}</strong><span class="muted">Awaiting review</span></div>`}
async function loadTasks(){const d=await api('/tasks');tasks=d.tasks;const filter=$('dayFilter').value;const visible=tasks.filter(t=>filter==='All'||t.frequency===filter||t.frequency==='Every day');if(me.role==='child'){$('tasks').innerHTML=visible.map(t=>{const status=t.submission_status;return `<div class="task"><div class="row"><div><b>${esc(t.name)}</b><div class="muted">${esc(t.time)} · ${esc(t.duration)} · ${t.points} points</div></div><span class="pill ${status==='approved'?'ok':status==='pending'?'wait':''}">${status==='approved'?'Approved':status==='pending'?'Awaiting parent': 'Not submitted'}</span></div>${status?'<p class="muted">Submission recorded for today.</p>':`<div class="task-actions"><button class="btn" onclick="submitTask(${t.id})">I completed this task</button></div>`}</div>`}).join('')||'<p class="muted">No tasks for this schedule.</p>'}
else{$('manageTasks').innerHTML=tasks.map(t=>`<div class="task row"><div><b>${esc(t.name)}</b><div class="muted">${esc(t.time)} · ${t.points} points · ${esc(t.frequency)}</div></div><button class="btn danger" onclick="deleteTask(${t.id})">Remove</button></div>`).join('')}}
$('dayFilter').onchange=loadTasks;
window.submitTask=async id=>{try{await api('/submissions/'+id,{method:'POST',body:JSON.stringify({})});await loadTasks();await loadSummary()}catch(e){alert(e.message)}};
async function loadReviews(){const d=await api('/submissions');$('reviews').innerHTML=d.submissions.map(s=>`<div class="task"><div class="row"><div><b>${esc(s.task_name)}</b><div class="muted">${esc(s.child_name)} · ${esc(s.task_date)} · ${s.points} points</div></div><span class="pill ${s.status==='approved'?'ok':s.status==='pending'?'wait':''}">${esc(s.status)}</span></div>${s.status==='pending'?`<div class="task-actions"><button class="btn" onclick="review(${s.id},'approved')">Approve</button><button class="btn danger" onclick="review(${s.id},'rejected')">Reject</button></div>`:`<p class="muted">Reviewed by ${esc(s.reviewer||'Parent')}</p>`}</div>`).join('')||'<p class="muted">No submissions to review today.</p>'}
window.review=async(id,decision)=>{try{await api('/submissions/'+id+'/review',{method:'POST',body:JSON.stringify({decision})});await loadReviews();await loadSummary()}catch(e){alert(e.message)}};
$('taskForm').onsubmit=async e=>{e.preventDefault();const b=Object.fromEntries(new FormData(e.target));b.points=Number(b.points);try{await api('/tasks',{method:'POST',body:JSON.stringify(b)});e.target.reset();await loadTasks()}catch(x){alert(x.message)}};
window.deleteTask=async id=>{if(!confirm('Remove this task from future schedules?'))return;await api('/tasks/'+id,{method:'DELETE'});await loadTasks()};
async function loadGoals(){const d=await api('/goals');goals=d.goals;$('goals').innerHTML=goals.map(g=>`<div class="task"><b>${esc(g.title)}</b><div class="muted">${esc(g.description)} · ${g.duration_days}-day challenge</div></div>`).join('')||'<p class="muted">No goals added yet.</p>'}
$('goalForm').onsubmit=async e=>{e.preventDefault();const b=Object.fromEntries(new FormData(e.target));b.durationDays=Number(b.durationDays);try{await api('/goals',{method:'POST',body:JSON.stringify(b)});e.target.reset();await loadGoals()}catch(x){alert(x.message)}};
async function loadWeekly(){const d=await api('/weekly');$('weekly').innerHTML=d.days.map(x=>`<div class="row task"><span>${esc(x.task_date)}</span><span>${x.approved} approved · ${x.points} points</span></div>`).join('')||'<p class="muted">Weekly activity will appear here after tasks are submitted.</p>'}
init();
</script></body></html>
