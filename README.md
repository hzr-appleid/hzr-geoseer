<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>hzr-geoseer — دۆتنا جهێ وێنەی</title>
  <style>
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: #0b1118;
      color: #eef4fa;
      padding: 20px;
    }
    .box {
      max-width: 680px;
      margin: 0 auto;
      background: #121c27;
      border: 1px solid #233547;
      border-radius: 16px;
      padding: 20px;
    }
    h1 { margin: 0 0 8px; font-size: 22px; }
    p { color: #9db2c7; margin: 0 0 16px; font-size: 14px; }
    label { display: block; font-size: 13px; margin: 12px 0 6px; color: #cfe0f0; }
    input[type="password"], input[type="file"], textarea {
      width: 100%;
      box-sizing: border-box;
      background: #0c141d;
      color: #fff;
      border: 1px solid #2b4157;
      border-radius: 10px;
      padding: 10px;
      font-size: 14px;
    }
    button {
      margin-top: 14px;
      width: 100%;
      padding: 12px;
      border: 0;
      border-radius: 10px;
      background: #1ea7fd;
      color: #061018;
      font-weight: 700;
      font-size: 15px;
      cursor: pointer;
    }
    img {
      max-width: 100%;
      border-radius: 12px;
      margin-top: 12px;
      display: none;
    }
    .result {
      margin-top: 16px;
      background: #0c141d;
      border: 1px solid #233547;
      border-radius: 12px;
      padding: 14px;
      white-space: pre-wrap;
      font-size: 14px;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <div class="box">
    <h1>hzr-geoseer</h1>
    <p>وێنەیەکێ بار بکە دا ب زیرەکییا دەستکرد هەوڵ بدەین جهـ و کوئۆردیناتێن نێزیک بدۆزین.</p>

    <label>Gemini API Key (بۆ تاقیکرنێ ل سەر براوزەری)</label>
    <input id="apiKey" type="password" placeholder="AIza..." />

    <label>وێنەی هەلبژێرە</label>
    <input id="fileInput" type="file" accept="image/*" />
    <img id="preview" alt="Preview" />

    <label>پێزانینێن زێدەتر (Context - ئارەزوومەندانە)</label>
    <textarea id="contextInput" rows="2" placeholder="بۆ نموونە: ل کوردستانێ یان نێزیک دەریایێ..."></textarea>

    <button id="analyzeBtn">بشیکێنە و جهی بدۆزە</button>
    <div id="result" class="result">هێشتا ئەنجام نینە.</div>
  </div>

  <script>
    const fileInput = document.getElementById('fileInput');
    const preview = document.getElementById('preview');
    const resultEl = document.getElementById('result');
    const btn = document.getElementById('analyzeBtn');

    let base64Data = null;
    let mimeType = null;

    fileInput.addEventListener('change', () => {
      const file = fileInput.files[0];
      if (!file) return;
      mimeType = file.type || 'image/jpeg';
      const reader = new FileReader();
      reader.onload = () => {
        preview.src = reader.result;
        preview.style.display = 'block';
        base64Data = reader.result.split(',')[1];
      };
      reader.readAsDataURL(file);
    });

    btn.addEventListener('click', async () => {
      const apiKey = document.getElementById('apiKey').value.trim();
      const context = document.getElementById('contextInput').value.trim();

      if (!apiKey) return alert('هیڤیە Gemini API Key بنڤیسە.');
      if (!base64Data) return alert('هیڤیە وێنەیەکێ هەلبژێرە.');

      resultEl.textContent = 'خەریکە شیکرنێ دکەت...';

      const prompt = `Analyze this image for geolocation. Give:
1. Best estimated country, region/city, and landmark (if any).
2. Approximate latitude and longitude.
3. Visual clues you used.
4. Confidence level and brief disclaimer that AI geolocation can be wrong.
Extra context: ${context || 'none'}
Respond in Kurmanji/Badini Kurdish.`;

      try {
        const res = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`,
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{
                parts: [
                  { text: prompt },
                  { inline_data: { mime_type: mimeType, data: base64Data } }
                ]
              }]
            })
          }
        );
        const data = await res.json();
        if (!res.ok) {
          resultEl.textContent = 'خەلەتی: ' + (data.error?.message || res.status);
          return;
        }
        const text = data.candidates?.[0]?.content?.parts?.map(p => p.text).join('\n') || 'بەرسڤ نەهات.';
        resultEl.textContent = text;
      } catch (err) {
        resultEl.textContent = 'خەلەتی د پەیوەندیێ دا: ' + err.message;
      }
    });
  </script>
</body>
</html>
<!doctype html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>hzr-geoseer — دۆزینا جهێ وێنەی</title>
  <style>
    :root{
      --bg:#060c14; --panel:#0b1929; --border:rgba(120,210,255,.22);
      --text:#eef6ff; --muted:#95b3cf; --accent:#18d2c0; --accent2:#1b76c8;
    }
    *{box-sizing:border-box}
    body{
      margin:0; min-height:100vh; color:var(--text);
      font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;
      background:
        radial-gradient(900px 450px at 50% -10%, rgba(27,118,200,.35), transparent 65%),
        radial-gradient(600px 350px at 50% 55%, rgba(24,210,192,.14), transparent 70%),
        var(--bg);
      display:flex; justify-content:center; padding:24px 16px 48px;
    }
    .wrap{width:100%; max-width:640px}
    .top{
      display:flex; align-items:center; justify-content:space-between;
      gap:12px; padding:10px 14px; border-radius:999px;
      background:rgba(11,25,41,.85); border:1px solid var(--border);
      margin:0 auto 28px; width:fit-content;
    }
    .brand{display:flex; align-items:center; gap:10px; font-weight:700}
    .eye{
      width:28px; height:28px; border-radius:50%;
      background:conic-gradient(from 120deg, var(--accent), var(--accent2), #0b1929);
      display:grid; place-items:center;
    }
    .eye::after{content:""; width:10px; height:10px; border-radius:50%; background:var(--bg)}
    .pill{
      font-size:12px; color:var(--muted); padding:6px 12px;
      border-radius:999px; border:1px solid var(--border); background:rgba(255,255,255,.03);
    }
    h1{
      margin:0 0 10px; text-align:center; font-size:clamp(28px,6vw,44px);
      line-height:1.15; letter-spacing:-.5px;
    }
    h1 span{color:var(--accent)}
    .sub{
      margin:0 auto 26px; max-width:500px; text-align:center;
      color:var(--muted); font-size:15px; line-height:1.6;
    }
    .drop{
      border:2px dashed rgba(45,196,214,.55); border-radius:20px;
      background:linear-gradient(180deg, rgba(16,66,104,.55), rgba(9,26,44,.75));
      padding:30px 18px; text-align:center; cursor:pointer;
      transition:.2s transform,.2s border-color;
    }
    .drop.drag{transform:scale(1.01); border-color:var(--accent)}
    .drop input{display:none}
    .up-icon{font-size:32px; margin-bottom:8px}
    .drop strong{display:block; font-size:17px; margin-bottom:6px}
    .hint{font-size:12.5px; color:var(--muted)}
    .preview{
      margin-top:14px; display:none; gap:12px; align-items:center;
      justify-content:center; flex-wrap:wrap;
    }
    .preview img,.preview video{
      max-height:180px; border-radius:12px; border:1px solid var(--border);
    }
    .bar{
      margin-top:14px; display:flex; gap:10px; align-items:center;
      background:rgba(11,25,41,.9); border:1px solid var(--border);
      border-radius:16px; padding:8px 10px;
    }
    .bar input{
      flex:1; min-width:0; background:transparent; border:0; outline:0;
      color:var(--text); font-size:14px; padding:6px 8px;
    }
    select,button{
      border-radius:12px; border:1px solid var(--border);
      background:#0e2238; color:var(--text); padding:10px 12px;
      font-size:13px; cursor:pointer;
    }
    button.go{
      background:linear-gradient(135deg, var(--accent), var(--accent2));
      border:0; color:#041018; font-weight:700;
    }
    .result{
      margin-top:16px; padding:16px; border-radius:16px;
      background:rgba(11,25,41,.85); border:1px solid var(--border);
      font-size:14px; line-height:1.7; display:none;
    }
    .result a{color:var(--accent); text-decoration:none; font-weight:600}
    .foot{
      margin-top:22px; text-align:center; font-size:12.5px;
      color:var(--muted); line-height:1.7;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div class="brand"><div class="eye"></div><span>hzr-geoseer</span></div>
      <div class="pill">GitHub Pages</div>
    </div>

    <h1>دۆزینا جهێ وێنەی<br><span>ژ هەر وێنەیەکێ</span></h1>
    <p class="sub">پشکنینا سەرەتایی یا فایلێن وێنە و ڤیدیۆیان ل ناڤ سەفاریێ بێی ناردنا بۆ سێرڤەرێن دەرەکی.</p>

    <label class="drop" id="drop">
      <input type="file" id="fileInput" accept="image/*,video/*" />
      <div class="up-icon">⬆️</div>
      <strong>وێنە یان ڤیدیۆیێ ل ڤێرێ دانێ</strong>
      <div class="hint">یان لێدە بۆ هەلبژارتنێ · 1 فایل · بێی داتایێن هەستیار</div>
      <div class="preview" id="preview"></div>
    </label>

    <div class="bar">
      <input id="ctx" placeholder="زانیاریێن زێدەتر بنڤیسە (نموونە: دهۆک، شەقام...)" />
      <select id="mode">
        <option value="Fast">Fast</option>
        <option value="Agent">Agent</option>
        <option value="Event">Event</option>
      </select>
      <button class="go" id="analyzeBtn">پشکنین</button>
    </div>

    <div class="result" id="result"></div>

    <div class="foot">
      تێبینی: د GitHub Pages دا پشکنینا AI یا ڕاستەقینە پێدڤی ب API/Backendـە؛ ئەڤ پەڕە نۆکە زانیاریێن فایل و مۆدا هەلبژارتی نیشان ددەت.
    </div>
  </div>

  <script>
    const drop = document.getElementById('drop');
    const fileInput = document.getElementById('fileInput');
    const preview = document.getElementById('preview');
    const result = document.getElementById('result');
    const ctx = document.getElementById('ctx');
    const mode = document.getElementById('mode');
    const analyzeBtn = document.getElementById('analyzeBtn');
    let currentFile = null;

    function showFile(file){
      if(!file) return;
      currentFile = file;
      const url = URL.createObjectURL(file);
      preview.style.display = 'flex';
      preview.innerHTML = file.type.startsWith('video/')
        ? `<video src="${url}" controls></video>`
        : `<img src="${url}" alt="preview" />`;
    }

    fileInput.addEventListener('change', e => showFile(e.target.files[0]));
    ['dragenter','dragover'].forEach(ev => drop.addEventListener(ev, e => {
      e.preventDefault(); drop.classList.add('drag');
    }));
    ['dragleave','drop'].forEach(ev => drop.addEventListener(ev, e => {
      e.preventDefault(); drop.classList.remove('drag');
    }));
    drop.addEventListener('drop', e => showFile(e.dataTransfer.files[0]));

    analyzeBtn.addEventListener('click', () => {
      result.style.display = 'block';
      if(!currentFile){
        result.innerHTML = 'هێشتا چ فایل نەهاتینە هەلبژارتن.';
        return;
      }
      const mb = (currentFile.size / (1024*1024)).toFixed(2);
      const query = encodeURIComponent(ctx.value.trim() || currentFile.name);
      result.innerHTML = `
        <div><strong>فایل:</strong> ${currentFile.name} (${mb} MB)</div>
        <div><strong>مۆد:</strong> ${mode.value}</div>
        <div><strong>تێبینی:</strong> ${ctx.value.trim() || 'نینە'}</div>
        <div style="margin-top:8px">
          <a target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=${query}">
            گەڕیان د Google Maps دا ب تێبینیێ →
          </a>
        </div>
      `;
    });
  </script>
</body>
<!doctype html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>hzr-geoseer — دۆزینا جهێ وێنەی</title>
  <style>
    :root{
      --bg:#060c14; --panel:#0b1929; --border:rgba(120,210,255,.22);
      --text:#eef6ff; --muted:#95b3cf; --accent:#18d2c0; --accent2:#1b76c8;
    }
    *{box-sizing:border-box}
    body{
      margin:0; min-height:100vh; color:var(--text);
      font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;
      background:
        radial-gradient(900px 450px at 50% -10%, rgba(27,118,200,.35), transparent 65%),
        radial-gradient(600px 350px at 50% 55%, rgba(24,210,192,.14), transparent 70%),
        var(--bg);
      display:flex; justify-content:center; padding:24px 16px 48px;
    }
    .wrap{width:100%; max-width:640px}
    .top{
      display:flex; align-items:center; justify-content:space-between;
      gap:12px; padding:10px 14px; border-radius:999px;
      background:rgba(11,25,41,.85); border:1px solid var(--border);
      margin:0 auto 28px; width:fit-content;
    }
    .brand{display:flex; align-items:center; gap:10px; font-weight:700}
    .eye{
      width:28px; height:28px; border-radius:50%;
      background:conic-gradient(from 120deg, var(--accent), var(--accent2), #0b1929);
      display:grid; place-items:center;
    }
    .eye::after{content:""; width:10px; height:10px; border-radius:50%; background:var(--bg)}
    .pill{
      font-size:12px; color:var(--muted); padding:6px 12px;
      border-radius:999px; border:1px solid var(--border); background:rgba(255,255,255,.03);
    }
    h1{
      margin:0 0 10px; text-align:center; font-size:clamp(28px,6vw,44px);
      line-height:1.15; letter-spacing:-.5px;
    }
    h1 span{color:var(--accent)}
    .sub{
      margin:0 auto 26px; max-width:500px; text-align:center;
      color:var(--muted); font-size:15px; line-height:1.6;
    }
    .drop{
      border:2px dashed rgba(45,196,214,.55); border-radius:20px;
      background:linear-gradient(180deg, rgba(16,66,104,.55), rgba(9,26,44,.75));
      padding:30px 18px; text-align:center; cursor:pointer;
      transition:.2s transform,.2s border-color;
    }
    .drop.drag{transform:scale(1.01); border-color:var(--accent)}
    .drop input{display:none}
    .up-icon{font-size:32px; margin-bottom:8px}
    .drop strong{display:block; font-size:17px; margin-bottom:6px}
    .hint{font-size:12.5px; color:var(--muted)}
    .preview{
      margin-top:14px; display:none; gap:12px; align-items:center;
      justify-content:center; flex-wrap:wrap;
    }
    .preview img,.preview video{
      max-height:180px; border-radius:12px; border:1px solid var(--border);
    }
    .bar{
      margin-top:14px; display:flex; gap:10px; align-items:center;
      background:rgba(11,25,41,.9); border:1px solid var(--border);
      border-radius:16px; padding:8px 10px;
    }
    .bar input{
      flex:1; min-width:0; background:transparent; border:0; outline:0;
      color:var(--text); font-size:14px; padding:6px 8px;
    }
    select,button{
      border-radius:12px; border:1px solid var(--border);
      background:#0e2238; color:var(--text); padding:10px 12px;
      font-size:13px; cursor:pointer;
    }
    button.go{
      background:linear-gradient(135deg, var(--accent), var(--accent2));
      border:0; color:#041018; font-weight:700;
    }
    .result{
      margin-top:16px; padding:16px; border-radius:16px;
      background:rgba(11,25,41,.85); border:1px solid var(--border);
      font-size:14px; line-height:1.7; display:none;
    }
    .result a{color:var(--accent); text-decoration:none; font-weight:600}
    .foot{
      margin-top:22px; text-align:center; font-size:12.5px;
      color:var(--muted); line-height:1.7;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div class="brand"><div class="eye"></div><span>hzr-geoseer</span></div>
      <div class="pill">GitHub Pages</div>
    </div>

    <h1>دۆزینا جهێ وێنەی<br><span>ژ هەر وێنەیەکێ</span></h1>
    <p class="sub">پشکنینا سەرەتایی یا فایلێن وێنە و ڤیدیۆیان ل ناڤ سەفاریێ بێی ناردنا بۆ سێرڤەرێن دەرەکی.</p>

    <label class="drop" id="drop">
      <input type="file" id="fileInput" accept="image/*,video/*" />
      <div class="up-icon">⬆️</div>
      <strong>وێنە یان ڤیدیۆیێ ل ڤێرێ دانێ</strong>
      <div class="hint">یان لێدە بۆ هەلبژارتنێ · 1 فایل · بێی داتایێن هەستیار</div>
      <div class="preview" id="preview"></div>
    </label>

    <div class="bar">
      <input id="ctx" placeholder="زانیاریێن زێدەتر بنڤیسە (نموونە: دهۆک، شەقام...)" />
      <select id="mode">
        <option value="Fast">Fast</option>
        <option value="Agent">Agent</option>
        <option value="Event">Event</option>
      </select>
      <button class="go" id="analyzeBtn">پشکنین</button>
    </div>

    <div class="result" id="result"></div>

    <div class="foot">
      تێبینی: د GitHub Pages دا پشکنینا AI یا ڕاستەقینە پێدڤی ب API/Backendـە؛ ئەڤ پەڕە نۆکە زانیاریێن فایل و مۆدا هەلبژارتی نیشان ددەت.
    </div>
  </div>

  <script>
    const drop = document.getElementById('drop');
    const fileInput = document.getElementById('fileInput');
    const preview = document.getElementById('preview');
    const result = document.getElementById('result');
    const ctx = document.getElementById('ctx');
    const mode = document.getElementById('mode');
    const analyzeBtn = document.getElementById('analyzeBtn');
    let currentFile = null;

    function showFile(file){
      if(!file) return;
      currentFile = file;
      const url = URL.createObjectURL(file);
      preview.style.display = 'flex';
      preview.innerHTML = file.type.startsWith('video/')
        ? `<video src="${url}" controls></video>`
        : `<img src="${url}" alt="preview" />`;
    }

    fileInput.addEventListener('change', e => showFile(e.target.files[0]));
    ['dragenter','dragover'].forEach(ev => drop.addEventListener(ev, e => {
      e.preventDefault(); drop.classList.add('drag');
    }));
    ['dragleave','drop'].forEach(ev => drop.addEventListener(ev, e => {
      e.preventDefault(); drop.classList.remove('drag');
    }));
    drop.addEventListener('drop', e => showFile(e.dataTransfer.files[0]));

    analyzeBtn.addEventListener('click', () => {
      result.style.display = 'block';
      if(!currentFile){
        result.innerHTML = 'هێشتا چ فایل نەهاتینە هەلبژارتن.';
        return;
      }
      const mb = (currentFile.size / (1024*1024)).toFixed(2);
      const query = encodeURIComponent(ctx.value.trim() || currentFile.name);
      result.innerHTML = `
        <div><strong>فایل:</strong> ${currentFile.name} (${mb} MB)</div>
        <div><strong>مۆد:</strong> ${mode.value}</div>
        <div><strong>تێبینی:</strong> ${ctx.value.trim() || 'نینە'}</div>
        <div style="margin-top:8px">
          <a target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=${query}">
            گەڕیان د Google Maps دا ب تێبینیێ →
          </a>
        </div>
      `;
    });
  </script>
</body>
</html>
