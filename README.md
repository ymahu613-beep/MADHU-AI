#madhuai
<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#090b18"><link rel="manifest" href="manifest.json">
<title>MADHU AI</title>
<style>
:root{--bg:#080b18;--panel:#12182b;--line:#26365d;--blue:#35baff;--red:#ff315b;--txt:#f5f7ff;--muted:#aeb9d4}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 50% 10%,#17264b,#080b18 55%);color:var(--txt);font-family:system-ui,-apple-system,sans-serif}
header{padding:20px 18px 10px;display:flex;align-items:center;justify-content:space-between}h1{margin:0;font-size:25px;letter-spacing:2px}h1 span{color:#ff4268}.sub{color:var(--muted);font-size:12px}
main{max-width:650px;margin:auto;padding:10px 16px 100px}.hero{text-align:center;padding:12px 0 18px}
.avatar{width:170px;height:170px;border-radius:50%;object-fit:cover;border:3px solid #47baff;box-shadow:0 0 22px #1c9cff88,0 0 50px #ff315b44;transition:transform .3s}
.avatar.speaking{animation:pulse 1.2s infinite}
@keyframes pulse{0%,100%{transform:scale(1);box-shadow:0 0 22px #1c9cff88}50%{transform:scale(1.04);box-shadow:0 0 38px #ff315bcc}}
.status{color:#7ee5ad;font-size:12px;margin:10px}.card{background:#11182bdf;border:1px solid var(--line);border-radius:18px;padding:16px;margin:12px 0;box-shadow:0 8px 24px #0005}
h2{font-size:17px;margin:0 0 12px;display:flex;justify-content:space-between;align-items:center}.mic{width:82px;height:82px;border-radius:50%;border:0;color:white;font-size:30px;background:linear-gradient(140deg,#168dff,#743bff 60%,#ff315b);box-shadow:0 0 28px #328fff88;cursor:pointer}
.mic:active{transform:scale(.95)}.hint{font-size:12px;color:var(--muted);margin-top:9px}
#heard,#reply{font-size:14px;line-height:1.6;white-space:pre-wrap}.row{display:flex;gap:8px;margin-top:8px}input{width:100%;background:#080e20;border:1px solid #31436e;border-radius:12px;color:white;padding:12px;font:inherit}button.action{border:0;border-radius:12px;background:#176bc1;color:white;padding:11px 14px;font-weight:700;white-space:nowrap;cursor:pointer}
button.stop{background:#c1173b;font-size:12px;padding:6px 10px}
.item{padding:10px;border-bottom:1px solid #273451;display:flex;justify-content:space-between;align-items:center;gap:10px}.item:last-child{border:0}
nav{position:fixed;bottom:0;left:0;right:0;background:#090d1cf2;border-top:1px solid #26365d;display:flex;justify-content:space-around;padding:12px 4px calc(12px + env(safe-area-inset-bottom));font-size:12px;color:#b8c7e8}
nav a{color:inherit;text-decoration:none;text-align:center}.badge{font-size:11px;padding:3px 8px;border-radius:8px;background:#1d2b4d;color:#7ee5ad}
</style></head>
<body>
<header><div><h1>MADHU <span>AI</span></h1><div class="sub">आपकी स्मार्ट हिंदी सहायक</div></div><div id="aiBadge" class="badge">● READY</div></header>
<main>
<section class="hero">
<img class="avatar" id="avatar" src="madhu-avatar.png" alt="MADHU AI avatar">
<div style="font-size:20px;font-weight:700;margin-top:10px">नमस्ते! मैं MADHU हूँ ❤️</div>
<div class="status" id="statusTxt">आपकी आवाज़ सुनने के लिए तैयार</div>
<button class="mic" id="listen" aria-label="बोलें">🎙️</button>
<div class="hint">बोलें: “नोट लिखो...” या “MADHURI FILM 750 के लिए आइडिया दो”</div>
<div class="row" style="margin-top:14px"><input id="chatInput" placeholder="यहाँ लिखकर भी MADHU से पूछें..."><button class="action" id="sendChat">पूछें</button></div>
</section>

<section class="card"><h2>आपने कहा</h2><div id="heard">अभी कोई सवाल नहीं पूछा गया।</div></section>
<section class="card"><h2>MADHU का जवाब <button class="action stop" id="stopSpeak">🔇 चुप</button></h2><div id="reply">नमस्ते! मैं आपकी मदद के लिए तैयार हूँ। नीचे अपनी Gemini API Key जोड़कर मुझसे कोई भी सवाल पूछें।</div></section>

<section class="card" id="notesSec"><h2>📝 नया नोट</h2><div class="row"><input id="noteInput" placeholder="अपना नोट लिखें"><button class="action" id="addNote">सेव</button></div><div id="notes"></div></section>
<section class="card" id="tasksSec"><h2>✅ आज के काम</h2><div class="row"><input id="taskInput" placeholder="नया काम लिखें"><button class="action" id="addTask">जोड़ें</button></div><div id="tasks"></div></section>

<section class="card" id="settingsSec">
<h2>🔑 AI सेटिंग (Gemini API Key)</h2>
<div class="sub" style="margin-bottom:8px">असली AI चालू करने के लिए Google AI Studio (aistudio.google.com) से मुफ़्त Key लेकर यहाँ सेव करें। यह केवल आपके फ़ोन में सुरक्षित रहेगी।</div>
<div class="row"><input type="password" id="apiKeyInput" placeholder="AIzaSy... अपनी Key यहाँ पेस्ट करें"><button class="action" id="saveKey">सेव</button></div>
<div id="keyStatus" class="sub" style="margin-top:8px;color:#7ee5ad"></div>
</section>
</main>
<nav><a href="#">⌂<br>Home</a><a href="#tasksSec">✓<br>Tasks</a><a href="#notesSec">▤<br>Notes</a><a href="#settingsSec">⚙<br>AI Key</a></nav>

<script>
const $=id=>document.getElementById(id);
const load=k=>JSON.parse(localStorage.getItem('madhu_'+k)||'[]');
const save=(k,v)=>localStorage.setItem('madhu_'+k,JSON.stringify(v));

function render(k){
  const el=$(k);el.innerHTML='';
  load(k).forEach((v,i)=>{
    let d=document.createElement('div');d.className='item';
    let s=document.createElement('span');s.textContent=v;
    let b=document.createElement('button');b.className='action';b.textContent='हटाएँ';
    b.onclick=()=>{let a=load(k);a.splice(i,1);save(k,a);render(k)};
    d.append(s,b);el.append(d);
  });
}
function addText(k,text){
  if(!text.trim())return;
  let a=load(k);a.unshift(text.trim());save(k,a);render(k);
}
$('addNote').onclick=()=>{addText('notes',$('noteInput').value);$('noteInput').value=''};
$('addTask').onclick=()=>{addText('tasks',$('taskInput').value);$('taskInput').value=''};
render('notes');render('tasks');

// API Key Management
function updateKeyUI(){
  let k=localStorage.getItem('madhu_gemini_key')||'';
  $('apiKeyInput').value=k;
  $('keyStatus').textContent=k?'✅ AI कनेक्टेड है! अब आप कोई भी सवाल पूछ सकते हैं।':'⚠️ अभी ऑफलाइन मोड चालू है। AI जोड़ने के लिए ऊपर Key डालें।';
  $('aiBadge').textContent=k?'● AI LIVE':'● OFFLINE';
}
$('saveKey').onclick=()=>{
  localStorage.setItem('madhu_gemini_key',$('apiKeyInput').value.trim());
  updateKeyUI();
  speak('आपकी AI सेटिंग सेव हो गई है। अब आप मुझसे कुछ भी पूछ सकते हैं!');
};
updateKeyUI();

// Voice Output
function speak(t){
  $('reply').textContent=t;
  if(!('speechSynthesis'in window))return;
  speechSynthesis.cancel();
  let cleanText=t.replace(/[*#_`]/g,'');
  let u=new SpeechSynthesisUtterance(cleanText);
  u.lang='hi-IN';u.rate=0.96;
  let vs=speechSynthesis.getVoices();
  let v=vs.find(x=>x.lang==='hi-IN'&&/female|woman|lekha|kalpana/i.test(x.name))||vs.find(x=>x.lang==='hi-IN');
  if(v)u.voice=v;
  u.onstart=()=>$('avatar').classList.add('speaking');
  u.onend=()=>$('avatar').classList.remove('speaking');
  speechSynthesis.speak(u);
}
$('stopSpeak').onclick=()=>{if('speechSynthesis'in window)speechSynthesis.cancel();$('avatar').classList.remove('speaking')};

// Smart Processor + Gemini AI
async function answer(t){
  $('heard').textContent=t;
  let s=t.toLowerCase();

  // Direct Voice Commands for Notes & Tasks
  if(s.startsWith('नोट लिखो ')||s.startsWith('नोट बनाओ ')||s.startsWith('नोट सेव करो ')){
    let content=t.replace(/^(नोट लिखो|नोट बनाओ|नोट सेव करो)\s*/i,'');
    addText('notes',content);
    speak('ठीक है, मैंने यह नोट सेव कर दिया है: '+content);
    return;
  }
  if(s.startsWith('काम जोड़ो ')||s.startsWith('टास्क जोड़ो ')||s.startsWith('काम लिखो ')){
    let content=t.replace(/^(काम जोड़ो|टास्क जोड़ो|काम लिखो)\s*/i,'');
    addText('tasks',content);
    speak('मैंने इसे आज के काम में जोड़ दिया है: '+content);
    return;
  }

  let apiKey=localStorage.getItem('madhu_gemini_key');
  if(!apiKey){
    if(s.includes('नमस्ते')||s.includes('हेलो'))speak('नमस्ते! मैं MADHU हूँ। पूरा AI चालू करने के लिए नीचे AI सेटिंग में अपनी Gemini Key जोड़ें।');
    else speak('आपकी बात मैंने सुनी। हर सवाल का स्मार्ट जवाब पाने के लिए कृपया नीचे AI सेटिंग में अपनी Gemini API Key जोड़ें।');
    return;
  }

  $('statusTxt').textContent='MADHU सोच रही है...';
  $('reply').textContent='सोच रही हूँ... ⏳';
  try{
    let res=await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`,{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        contents:[{parts:[{text:`तुम MADHU AI हो, अक्षय कुमार और उनके यूट्यूब चैनल 'MADHURI FILM 750' की एक प्यारी, समझदार और मददगार हिंदी पर्सनल असिस्टेंट हो। जवाब हमेशा सरल, स्वाभाविक और संक्षिप्त हिंदी में दो (अधिकतम 3-4 वाक्य में ताकि सुनने में अच्छा लगे)। यूज़र का सवाल: ${t}`}]}]
      })
    });
    let data=await res.json();
    $('statusTxt').textContent='आपकी आवाज़ सुनने के लिए तैयार';
    if(data.error){
      speak('API Key में कोई समस्या है: '+data.error.message);
      return;
    }
    let aiReply=data.candidates?.[0]?.content?.parts?.[0]?.text || 'माफ़ कीजिए, मैं समझ नहीं पाई।';
    speak(aiReply);
  }catch(err){
    $('statusTxt').textContent='आपकी आवाज़ सुनने के लिए तैयार';
    speak('इंटरनेट कनेक्शन की जाँच करें, अभी जवाब नहीं मिल पा रहा है।');
  }
}

$('sendChat').onclick=()=>{let v=$('chatInput').value.trim();if(v){$('chatInput').value='';answer(v)}};
$('chatInput').onkeydown=e=>{if(e.key==='Enter')$('sendChat').click()};

// Speech Recognition
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
$('listen').onclick=()=>{
  if(!SR){speak('इस ब्राउज़र में आवाज़ पहचान उपलब्ध नहीं है। Chrome में खोलें।');return}
  let r=new SR();r.lang='hi-IN';r.interimResults=false;r.maxAlternatives=1;
  r.onstart=()=>$('statusTxt').textContent='सुन रही हूँ... बोलिए 🎙️';
  r.onresult=e=>{
    $('statusTxt').textContent='आपकी आवाज़ सुनने के लिए तैयार';
    answer(e.results[0][0].transcript);
  };
  r.onerror=()=>{
    $('statusTxt').textContent='आपकी आवाज़ सुनने के लिए तैयार';
    speak('आवाज़ साफ सुनाई नहीं दी, कृपया दोबारा माइक दबाकर बोलें।');
  };
  r.start();
};

if('serviceWorker'in navigator && location.protocol.startsWith('http'))navigator.serviceWorker.register('sw.js');
</script></body></html>
