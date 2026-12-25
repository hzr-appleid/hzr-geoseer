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