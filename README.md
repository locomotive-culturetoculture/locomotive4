<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>秋の余白 — 佐々木 あや</title>
  <style>
    :root {
      --bg: #0b0818;
      --fg: #f0eaff;
      --border: #2b2545;
      --muted: #a7a2b7;
      --purple: #a855f7;
      --blue: #4275ff;
      --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background-color: var(--bg);
      background-image:
        radial-gradient(60% 45% at 50% 0%, rgba(168, 85, 247, 0.16), transparent 70%),
        linear-gradient(to right, rgba(43, 37, 69, 0.25) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(43, 37, 69, 0.25) 1px, transparent 1px);
      background-size: auto, 96px 96px, 96px 96px;
      color: var(--fg);
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif;
    }

    main {
      max-width: 1200px;
      margin: 0 auto;
      padding: 40px 20px 80px;
    }

    .back, .eyebrow, dt, .pager span {
      font-family: var(--mono);
      font-size: 11px;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--muted);
      text-decoration: none;
    }

    .back:hover, .pager a:hover strong { color: var(--purple); }
    .eyebrow { color: var(--purple); }

    .stage {
      margin-top: 28px;
      display: flex;
      justify-content: center;
      padding: 20px;
      border: 1px solid var(--border);
      background: rgba(17, 12, 34, 0.6);
      box-shadow: 0 0 40px -20px rgba(168, 85, 247, 0.7);
    }

    .stage img {
      max-width: 100%;
      max-height: 74vh;
      object-fit: contain;
    }

    .info {
      margin-top: 40px;
      padding-top: 32px;
      border-top: 1px solid var(--border);
      display: grid;
      gap: 32px;
    }

    h1 {
      margin-top: 12px;
      font-size: clamp(1.8rem, 4vw, 2.6rem);
      font-weight: 500;
    }

    dl { margin-top: 24px; display: grid; gap: 10px; }

    dl > div {
      display: flex;
      justify-content: space-between;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
      font-size: 13px;
    }

    dd.mono { font-family: var(--mono); }
    dd.accent { color: var(--blue); }

    .body {
      margin-top: 16px;
      font-size: 15px;
      line-height: 1.9;
      color: rgba(240, 234, 255, 0.85);
    }

    .pager {
      margin-top: 56px;
      padding-top: 24px;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
    }

    .pager a { text-decoration: none; color: inherit; }
    .pager .next { text-align: right; margin-left: auto; }
    .pager strong { display: block; margin-top: 6px; font-size: 17px; font-weight: 400; }

    @media (min-width: 768px) {
      main { padding: 56px 48px 100px; }
      .stage { padding: 40px; }
      .info { grid-template-columns: 1fr 1.5fr; gap: 64px; }
    }
  </style>
</head>
<body>
  <main>
    <a class="back" href="#">&larr; index</a>

    <figure class="stage">
      <!-- ▼ ご自身の軽量なJPG画像名（例: art01.jpg）に変えるとさらに爆速になります -->
      <img
        src="art01.jpg"
        alt="黄土色と生成りが厚く重なる抽象的なアクリル画"
        decoding="async"
      />
    </figure>

    <section class="info">
      <div>
        <p class="eyebrow">// 2025</p>
        <h1>秋の余白</h1>
        <dl>
          <div><dt>素材</dt><dd>アクリル・キャンバス</dd></div>
          <div><dt>サイズ</dt><dd class="mono">530 &times; 720 mm</dd></div>
          <div><dt>制作年</dt><dd class="mono accent">2025</dd></div>
        </dl>
      </div>

      <div>
        <p class="eyebrow">// description</p>
        <p class="body">
          秋の終わりに、窓から差し込む光だけを頼りに描いた一枚。塗り重ねた面と削り落とした面が交互に現れ、時間の堆積そのものを画面に残しています。
        </p>
      </div>
    </section>

    <nav class="pager">
      <a class="next" href="#">
        <span>次の作品 &rarr;</span>
        <strong>ほどける</strong>
      </a>
    </nav>
  </main>
</body>
</html>
