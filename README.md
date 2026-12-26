<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>कैलकुलेटर</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" href="icon-192.png">
<meta name="theme-color" content="#0f6e78">
<style>
  :root { color-scheme: light; --bg:#e8eef0; --key:#fff; --text:#14262e; --op:#0f6e78; }
  @media (prefers-color-scheme: dark) {
    :root { color-scheme: dark; --bg:#101c22; --key:#1e313a; --text:#eef6f7; --op:#127f8a; }
  }
  body { margin:0; min-height:100vh; display:grid; place-items:center;
         background:var(--bg); color:var(--text); font-family:system-ui, sans-serif; }
  main { width:min(92vw, 340px); }
  #screen { font-size:2.6rem; text-align:right; padding:20px 8px;
            min-height:1.3em; overflow-x:auto; white-space:nowrap; }
  #keys { display:grid; grid-template-columns:repeat(4, 1fr); gap:10px; }
  button { font-size:1.5rem; padding:18px 0; border:0; border-radius:14px;
           background:var(--key); color:var(--text); }
  button.op { background:var(--op); color:#fff; }
  button.wide { grid-column:span 2; }
  #logo { display:block; width:40px; height:40px; margin:8px auto 0; border-radius:14px; object-fit:cover; }
  #ad img { display:block; width:100%; aspect-ratio:4/1; object-fit:cover; margin-top:28px; border-radius:12px; }
  #pay { text-align:center; }
  #pay h2 { margin:4px 0 0; font-size:1rem; }
  #pay h3 { margin:0; font-size:.9rem; font-weight:400; }
  #pay img { width:130px; border-radius:8px; margin-top:8px; }
</style>
</head>
<body>
<main>
  <!-- आपका पेमेंट QR : qr.png -->
  <div id="pay">
    <img id="qr" src="qr.png" alt="UPI पेमेंट QR">
    <label style="display:block;text-decoration:underline">फ़ोटो बदलें
      <input id="pick" type="file" accept="image/*" hidden>
    </label>
    <h2>Please Pay First</h2>
    <h3>आयुष गुप्ता</h3>
  </div>
  <!-- आपका लोगो: logo.png -->
  <img id="logo" src="logo.png" alt="लोगो" onerror="this.remove()">
  <div id="screen">0</div>
  <div id="keys">
    <button class="wide">C</button><button>⌫</button><button class="op">÷</button>
    <button>7</button><button>8</button><button>9</button><button class="op">×</button>
    <button>4</button><button>5</button><button>6</button><button class="op">−</button>
    <button>1</button><button>2</button><button>3</button><button class="op">+</button>
    <button class="wide">0</button><button>.</button><button class="op">=</button>
  </div>
  <!-- आपका ऐड: फ़ोटो = ad.png, लिंक = href -->
  <a id="ad" href="https://example.com" target="_blank" rel="noopener">
    <img src="ad.png" alt="विज्ञापन" onerror="this.parentElement.remove()">
  </a>
</main>
<!-- AdSense की मंज़ूरी के बाद ऐड का कोड यहाँ डालें -->

<script>
  const screen = document.getElementById('screen');
  let text = '';      // स्क्रीन पर लिखा हिसाब
  let done = false;   // क्या अभी-अभी जवाब आया है?

  function calculate(exp) {
    const js = exp.replace(/×/g, '*').replace(/÷/g, '/').replace(/−/g, '-');
    try {
      const result = Function('return ' + js)();
      if (!Number.isFinite(result)) return 'गलती';
      return String(parseFloat(result.toPrecision(12)));
    } catch {
      return 'गलती';
    }
  }

  function press(key) {
    const isOp = '+−×÷'.includes(key);
    if (text === 'गलती') text = '';

    if (key === 'C') text = '';
    else if (key === '⌫') text = text.slice(0, -1);
    else if (key === '=') {
      if (text) text = calculate(text.replace(/[+−×÷]$/, '')).replace('-', '−');
    }
    else if (isOp) {
      if (text) text = text.replace(/[+−×÷]$/, '') + key;
      else if (key === '−') text = key;
    }
    else {
      if (done) text = '';
      const lastNumber = text.split(/[+−×÷]/).pop();
      if (key === '.' && lastNumber.includes('.')) return;
      if (lastNumber === '0' && key !== '.') text = text.slice(0, -1);
      text += (key === '.' && lastNumber === '') ? '0.' : key;
    }

    done = (key === '=');
    screen.textContent = text || '0';
  }

  document.getElementById('keys').addEventListener('click', e => {
    if (e.target.tagName === 'BUTTON') press(e.target.textContent);
  });
</script>
<script>
  if ('serviceWorker' in navigator) navigator.serviceWorker.register('sw.js');
</script>
<script>
  // चुनी हुई फ़ोटो सिर्फ़ इसी फ़ोन में सेव होती है
  const qr = document.getElementById('qr');
  try {
    const saved = localStorage.getItem('qr');
    if (saved) qr.src = saved;
  } catch {}

  document.getElementById('pick').addEventListener('change', e => {
    const file = e.target.files[0];
    if (!file) return;
    const img = new Image();
    img.onload = () => {
      const scale = Math.min(1, 800 / Math.max(img.width, img.height));
      const c = document.createElement('canvas');
      c.width = img.width * scale;
      c.height = img.height * scale;
      c.getContext('2d').drawImage(img, 0, 0, c.width, c.height);
      qr.src = c.toDataURL('image/jpeg', 0.9);
      URL.revokeObjectURL(img.src);
      try { localStorage.setItem('qr', qr.src); }
      catch { alert('फ़ोटो सेव नहीं हो पाई'); }
    };
    img.src = URL.createObjectURL(file);
  });
</script>
</body>
</html>

