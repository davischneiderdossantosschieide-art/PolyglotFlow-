<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PolyglotFlow — Estudo, Redação, Fala & Karaokê</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #273549;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
      --border: #334155;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 1rem 1.25rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem 1.25rem;
      align-items: center;
      justify-content: space-between;
    }

    .brand-area {
      display: flex;
      align-items: center;
      gap: 0.9rem;
      flex-wrap: wrap;
    }

    h1 {
      margin: 0;
      font-size: 1.25rem;
      color: var(--accent);
    }

    .badges {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .badge {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 0.25rem 0.7rem;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .tabs {
      display: flex;
      gap: 0.45rem;
      flex-wrap: wrap;
    }

    button {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.48rem 0.8rem;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      transition: 0.15s ease;
    }

    button:hover { border-color: var(--accent); }
    button.active {
      background: var(--accent);
      color: #082f49;
      border-color: var(--accent);
    }
    button.success {
      background: var(--accent-2);
      color: #052e16;
      border-color: var(--accent-2);
    }
    button.warn {
      background: var(--warn);
      color: #451a03;
      border-color: var(--warn);
    }

    main {
      max-width: 980px;
      margin: 1.5rem auto;
      padding: 0 1rem 3.5rem;
    }

    .panel {
      display: none;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem;
    }

    .panel.active { display: block; }

    .row {
      display: flex;
      gap: 0.65rem;
      flex-wrap: wrap;
      align-items: center;
      margin-bottom: 1rem;
    }

    input, select, textarea {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.52rem 0.72rem;
      font-size: 0.92rem;
      font-family: inherit;
    }

    textarea {
      width: 100%;
      min-height: 85px;
      resize: vertical;
    }

    .flashcard {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      text-align: center;
      margin: 1rem 0;
    }

    .furigana {
      font-size: 0.95rem;
      color: var(--accent);
      min-height: 1.4rem;
    }

    .jp-main {
      font-size: 2.2rem;
      font-weight: 700;
      margin: 0.25rem 0;
    }

    .sub-reading {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .meaning {
      color: var(--text);
      font-size: 1.1rem;
      margin-top: 0.6rem;
      font-weight: 600;
    }

    .lyric-line {
      padding: 0.65rem 0.9rem;
      border-radius: 8px;
      margin-bottom: 0.45rem;
      background: var(--bg);
      border: 1px solid transparent;
      cursor: pointer;
    }

    .lyric-line.active {
      border-color: var(--accent);
      background: #0c2740;
    }

    .status-box {
      background: var(--bg);
      border-left: 4px solid var(--accent);
      padding: 0.75rem 1rem;
      border-radius: 6px;
      margin-top: 0.75rem;
      font-size: 0.94rem;
    }

    .chat-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 0.9rem;
      max-height: 280px;
      overflow-y: auto;
      margin-bottom: 0.85rem;
    }

    .msg {
      padding: 0.55rem 0.75rem;
      border-radius: 8px;
      margin-bottom: 0.5rem;
      background: var(--card-2);
    }

    .msg.user {
      background: #10324a;
      border: 1px solid var(--accent);
    }

    .deck-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.65rem 0.9rem;
      margin-bottom: 0.5rem;
    }

    .muted { color: var(--muted); font-size: 0.88rem; }
    .ok { color: var(--accent-2); font-weight: 600; }
    .err { color: var(--danger); font-weight: 600; }
  </style>
</head>
<body>
  <header>
    <div class="brand-area">
      <h1>PolyglotFlow</h1>
      <div class="badges">
        <span class="badge" id="streak-badge">🔥 0 dias</span>
        <span class="badge" id="xp-badge">⭐ 0 XP</span>
        <span class="badge" id="today-badge">✅ 0 hoje</span>
      </div>
    </div>

    <div class="tabs">
      <button class="tab-btn active" data-tab="srs">SRS</button>
      <button class="tab-btn" data-tab="writing">Redação</button>
      <button class="tab-btn" data-tab="chat">Conversa IA</button>
      <button class="tab-btn" data-tab="karaoke">Karaokê</button>
      <button class="tab-btn" data-tab="decks">Baralhos</button>
    </div>

    <div class="row" style="margin: 0;">
      <label class="muted" for="script-mode">Escrita:</label>
      <select id="script-mode">
        <option value="kanji">Kanji (+ Furigana)</option>
        <option value="hiragana">Hiragana</option>
        <option value="katakana">Katakana</option>
        <option value="romaji">Romaji</option>
      </select>

      <label class="muted" for="ui-lang">Idioma:</label>
      <select id="ui-lang">
        <option value="pt-BR">PT-BR</option>
        <option value="en-US">EN-US</option>
        <option value="es-ES">ES-ES</option>
      </select>
    </div>
  </header>

  <main>
    <!-- 1. REPETIÇÃO ESPAÇADA -->
    <section id="srs" class="panel active">
      <div class="row">
        <label for="srs-deck-select">Baralho:</label>
        <select id="srs-deck-select"></select>
        <span id="srs-counter" class="muted"></span>
        <button id="srs-speak-normal">🔊 Voz Normal</button>
        <button id="srs-speak-slow">🐢 Voz Lenta</button>
      </div>

      <div class="flashcard" id="srs-card-area"></div>
    </section>

    <!-- 2. MODO DE REDAÇÃO -->
    <section id="writing" class="panel">
      <h2>Modo de Redação com Correção Imediata</h2>
      <p class="muted">Traduza ou escreva o termo em japonês (romaji, kana, kanji) ou o significado.</p>

      <div class="flashcard" id="writing-prompt-box"></div>

      <textarea id="writing-input" placeholder="Digite sua resposta aqui..."></textarea>
      <div class="row" style="margin-top: 0.75rem;">
        <button id="check-writing-btn" class="success">Corrigir Agora</button>
        <button id="next-writing-btn">Próxima Frase</button>
      </div>
      <div class="status-box" id="writing-feedback">Aguardando sua resposta...</div>
    </section>

    <!-- 3. PRÁTICA DE CONVERSA -->
    <section id="chat" class="panel">
      <h2>Prática de Fala e Conversa em Japonês</h2>
      <p class="muted">Escreva ou use o microfone para responder à IA em japonês e ouvir a resposta.</p>

      <div class="chat-box" id="chat-log"></div>

      <div class="row">
        <input id="chat-input" type="text" style="flex: 1; min-width: 220px;" placeholder="Ex.: konnichiwa ou こんにちは" />
        <button id="send-chat-btn" class="success">Enviar</button>
        <button id="chat-mic-btn" class="warn">🎤 Falar</button>
        <button id="chat-replay-btn">🔊 Repetir Última</button>
      </div>
    </section>

    <!-- 4. KARAOKÊ E ANÁLISE DE FALA -->
    <section id="karaoke" class="panel">
      <h2>Karaokê Japonês & Análise de Pronúncia</h2>
      <p class="muted">
        Carregue um áudio local (.mp3/.wav/.ogg), use a simulação de tempo ou clique em uma linha para ouvir e cantar.
      </p>

      <div class="row">
        <input id="audio-file" type="file" accept="audio/*" />
        <button id="play-sim-btn">▶ Simular Tempo</button>
        <button id="stop-sim-btn">⏹ Parar</button>
        <button id="lyric-speak-normal">🔊 Ouvir Linha</button>
        <button id="lyric-speak-slow">🐢 Ouvir Lento</button>
        <button id="mic-btn" class="warn">🎤 Avaliar Canto/Fala</button>
      </div>

      <audio id="karaoke-audio" controls style="width: 100%; margin-bottom: 1rem;"></audio>

      <div id="lyrics-container"></div>

      <details style="margin-top: 1rem;">
        <summary style="cursor: pointer; font-weight: 600;">+ Adicionar nova linha de música/treino</summary>
        <div class="row" style="margin-top: 0.75rem;">
          <input id="ly-time" type="number" step="0.5" min="0" placeholder="Seg (ex.: 12)" style="width: 110px;" />
          <input id="ly-kanji" type="text" placeholder="Kanji" />
          <input id="ly-hira" type="text" placeholder="Hiragana" />
          <input id="ly-kata" type="text" placeholder="Katakana" />
          <input id="ly-roma" type="text" placeholder="Romaji" />
          <input id="ly-tr" type="text" placeholder="Tradução" />
          <button id="add-lyric-btn" class="success">Adicionar Linha</button>
        </div>
      </details>

      <div class="status-box" id="speech-feedback">
        <strong>Análise de fala:</strong> Clique em "Avaliar Canto/Fala" e cante ou fale a linha destacada.
      </div>
    </section>

    <!-- 5. BARALHOS PERSONALIZADOS & BACKUP -->
    <section id="decks" class="panel">
      <h2>Criar Novo Baralho</h2>
      <div class="row">
        <input id="new-deck-name" type="text" placeholder="Ex.: Anime & Cotidiano" />
        <button id="create-deck-btn" class="success">Criar Baralho</button>
      </div>

      <hr style="border-color: var(--border); margin: 1.2rem 0;" />

      <h2>Adicionar Cartão ao Baralho</h2>
      <div class="row">
        <select id="card-deck-select"></select>
        <input id="card-kanji" type="text" placeholder="Kanji (ex.: 食べる)" />
        <input id="card-hiragana" type="text" placeholder="Hiragana (ex.: たべる)" />
        <input id="card-katakana" type="text" placeholder="Katakana (opcional)" />
        <input id="card-romaji" type="text" placeholder="Romaji (ex.: taberu)" />
        <input id="card-meaning" type="text" placeholder="Significado (ex.: comer)" />
        <button id="add-card-btn" class="success">Adicionar</button>
      </div>

      <h3>Baralhos Salvos</h3>
      <div id="decks-list"></div>

      <hr style="border-color: var(--border); margin: 1.2rem 0;" />

      <h3>Backup / Exportar / Importar (JSON)</h3>
      <div class="row">
        <button id="export-json-btn">⬇ Exportar JSON</button>
        <input id="import-json-file" type="file" accept="application/json" />
        <button id="reset-data-btn">Resetar Padrão</button>
      </div>
    </section>
  </main>

  <script>
    const STORAGE_KEY = "polyglotflow_full_v2";

    const i18n = {
      "pt-BR": { showAns: "Mostrar Resposta", done: "Tudo revisado por agora!", hint: "Clique em mostrar resposta" },
      "en-US": { showAns: "Show Answer", done: "All caught up for now!", hint: "Click show answer" },
      "es-ES": { showAns: "Mostrar Respuesta", done: "¡Todo al día por ahora!", hint: "Haz clic en mostrar respuesta" }
    };

    const defaultData = {
      streak: 1,
      lastStudyDate: todayKey(),
      studiedToday: 0,
      xp: 0,
      decks: [
        {
          id: "basico-jp",
          name: "Básico do Dia a Dia",
          cards: [
            {
              id: "c1",
              kanji: "おはようございます",
              hiragana: "おはようございます",
              katakana: "オハヨウゴザイマス",
              romaji: "ohayou gozaimasu",
              meaning: "Bom dia (formal)",
              reps: 0,
              interval: 0,
              due: Date.now()
            },
            {
              id: "c2",
              kanji: "ありがとう",
              hiragana: "ありがとう",
              katakana: "アリガトウ",
              romaji: "arigatou",
              meaning: "Obrigado / Obrigada",
              reps: 0,
              interval: 0,
              due: Date.now()
            },
            {
              id: "c3",
              kanji: "水をください",
              hiragana: "みずをください",
              katakana: "ミズヲクダサイ",
              romaji: "mizu o kudasai",
              meaning: "Água, por favor",
              reps: 0,
              interval: 0,
              due: Date.now()
            },
            {
              id: "c4",
              kanji: "コーヒー",
              hiragana: "こーひー",
              katakana: "コーヒー",
              romaji: "koohii",
              meaning: "Café",
              reps: 0,
              interval: 0,
              due: Date.now()
            }
          ]
        }
      ],
      lyrics: [
        { time: 0, kanji: "空を飛ぶ", hiragana: "そらをとぶ", katakana: "ソラヲトブ", romaji: "sora o tobu", pt: "Voar pelo céu" },
        { time: 3, kanji: "歌うよ", hiragana: "うたうよ", katakana: "ウタウヨ", romaji: "utau yo", pt: "Eu vou cantar" },
        { time: 6, kanji: "新しい朝", hiragana: "あたらしいあさ", katakana: "アタラシイアサ", romaji: "atarashii asa", pt: "Uma nova manhã" },
        { time: 9, kanji: "進もう", hiragana: "すすもう", katakana: "ススモウ", romaji: "susumou", pt: "Vamos em frente" }
      ]
    };

    function todayKey() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    }

    function yesterdayKey() {
      const d = new Date(Date.now() - 86400000);
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return structuredClone(defaultData);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(defaultData),
          ...parsed,
          decks: parsed.decks?.length ? parsed.decks : structuredClone(defaultData.decks),
          lyrics: parsed.lyrics?.length ? parsed.lyrics : structuredClone(defaultData.lyrics)
        };
      } catch {
        return structuredClone(defaultData);
      }
    }

    let state = loadState();
    let currentCard = null;
    let showAnswer = false;
    let writingIndex = 0;
    let activeLineIndex = 0;
    let lastBotJp = "こんにちは！今日はどんな練習をしますか？";

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      updateStatsUI();
    }

    function registerStudyAction(xpGain = 10) {
      const today = todayKey();
      if (state.lastStudyDate !== today) {
        state.streak = state.lastStudyDate === yesterdayKey() ? (state.streak || 0) + 1 : 1;
        state.lastStudyDate = today;
        state.studiedToday = 0;
      }
      state.studiedToday = (state.studiedToday || 0) + 1;
      state.xp = (state.xp || 0) + xpGain;
      saveState();
    }

    function updateStatsUI() {
      document.getElementById("streak-badge").textContent = `🔥 ${state.streak || 1} dias`;
      document.getElementById("xp-badge").textContent = `⭐ ${state.xp || 0} XP`;
      document.getElementById("today-badge").textContent = `✅ ${state.studiedToday || 0} hoje`;
    }

    function getScriptMode() {
      return document.getElementById("script-mode").value;
    }

    function getLang() {
      return document.getElementById("ui-lang").value;
    }

    function formatJapanese(item) {
      const mode = getScriptMode();
      if (mode === "hiragana") {
        return { furi: "", main: item.hiragana || item.kanji || item.romaji, sub: item.romaji || "" };
      }
      if (mode === "katakana") {
        return { furi: item.hiragana || "", main: item.katakana || item.hiragana || item.kanji, sub: item.romaji || "" };
      }
      if (mode === "romaji") {
        return { furi: item.hiragana || "", main: item.romaji || item.hiragana || item.kanji, sub: item.kanji || "" };
      }
      const hasFuri = item.hiragana && item.hiragana !== item.kanji;
      return {
        furi: hasFuri ? item.hiragana : "",
        main: item.kanji || item.hiragana || item.romaji,
        sub: item.romaji || ""
      };
    }

    function speakJapanese(text, rate = 1.0) {
      if (!("speechSynthesis" in window) || !text) return;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = "ja-JP";
      utter.rate = rate;
      window.speechSynthesis.speak(utter);
    }

    // Tabs
    document.querySelectorAll(".tab-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach((b) => b.classList.remove("active"));
        document.querySelectorAll(".panel").forEach((p) => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");

        if (btn.dataset.tab === "srs") renderSRS();
        if (btn.dataset.tab === "writing") renderWriting();
        if (btn.dataset.tab === "chat") renderChatInit();
        if (btn.dataset.tab === "karaoke") renderLyrics();
        if (btn.dataset.tab === "decks") renderDecksUI();
      });
    });

    document.getElementById("script-mode").addEventListener("change", () => {
      renderSRSCard();
      renderWriting();
      renderLyrics();
    });

    document.getElementById("ui-lang").addEventListener("change", renderSRSCard);

    // SRS
    function populateDeckSelects() {
      const srsSelect = document.getElementById("srs-deck-select");
      const cardSelect = document.getElementById("card-deck-select");
      const prevSrs = srsSelect.value;
      const prevCard = cardSelect.value;

      const html = state.decks.map((d) => `<option value="${d.id}">${escapeHtml(d.name)}</option>`).join("");
      srsSelect.innerHTML = html;
      cardSelect.innerHTML = html;

      if (state.decks.some((d) => d.id === prevSrs)) srsSelect.value = prevSrs;
      if (state.decks.some((d) => d.id === prevCard)) cardSelect.value = prevCard;
    }

    function renderSRS() {
      populateDeckSelects();
      const deckId = document.getElementById("srs-deck-select").value;
      const deck = state.decks.find((d) => d.id === deckId);
      const due = deck ? deck.cards.filter((c) => (c.due || 0) <= Date.now()) : [];
      document.getElementById("srs-counter").textContent = `Para rever: ${due.length} / ${deck ? deck.cards.length : 0}`;
      currentCard = due[0] || null;
      showAnswer = false;
      renderSRSCard();
    }

    function renderSRSCard() {
      const area = document.getElementById("srs-card-area");
      const t = i18n[getLang()] || i18n["pt-BR"];

      if (!currentCard) {
        area.innerHTML = `<h3>${t.done}</h3><p class="muted">Adicione novos cartões na aba Baralhos ou volte mais tarde.</p>`;
        return;
      }

      const fmt = formatJapanese(currentCard);
      area.innerHTML = `
        <div class="furigana">${escapeHtml(fmt.furi)}</div>
        <div class="jp-main">${escapeHtml(fmt.main)}</div>
        <div class="sub-reading">${escapeHtml(fmt.sub)}</div>
        ${showAnswer ? `<div class="meaning">${escapeHtml(currentCard.meaning)}</div>` : `<div class="muted" style="margin-top: 0.6rem;">${t.hint}</div>`}
        <div class="row" style="justify-content: center; margin-top: 1.2rem;">
          ${
            !showAnswer
              ? `<button id="show-ans-btn" class="active">${t.showAns}</button>`
              : `
                <button class="warn" data-q="again">Difícil (1 min)</button>
                <button class="active" data-q="good">Bom (1 dia)</button>
                <button class="success" data-q="easy">Fácil (4 dias)</button>
              `
          }
        </div>
      `;

      document.getElementById("show-ans-btn")?.addEventListener("click", () => {
        showAnswer = true;
        renderSRSCard();
      });

      area.querySelectorAll("[data-q]").forEach((btn) => {
        btn.addEventListener("click", () => {
          const q = btn.dataset.q;
          const now = Date.now();
          if (q === "again") {
            currentCard.reps = 0;
            currentCard.interval = 1;
            currentCard.due = now + 60000;
          } else if (q === "good") {
            currentCard.reps += 1;
            currentCard.interval = currentCard.reps === 1 ? 1 : currentCard.interval * 2;
            currentCard.due = now + currentCard.interval * 86400000;
          } else {
            currentCard.reps += 1;
            currentCard.interval = Math.max(4, (currentCard.interval || 1) * 3);
            currentCard.due = now + currentCard.interval * 86400000;
          }
          registerStudyAction(15);
          renderSRS();
        });
      });
    }

    document.getElementById("srs-deck-select").addEventListener("change", renderSRS);
    document.getElementById("srs-speak-normal").addEventListener("click", () => {
      if (currentCard) speakJapanese(currentCard.hiragana || currentCard.kanji, 1.0);
    });
    document.getElementById("srs-speak-slow").addEventListener("click", () => {
      if (currentCard) speakJapanese(currentCard.hiragana || currentCard.kanji, 0.65);
    });

    // Redação
    function getAllCards() {
      return state.decks.flatMap((d) => d.cards);
    }

    function renderWriting() {
      const cards = getAllCards();
      const box = document.getElementById("writing-prompt-box");
      if (!cards.length) {
        box.innerHTML = `<p class="muted">Sem cartões cadastrados.</p>`;
        return;
      }
      const card = cards[writingIndex % cards.length];
      box.innerHTML = `
        <div class="muted">Escreva o japonês (kanji, kana ou romaji) para:</div>
        <div class="meaning" style="font-size: 1.5rem;">${escapeHtml(card.meaning)}</div>
      `;
    }

    document.getElementById("check-writing-btn").addEventListener("click", () => {
      const cards = getAllCards();
      if (!cards.length) return;
      const card = cards[writingIndex % cards.length];
      const ans = document.getElementById("writing-input").value.trim().toLowerCase();
      const fb = document.getElementById("writing-feedback");

      if (!ans) {
        fb.innerHTML = `<span class="err">Digite algo antes de corrigir.</span>`;
        return;
      }

      const accepted = [card.kanji, card.hiragana, card.katakana, card.romaji]
        .filter(Boolean)
        .map((s) => s.toLowerCase());

      const hit = accepted.some((a) => a === ans || a.includes(ans) || ans.includes(a));
      if (hit) {
        registerStudyAction(20);
        fb.innerHTML = `<span class="ok">Correto!</span> ${escapeHtml(card.kanji)} (${escapeHtml(card.hiragana)} / ${escapeHtml(card.romaji)}) — +20 XP`;
      } else {
        fb.innerHTML = `<span class="err">Quase!</span> Esperado: <strong>${escapeHtml(card.kanji)}</strong> (${escapeHtml(card.hiragana)} · ${escapeHtml(card.romaji)})`;
      }
    });

    document.getElementById("next-writing-btn").addEventListener("click", () => {
      writingIndex += 1;
      document.getElementById("writing-input").value = "";
      document.getElementById("writing-feedback").textContent = "Aguardando sua resposta...";
      renderWriting();
    });

    // Conversa IA
    let chatInitialized = false;
    function renderChatInit() {
      if (chatInitialized) return;
      chatInitialized = true;
      appendChatMsg("bot", lastBotJp, "Olá! Como você está hoje?");
    }

    function appendChatMsg(sender, jp, sub) {
      const log = document.getElementById("chat-log");
      const div = document.createElement("div");
      div.className = `msg ${sender === "user" ? "user" : ""}`;
      div.innerHTML = `<strong>${sender === "user" ? "Você" : "Sensei IA"}:</strong> ${escapeHtml(jp)}${sub ? `<div class="muted">${escapeHtml(sub)}</div>` : ""}`;
      log.appendChild(div);
      log.scrollTop = log.scrollHeight;
    }

    function replyConversation(userText) {
      appendChatMsg("user", userText, "");
      const low = userText.toLowerCase();
      let replyJp = "なるほど！もう一度言ってください。(Naruhodo! Mou ichido itte kudasai.)";
      let replyPt = "Entendi! Pode dizer mais uma vez?";

      if (low.includes("ohayou") || userText.includes("おはよう")) {
        replyJp = "おはようございます！今日も一緒に練習しましょう。(Ohayou gozaimasu! Kyou mo issho ni renshuu shimashou.)";
        replyPt = "Bom dia! Vamos treinar juntos hoje também.";
      } else if (low.includes("konnichiwa") || userText.includes("こんにちは")) {
        replyJp = "こんにちは！お元気ですか？(Konnichiwa! Ogenki desu ka?)";
        replyPt = "Olá! Tudo bem com você?";
      } else if (low.includes("arigatou") || userText.includes("ありがとう")) {
        replyJp = "どういたしまして！よくできました。(Douitashimashite! Yoku dekimashita.)";
        replyPt = "De nada! Você mandou bem.";
      }

      lastBotJp = replyJp.split("(")[0].trim();
      appendChatMsg("bot", replyJp, replyPt);
      speakJapanese(lastBotJp, 1.0);
      registerStudyAction(10);
    }

    document.getElementById("send-chat-btn").addEventListener("click", () => {
      const inp = document.getElementById("chat-input");
      const txt = inp.value.trim();
      if (!txt) return;
      inp.value = "";
      replyConversation(txt);
    });

    document.getElementById("chat-replay-btn").addEventListener("click", () => {
      speakJapanese(lastBotJp, 1.0);
    });

    document.getElementById("chat-mic-btn").addEventListener("click", () => {
      startSpeechRecognition((transcript) => replyConversation(transcript));
    });

    // Karaokê
    const audioEl = document.getElementById("karaoke-audio");
    let simTimer = null;
    let simSec = 0;

    function renderLyrics() {
      const cont = document.getElementById("lyrics-container");
      cont.innerHTML = state.lyrics
        .map((line, idx) => {
          const fmt = formatJapanese(line);
          return `
            <div id="ly-${idx}" class="lyric-line ${idx === activeLineIndex ? "active" : ""}" onclick="selectLyric(${idx})">
              <span class="muted">[${line.time}s]</span>
              ${fmt.furi ? `<span class="muted">(${escapeHtml(fmt.furi)})</span>` : ""}
              <strong style="font-size: 1.18rem;">${escapeHtml(fmt.main)}</strong>
              <span class="muted">— ${escapeHtml(line.pt)}</span>
            </div>
          `;
        })
        .join("");
    }

    window.selectLyric = function (idx) {
      activeLineIndex = idx;
      state.lyrics.forEach((_, i) => {
        document.getElementById(`ly-${i}`)?.classList.toggle("active", i === idx);
      });
      const line = state.lyrics[idx];
      if (line) speakJapanese(line.hiragana || line.kanji, 1.0);
    };

    function highlightBySec(sec) {
      let idx = 0;
      for (let i = 0; i < state.lyrics.length; i++) {
        if (sec >= state.lyrics[i].time) idx = i;
      }
      activeLineIndex = idx;
      state.lyrics.forEach((_, i) => {
        document.getElementById(`ly-${i}`)?.classList.toggle("active", i === idx);
      });
    }

    document.getElementById("audio-file").addEventListener("change", (e) => {
      const f = e.target.files[0];
      if (f) audioEl.src = URL.createObjectURL(f);
    });

    audioEl.addEventListener("timeupdate", () => highlightBySec(audioEl.currentTime));

    document.getElementById("play-sim-btn").addEventListener("click", () => {
      clearInterval(simTimer);
      simSec = 0;
      highlightBySec(0);
      simTimer = setInterval(() => {
        simSec += 0.5;
        highlightBySec(simSec);
        if (simSec > 14) clearInterval(simTimer);
      }, 500);
    });

    document.getElementById("stop-sim-btn").addEventListener("click", () => {
      clearInterval(simTimer);
      audioEl.pause();
    });

    document.getElementById("lyric-speak-normal").addEventListener("click", () => {
      const l = state.lyrics[activeLineIndex];
      if (l) speakJapanese(l.hiragana || l.kanji, 1.0);
    });

    document.getElementById("lyric-speak-slow").addEventListener("click", () => {
      const l = state.lyrics[activeLineIndex];
      if (l) speakJapanese(l.hiragana || l.kanji, 0.65);
    });

    document.getElementById("add-lyric-btn").addEventListener("click", () => {
      const time = parseFloat(document.getElementById("ly-time").value) || 0;
      const kanji = document.getElementById("ly-kanji").value.trim();
      const hiragana = document.getElementById("ly-hira").value.trim();
      const katakana = document.getElementById("ly-kata").value.trim();
      const romaji = document.getElementById("ly-roma").value.trim();
      const pt = document.getElementById("ly-tr").value.trim() || "Linha personalizada";

      if (!kanji && !hiragana && !romaji) return;
      state.lyrics.push({
        time,
        kanji: kanji || hiragana || romaji,
        hiragana: hiragana || kanji || romaji,
        katakana,
        romaji,
        pt
      });
      state.lyrics.sort((a, b) => a.time - b.time);
      ["ly-time", "ly-kanji", "ly-hira", "ly-kata", "ly-roma", "ly-tr"].forEach((id) => {
        document.getElementById(id).value = "";
      });
      saveState();
      renderLyrics();
    });

    function startSpeechRecognition(onText) {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      const fb = document.getElementById("speech-feedback");
      if (!SR) {
        fb.innerHTML = `<span class="err">Seu navegador não suporta reconhecimento de voz nativo.</span> Use Chrome ou Edge.`;
        return;
      }
      const rec = new SR();
      rec.lang = "ja-JP";
      rec.interimResults = false;
      fb.innerHTML = `<strong>Análise de fala:</strong> Ouvindo em japonês...`;
      rec.onresult = (ev) => {
        const heard = ev.results[0][0].transcript.trim();
        onText(heard);
      };
      rec.onerror = (e) => {
        fb.innerHTML = `<span class="err">Erro no microfone:</span> ${escapeHtml(e.error)}`;
      };
      rec.start();
    }

    document.getElementById("mic-btn").addEventListener("click", () => {
      startSpeechRecognition((heard) => {
        const target = state.lyrics[activeLineIndex];
        const fb = document.getElementById("speech-feedback");
        const ok =
          target &&
          (heard.includes(target.kanji) ||
            heard.includes(target.hiragana) ||
            target.hiragana.includes(heard));
        if (ok) registerStudyAction(25);
        fb.innerHTML = `
          <strong>Você cantou/falou:</strong> "${escapeHtml(heard)}"<br />
          <strong>Alvo:</strong> ${escapeHtml(target?.kanji || "")} (${escapeHtml(target?.hiragana || "")})<br />
          <strong>Feedback:</strong> ${
            ok
              ? `<span class="ok">Mandou bem! Pronúncia alinhada à linha (+25 XP).</span>`
              : `<span style="color: var(--warn);">Quase! Tente ouvir devagar e repetir.</span>`
          }
        `;
      });
    });

    // Baralhos & JSON
    function renderDecksUI() {
      populateDeckSelects();
      const list = document.getElementById("decks-list");
      list.innerHTML = state.decks
        .map(
          (d) => `
          <div class="deck-item">
            <div>
              <strong>${escapeHtml(d.name)}</strong>
              <div class="muted">${d.cards.length} cartão(ões)</div>
            </div>
            ${state.decks.length > 1 ? `<button onclick="removeDeck('${d.id}')">Excluir</button>` : ""}
          </div>
        `
        )
        .join("");
    }

    window.removeDeck = function (id) {
      if (state.decks.length <= 1) return;
      state.decks = state.decks.filter((d) => d.id !== id);
      saveState();
      renderDecksUI();
    };

    document.getElementById("create-deck-btn").addEventListener("click", () => {
      const inp = document.getElementById("new-deck-name");
      const name = inp.value.trim();
      if (!name) return;
      state.decks.push({ id: "deck-" + Date.now(), name, cards: [] });
      inp.value = "";
      saveState();
      renderDecksUI();
    });

    document.getElementById("add-card-btn").addEventListener("click", () => {
      const deckId = document.getElementById("card-deck-select").value;
      const kanji = document.getElementById("card-kanji").value.trim();
      const hiragana = document.getElementById("card-hiragana").value.trim();
      const katakana = document.getElementById("card-katakana").value.trim();
      const romaji = document.getElementById("card-romaji").value.trim();
      const meaning = document.getElementById("card-meaning").value.trim();
      if (!meaning || (!kanji && !hiragana && !romaji)) return;
      const deck = state.decks.find((d) => d.id === deckId);
      if (!deck) return;

      deck.cards.push({
        id: "card-" + Date.now(),
        kanji: kanji || hiragana || romaji,
        hiragana: hiragana || kanji || romaji,
        katakana,
        romaji,
        meaning,
        reps: 0,
        interval: 0,
        due: Date.now()
      });
      ["card-kanji", "card-hiragana", "card-katakana", "card-romaji", "card-meaning"].forEach((id) => {
        document.getElementById(id).value = "";
      });
      saveState();
      renderDecksUI();
    });

    document.getElementById("export-json-btn").addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "polyglotflow-backup.json";
      a.click();
      URL.revokeObjectURL(url);
    });

    document.getElementById("import-json-file").addEventListener("change", async (e) => {
      const file = e.target.files[0];
      if (!file) return;
      try {
        const text = await file.text();
        const parsed = JSON.parse(text);
        if (parsed.decks) {
          state = { ...state, ...parsed };
          saveState();
          renderSRS();
          renderDecksUI();
          renderLyrics();
        }
      } catch {
        alert("Arquivo JSON inválido.");
      }
    });

    document.getElementById("reset-data-btn").addEventListener("click", () => {
      localStorage.removeItem(STORAGE_KEY);
      state = structuredClone(defaultData);
      saveState();
      renderSRS();
      renderDecksUI();
      renderLyrics();
    });

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    updateStatsUI();
    renderSRS();
    renderLyrics();
  </script>
</body>
</html>
