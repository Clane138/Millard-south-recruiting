# Millard-south-recruiting
list
Tap **Copy** on the code block. In GitHub, tap **Add file**, **Create new file**, name it `index.html`, paste, and **Commit changes**. If you already have one, open it, tap the pencil, and replace everything.

```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-status-bar-style" content="black"><meta name="apple-mobile-web-app-title" content="Recruit Texter"><meta name="theme-color" content="#0b0b0c"><title>Recruit Texter</title>
<style>
:root{--g:#eab92d;--c:#17171a;--m:#8e8e93}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0 auto;max-width:480px;background:#0b0b0c;color:#f5f5f7;font:17px -apple-system,system-ui,sans-serif;padding:calc(16px + env(safe-area-inset-top)) 18px calc(96px + env(safe-area-inset-bottom))}
button,input,textarea,.btn{font:inherit;color:inherit;border:0;border-radius:14px;background:var(--c);padding:14px;width:100%}
.btn{display:block;text-align:center;text-decoration:none;margin:10px 0}
.gold{background:var(--g);color:#111;font-weight:600;font-size:19px;padding:18px}
.lists{display:flex;gap:4px;background:var(--c);border-radius:14px;padding:4px;overflow-x:auto}
.lists button{flex:1;white-space:nowrap;background:none;padding:10px;font-size:15px;color:var(--m)}
.lists .on{background:#34343a;color:#fff;font-weight:600}
.bar{height:4px;background:var(--c);border-radius:4px;margin:18px 0 8px}.bar i{display:block;height:100%;background:var(--g);border-radius:4px}
.m{color:var(--m);font-size:14px}.c{text-align:center}h1{font-size:32px;margin:34px 0 6px;letter-spacing:-.5px}
.pill{display:inline-block;font-size:13px;padding:4px 12px;border-radius:20px;background:var(--c);color:var(--g);margin-top:10px;min-height:25px}
.bubble{background:var(--c);border-radius:18px;padding:14px 16px;margin:22px 0 12px;font-size:15px;line-height:1.45}
.row{display:flex;gap:10px;margin:10px 0}.links button{background:none;color:var(--m);font-size:14px;padding:10px 0}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;justify-content:center;background:#111113;border-top:1px solid #222;padding:6px 0 calc(6px + env(safe-area-inset-bottom))}
nav button{max-width:160px;background:none;color:var(--m);font-size:14px}nav .on{color:var(--g);font-weight:600}
.p{display:flex;justify-content:space-between;gap:10px;padding:14px 2px;border-bottom:1px solid #222}
label{display:block;margin:18px 0 6px;color:var(--m);font-size:14px}
</style></head><body><div id="app"></div><nav id="nav"></nav>
<script>
const KEY='rt2';let S={lists:[],cur:0,dnc:[],me:''},view='main',q='',mem=false;
try{S=Object.assign(S,JSON.parse(localStorage.getItem(KEY)||'{}'))}catch(e){mem=true}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){mem=true}};
const SR="Hey [name]! I'm SGT Lane with the Nebraska Army National Guard. Congrats on making it halfway through senior year. As the year comes to an end, what are you thinking about doing after high school?";
const GR="Hey [name]! I'm SGT Lane with the Nebraska Army National Guard. I wanted to check in now that you've been out of high school for a bit. What have you been up to since graduating?";
const def=n=>/class of|college|grad/i.test(n)?GR:SR;
const $=id=>document.getElementById(id),esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const digits=s=>String(s||'').replace(/\D/g,'').replace(/^1(?=\d{10}$)/,'');
const L=()=>S.lists[S.cur];
const fill=(t,n)=>t.replace(/\[name\]/gi,n);
const link=(n,b)=>'sms:+1'+n+'&body='+encodeURIComponent(b);
const fmt=n=>n?n.replace(/(\d{3})(\d{3})(\d{4})/,'($1) $2-$3'):'No number';
const blocked=p=>!!p.n&&S.dnc.includes(p.n);
const status=p=>blocked(p)?'Do not contact':p.sent?'Texted '+p.sent:p.n.length!=10?'No number':'';
function parseCSV(t){const R=[];let r=[],c='',Q=false;for(let i=0;i<t.length;i++){const x=t[i];if(Q){if(x=='"'){if(t[i+1]=='"'){c+='"';i++}else Q=false}else c+=x}else if(x=='"')Q=true;else if(x==','){r.push(c);c=''}else if(x=='\n'){r.push(c);R.push(r);r=[];c=''}else if(x!='\r')c+=x}if(c||r.length){r.push(c);R.push(r)}return R}
async function imp(files){for(const file of files){const t=await file.text();
 if(/\.json$/i.test(file.name)){try{const d=JSON.parse(t);if(d.lists&&confirm('Replace everything with this backup?'))S=d}catch(e){alert('That backup could not be read.')}continue}
 const R=parseCSV(t.replace(/^\uFEFF/,'')),h=(R.shift()||[]).map(s=>s.toLowerCase()),at=k=>h.findIndex(s=>s.includes(k)),f=at('first'),l=at('last'),n=at('phone');
 if(f<0||n<0){alert(file.name+' needs "First Name" and "Phone" columns, saved as CSV.');continue}
 const name=file.name.replace(/\.csv$/i,'');
 S.lists.push({name,msg:def(name),i:0,people:R.filter(r=>r[f]).map(r=>({f:r[f].trim(),l:(r[l]||'').trim(),n:digits(r[n]),sent:''}))});S.cur=S.lists.length-1}
 save();view='main';draw()}
function go(i){L().i=i;save();draw()}
function draw(){S.lists.forEach(l=>{l.msg=l.msg||l.mm||def(l.name)});
 const a=$('app'),l=L(),pick='<label class="btn" style="color:inherit;font-size:17px">Import list<input type="file" id="file" accept=".csv,.json,text/csv,application/json" multiple hidden></label>';
 let h=mem?'<p class="bubble">This browser is not saving. Progress will be lost when you close it.</p>':'';
 $('nav').innerHTML=l?[['main','Text'],['all','People'],['set','Settings']].map(([v,t])=>`<button data-v="${v}" class="${view==v||(v=='main'&&view=='edit')?'on':''}">${t}</button>`).join(''):'';
 $('nav').hidden=!l;$('nav').style.display=l?'flex':'none';
 if(!l){a.innerHTML=h+'<div class="c"><h1>Recruit Texter</h1><p class="m">Import a list to start. It stays on this phone.</p></div>'+pick;return bind()}
 h+='<div class="lists">'+S.lists.map((x,i)=>`<button data-list="${i}" class="${i==S.cur?'on':''}">${esc(x.name)}</button>`).join('')+'</div>';
 const p=l.people[l.i];
 if(view=='main'&&p){const done=l.people.filter(x=>x.sent).length,share=p.n?l.people.filter(x=>x!==p&&x.n==p.n).map(x=>x.f):[],ok=p.n.length==10&&!blocked(p);
  h+=`<div class="bar"><i style="width:${100*done/l.people.length}%"></i></div><div class="row m" style="justify-content:space-between"><span>${l.i+1} of ${l.people.length}</span><span>${done} texted</span></div>
  <div class="c"><h1>${esc(p.f)} ${esc(p.l)}</h1><div class="m">${fmt(p.n)}</div>${status(p)?`<span class="pill">${status(p)}</span>`:''}${share.length?`<div class="m">Same number as ${esc(share.join(', '))}</div>`:''}</div>`;
  if(ok)h+=`<div class="bubble">${esc(fill(l.msg,p.f))}</div><a class="btn gold" id="send" href="${esc(link(p.n,fill(l.msg,p.f)))}">${p.sent?'Text again':'Text '+esc(p.f)}</a>`;
  h+=`<div class="row"><button id="back">Back</button><button id="next">Next</button></div>
  <div class="row links">${p.sent?'<button id="undo">Undo texted</button>':''}<button id="skip">Next not texted</button><button id="edit">Edit</button><button id="dnc">${blocked(p)?'Allow contact':'Do not contact'}</button></div>`}
 else if(view=='edit'&&p){h+=`<label>First name</label><input id="ef" value="${esc(p.f)}"><label>Last name</label><input id="el" value="${esc(p.l)}"><label>Phone</label><input id="en" inputmode="tel" value="${p.n}"><button class="btn gold" id="ok">Save</button><button class="btn" id="rm">Remove from list</button>`}
 else if(view=='all'){h+=`<input id="q" style="margin-top:14px" placeholder="Search name or number" value="${esc(q)}"><div id="res"></div><button class="btn" id="add">Add a person</button>`}
 else if(view=='set'){h+=`<label>List name</label><input id="ln" value="${esc(l.name)}"><label>Message ([name] fills in their first name)</label><textarea id="msg" rows="6">${esc(l.msg)}</textarea>
  <label>Your number, for a test text</label><input id="me" inputmode="tel" value="${esc(S.me)}"><a class="btn" id="test">Send test text</a>${pick}<button class="btn" id="bk">Save backup</button><button class="btn" id="del" style="color:#ff6b60">Delete this list</button>`}
 else h+='<p class="c m">This list is empty.</p><button class="btn" id="add">Add a person</button>';
 a.innerHTML=h;bind()}
function results(){const l=L(),s=q.toLowerCase();$('res').innerHTML=l.people.map((p,i)=>[p,i]).filter(([p])=>(p.f+' '+p.l+' '+p.n).toLowerCase().includes(s)).map(([p,i])=>`<div class="p" data-i="${i}"><span>${esc(p.f)} ${esc(p.l)}</span><span class="m">${status(p)||fmt(p.n)}</span></div>`).join('');
 document.querySelectorAll('[data-i]').forEach(e=>e.onclick=()=>{view='main';go(+e.dataset.i)})}
function bind(){const l=L(),p=l&&l.people[l.i],on=(id,fn,ev='onclick')=>{if($(id))$(id)[ev]=fn};
 document.querySelectorAll('[data-list]').forEach(b=>b.onclick=()=>{S.cur=+b.dataset.list;view='main';q='';save();draw()});
 document.querySelectorAll('[data-v]').forEach(b=>b.onclick=()=>{view=b.dataset.v;draw()});
 on('file',e=>imp([...e.target.files]),'onchange');
 on('send',()=>{p.sent=new Date().toLocaleDateString('en-US',{month:'numeric',day:'numeric'});save();setTimeout(draw,600)});
 on('next',()=>go(Math.min(l.people.length-1,l.i+1)));on('back',()=>go(Math.max(0,l.i-1)));
 on('skip',()=>{const n=l.people.length;for(let k=1;k<n;k++){const j=(l.i+k)%n,x=l.people[j];if(x.n.length==10&&!x.sent&&!blocked(x))return go(j)}alert('No one left to text on this list.')});
 on('undo',()=>{p.sent='';save();draw()});on('edit',()=>{view='edit';draw()});
 on('dnc',()=>{if(!p.n)return alert('No number to block.');S.dnc=blocked(p)?S.dnc.filter(n=>n!=p.n):[...S.dnc,p.n];save();draw()});
 on('ok',()=>{const was=blocked(p);p.f=$('ef').value.trim()||p.f;p.l=$('el').value.trim();p.n=digits($('en').value);if(was&&p.n&&!S.dnc.includes(p.n))S.dnc.push(p.n);view='main';save();draw()});
 on('rm',()=>{if(confirm('Remove '+p.f+'?')){l.people.splice(l.i,1);view='main';go(Math.max(0,Math.min(l.i,l.people.length-1)))}});
 on('add',()=>{l.people.push({f:'New',l:'Person',n:'',sent:''});view='edit';go(l.people.length-1)});
 if($('res')){results();on('q',e=>{q=e.target.value;results()},'oninput')}
 on('ln',e=>{l.name=e.target.value||l.name;save();draw()},'onchange');on('msg',e=>{l.msg=e.target.value;save();t()},'oninput');
 const t=()=>{if(!$('test'))return;if(S.me.length==10)$('test').href=link(S.me,fill(l.msg,'Caden'));else $('test').removeAttribute('href')};t();
 on('me',e=>{S.me=digits(e.target.value);save();t()},'oninput');
 on('bk',async()=>{const f=new File([JSON.stringify(S)],'recruit-backup.json',{type:'application/json'});try{if(navigator.canShare&&navigator.canShare({files:[f]}))return await navigator.share({files:[f]})}catch(e){return}const x=document.createElement('a');x.href=URL.createObjectURL(f);x.download=f.name;x.click()});
 on('del',()=>{if(confirm('Delete "'+l.name+'" and its progress?')){S.lists.splice(S.cur,1);S.cur=0;view='main';save();draw()}})}
draw();
</script></body></html>
```