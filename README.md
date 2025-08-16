<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Minecraft Server Address</title>
  <style>
    :root { --bg:#0b0b0f; --fg:#e8f5e9; --muted:#9aa7b0; --accent:#00e676; }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; display:flex; align-items:center; justify-content:center;
      background: radial-gradient(1200px 800px at 50% -10%, #182027 0%, var(--bg) 60%);
      color:var(--fg); font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      padding:24px;
    }
    .card{
      width:min(720px, 100%); background:rgba(255,255,255,0.02);
      border:1px solid rgba(255,255,255,0.08); border-radius:20px; padding:28px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.03);
      backdrop-filter: blur(6px);
    }
    h1{margin:0 0 8px; font-size:16px; font-weight:600; color:var(--muted); letter-spacing:.04em}
    .addr{
      word-break: break-all; font-size:clamp(22px, 6vw, 44px); line-height:1.1;
      margin:2px 0 14px; font-weight:800; letter-spacing:.02em;
      text-shadow: 0 0 10px rgba(0,230,118,.25);
    }
    .row{display:flex; gap:12px; flex-wrap:wrap; align-items:center}
    .badge{
      border:1px solid rgba(255,255,255,0.12); color:var(--fg); padding:6px 10px;
      border-radius:999px; font-size:14px; background:rgba(255,255,255,0.03)
    }
    .copy{
      margin-left:auto; padding:10px 14px; border-radius:12px; border:1px solid rgba(255,255,255,0.16);
      background:linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0.02));
      color:var(--fg); font-weight:700; cursor:pointer;
      transition: transform .04s ease, border-color .2s ease;
    }
    .copy:active{ transform: scale(.98) }
    .hint{margin-top:14px; color:var(--muted); font-size:12px; letter-spacing:.02em}
    footer{margin-top:18px; font-size:12px; color:var(--muted)}
    code{color:#b2fab4}
  </style>
</head>
<body>
  <main class="card">
    <h1>Minecraft サーバーアドレス</h1>

    <!-- ▼ ここを書き換えればOK ▼ -->
    <div id="address" class="addr">222.229.242.19:25565</div>
    <div class="row">
      <span class="badge">Java Edition</span>
      <span class="badge">1.12.2</span>
      <!-- Bedrockも出したい場合は↓の行を残して編集 -->
      <!-- <span class="badge">Bedrock Edition</span><span class="badge">v1.21.x</span> -->
      <button id="copyBtn" class="copy" aria-label="コピー">コピー</button>
    </div>
    <div class="hint">テキストをクリックしてもコピーできます。</div>

    
    </footer>
  </main>

  <script>
    const addrEl = document.getElementById('address');
    const copyBtn = document.getElementById('copyBtn');
    async function copyAddress() {
      const text = addrEl.textContent.trim();
      try {
        await navigator.clipboard.writeText(text);
        const old = copyBtn.textContent;
        copyBtn.textContent = 'コピーしました';
        setTimeout(()=> copyBtn.textContent = old, 1400);
      } catch {
        // クリップボードが使えない環境向けフォールバック
        const sel = window.getSelection(); const r = document.createRange();
        r.selectNodeContents(addrEl); sel.removeAllRanges(); sel.addRange(r);
        try { document.execCommand('copy'); } catch {}
        sel.removeAllRanges();
      }
    }
    copyBtn.addEventListener('click', copyAddress);
    addrEl.addEventListener('click', copyAddress);
  </script>
</body>
</html>
