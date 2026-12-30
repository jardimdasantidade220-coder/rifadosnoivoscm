# <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rifa dos Noivos — Camila &amp; Michel</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;600;700&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Montserrat:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --navy-deep: #0b1930;
      --navy: #122645;
      --navy-light: #1b3661;
      --gold: #c9a24b;
      --gold-light: #e6c97a;
      --gold-dark: #9e7b2f;
      --ivory: #faf8f3;
      --white: #ffffff;
      --text-muted: #5a6475;
      --unavailable-bg: #e9ecf0;
      --unavailable-text: #8c96a6;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Montserrat', sans-serif;
      background-color: var(--ivory);
      color: var(--navy-deep);
      line-height: 1.6;
      padding-bottom: 130px;
      -webkit-tap-highlight-color: transparent;
    }

    /* Cabeçalho */
    .hero {
      background: linear-gradient(160deg, var(--navy-deep) 0%, var(--navy) 60%, var(--navy-light) 100%);
      color: var(--white);
      text-align: center;
      padding: 48px 20px 44px;
      border-bottom: 4px solid var(--gold);
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 12px;
      border: 1px solid rgba(230, 201, 122, 0.3);
      pointer-events: none;
    }

    .monogram {
      width: 124px;
      height: 124px;
      margin: 0 auto 18px;
      position: relative;
    }

    .title {
      font-family: 'Cinzel', serif;
      font-size: clamp(2rem, 6vw, 3.1rem);
      font-weight: 600;
      letter-spacing: 0.12em;
      color: var(--gold-light);
      text-transform: uppercase;
      margin-bottom: 6px;
    }

    .subtitle {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.6rem, 4.5vw, 2.2rem);
      font-style: italic;
      font-weight: 500;
      color: var(--white);
      letter-spacing: 0.06em;
      margin-bottom: 18px;
    }

    .divider {
      width: 140px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold-light), transparent);
      margin: 0 auto 20px;
    }

    .hero-text {
      max-width: 600px;
      margin: 0 auto;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.15rem, 3.2vw, 1.35rem);
      color: rgba(255, 255, 255, 0.92);
      line-height: 1.55;
    }

    /* Container Principal */
    .container {
      max-width: 960px;
      margin: 0 auto;
      padding: 28px 16px 20px;
    }

    /* Cartões de Informação */
    .info-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      margin-top: -54px;
      position: relative;
      z-index: 2;
      margin-bottom: 30px;
    }

    .info-card {
      background: var(--white);
      border: 1px solid rgba(201, 162, 75, 0.45);
      border-top: 3px solid var(--gold);
      border-radius: 10px;
      padding: 18px 12px;
      text-align: center;
      box-shadow: 0 10px 24px rgba(11, 25, 48, 0.08);
    }

    .info-label {
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--text-muted);
      margin-bottom: 6px;
      font-weight: 600;
    }

    .info-value {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.15rem, 3.4vw, 1.5rem);
      font-weight: 700;
      color: var(--navy);
    }

    /* Instruções e Controles */
    .section-header {
      text-align: center;
      margin-bottom: 20px;
    }

    .section-instruction {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.15rem, 3.2vw, 1.35rem);
      color: var(--navy);
      margin-bottom: 14px;
    }

    .legend-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      gap: 18px;
      font-size: 0.85rem;
      color: var(--navy-deep);
      margin-bottom: 16px;
    }

    .legend-item {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .dot {
      width: 16px;
      height: 16px;
      border-radius: 4px;
      display: inline-block;
    }

    .dot.available {
      background: var(--white);
      border: 1.5px solid var(--gold);
    }

    .dot.selected {
      background: var(--navy);
      border: 1.5px solid var(--gold-light);
    }

    .dot.unavailable {
      background: var(--unavailable-bg);
      border: 1.5px solid #cbd2dc;
    }

    .admin-bar {
      display: flex;
      justify-content: flex-end;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }

    .btn-ghost {
      background: transparent;
      border: 1px solid rgba(18, 38, 69, 0.25);
      color: var(--navy);
      font-family: 'Montserrat', sans-serif;
      font-size: 0.78rem;
      font-weight: 500;
      padding: 7px 14px;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn-ghost:hover {
      border-color: var(--gold);
      background: rgba(201, 162, 75, 0.08);
    }

    .btn-ghost.active {
      background: var(--navy);
      color: var(--gold-light);
      border-color: var(--gold);
    }

    .btn-danger-outline {
      background: #fff5f5;
      border: 1px solid #d9534f;
      color: #b52b27;
      font-family: 'Montserrat', sans-serif;
      font-size: 0.78rem;
      font-weight: 600;
      padding: 7px 14px;
      border-radius: 6px;
      cursor: pointer;
      display: none;
    }

    .btn-danger-outline.visible {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .admin-notice {
      display: none;
      background: #fdf7e7;
      border: 1px solid var(--gold);
      color: var(--navy-deep);
      font-size: 0.85rem;
      padding: 10px 14px;
      border-radius: 8px;
      margin-bottom: 14px;
      text-align: center;
    }

    .admin-notice.visible {
      display: block;
    }

    /* Grade dos 150 Números */
    .board {
      background: var(--white);
      border: 1px solid rgba(201, 162, 75, 0.35);
      border-radius: 14px;
      padding: 18px;
      box-shadow: 0 8px 28px rgba(11, 25, 48, 0.06);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(10, 1fr);
      gap: 8px;
    }

    .num-btn {
      font-family: 'Montserrat', sans-serif;
      font-size: 0.9rem;
      font-weight: 600;
      aspect-ratio: 1 / 1;
      border-radius: 8px;
      border: 1.5px solid rgba(201, 162, 75, 0.55);
      background: var(--white);
      color: var(--navy);
      cursor: pointer;
      transition: all 0.16s ease;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .num-btn:hover:not(.unavailable) {
      border-color: var(--navy);
      background: rgba(201, 162, 75, 0.12);
      transform: translateY(-1px);
    }

    .num-btn.selected {
      background: linear-gradient(145deg, var(--navy) 0%, var(--navy-light) 100%);
      color: var(--gold-light);
      border-color: var(--gold);
      box-shadow: 0 4px 10px rgba(11, 25, 48, 0.25);
    }

    .num-btn.unavailable {
      background: var(--unavailable-bg);
      color: var(--unavailable-text);
      border-color: #d6dce5;
      text-decoration: line-through;
      cursor: not-allowed;
    }

    .admin-mode .num-btn.unavailable {
      cursor: pointer;
      border-color: #d9534f;
      text-decoration: none;
      background: #fceaea;
      color: #b52b27;
    }

    /* Mensagem de Agradecimento e Rodapé */
    .closing {
      text-align: center;
      max-width: 620px;
      margin: 36px auto 12px;
      padding: 0 16px;
    }

    .closing p {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.2rem, 3.2vw, 1.45rem);
      font-style: italic;
      color: var(--navy);
      margin-bottom: 18px;
    }

    .footer {
      text-align: center;
      font-family: 'Cinzel', serif;
      font-size: 0.85rem;
      letter-spacing: 0.14em;
      color: var(--gold-dark);
      padding-bottom: 24px;
    }

    /* Barra Fixa Inferior de Resumo */
    .bottom-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: linear-gradient(90deg, var(--navy-deep), var(--navy));
      color: var(--white);
      border-top: 2px solid var(--gold);
      padding: 12px 16px;
      z-index: 50;
      box-shadow: 0 -6px 24px rgba(11, 25, 48, 0.22);
    }

    .bottom-inner {
      max-width: 960px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .summary-info {
      display: flex;
      flex-direction: column;
      gap: 2px;
      min-width: 0;
      flex: 1;
    }

    .summary-total {
      font-family: 'Cinzel', serif;
      font-size: 1.05rem;
      color: var(--gold-light);
      font-weight: 600;
    }

    .summary-numbers {
      font-size: 0.8rem;
      color: rgba(255, 255, 255, 0.85);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .bottom-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold) 100%);
      color: var(--navy-deep);
      border: none;
      font-family: 'Montserrat', sans-serif;
      font-size: 0.82rem;
      font-weight: 600;
      padding: 10px 16px;
      border-radius: 8px;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn-gold:hover {
      opacity: 0.94;
      transform: translateY(-1px);
    }

    .btn-gold:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      transform: none;
    }

    .btn-outline-gold {
      background: transparent;
      color: var(--gold-light);
      border: 1px solid var(--gold);
      font-family: 'Montserrat', sans-serif;
      font-size: 0.82rem;
      font-weight: 500;
      padding: 10px 14px;
      border-radius: 8px;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    /* Modal Pix */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(11, 25, 48, 0.72);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--white);
      border: 1.5px solid var(--gold);
      border-radius: 14px;
      max-width: 420px;
      width: 100%;
      padding: 26px 22px;
      text-align: center;
      box-shadow: 0 20px 44px rgba(0, 0, 0, 0.3);
      position: relative;
    }

    .modal-close {
      position: absolute;
      top: 12px;
      right: 14px;
      background: none;
      border: none;
      font-size: 1.5rem;
      color: var(--text-muted);
      cursor: pointer;
    }

    .modal h2 {
      font-family: 'Cinzel', serif;
      color: var(--navy);
      font-size: 1.4rem;
      margin-bottom: 10px;
    }

    .modal p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .pix-box {
      background: var(--ivory);
      border: 1px dashed var(--gold);
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 16px;
    }

    .pix-key-label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .pix-key {
      font-family: 'Cinzel', serif;
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 10px;
      user-select: all;
    }

    .modal-actions {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .toast {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      background: var(--navy-deep);
      color: var(--gold-light);
      border: 1px solid var(--gold);
      padding: 10px 20px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 500;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 200;
      white-space: nowrap;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* Responsivo para Celular */
    @media (max-width: 720px) {
      .grid {
        grid-template-columns: repeat(6, 1fr);
        gap: 6px;
      }

      .info-grid {
        grid-template-columns: 1fr;
        margin-top: 0;
        gap: 10px;
      }

      .info-card {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 12px 16px;
        border-top: 1px solid rgba(201, 162, 75, 0.45);
        border-left: 4px solid var(--gold);
      }

      .info-label {
        margin-bottom: 0;
      }
    }

    @media (max-width: 480px) {
      .grid {
        grid-template-columns: repeat(5, 1fr);
      }

      .board {
        padding: 12px;
      }

      .bottom-inner {
        flex-direction: column;
        align-items: stretch;
      }

      .bottom-actions {
        display: grid;
        grid-template-columns: 1fr 1fr;
      }

      .bottom-actions .btn-confirm-full {
        grid-column: span 2;
      }
    }
  </style>
</head>
<body>

  <header class="hero">
    <div class="monogram" aria-label="Brasão C e M 2028">
      <svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
        <circle cx="100" cy="100" r="92" fill="none" stroke="#e6c97a" stroke-width="1.5" opacity="0.85" />
        <circle cx="100" cy="100" r="84" fill="none" stroke="#c9a24b" stroke-width="0.9" stroke-dasharray="3 4" />
        <path d="M100 18 L106 28 L100 32 L94 28 Z" fill="#e6c97a" />
        <text x="100" y="109" text-anchor="middle" fill="#e6c97a" font-family="Cinzel, Georgia, serif" font-size="44" font-weight="600" letter-spacing="3">C&amp;M</text>
        <line x1="68" y1="126" x2="132" y2="126" stroke="#c9a24b" stroke-width="1" />
        <text x="100" y="148" text-anchor="middle" fill="#ffffff" font-family="Cinzel, Georgia, serif" font-size="14" letter-spacing="4" opacity="0.9">2028</text>
      </svg>
    </div>

    <h1 class="title">Rifa dos Noivos</h1>
    <p class="subtitle">Camila &amp; Michel</p>
    <div class="divider"></div>
    <p class="hero-text">
      Cada número escolhido é um gesto de carinho que nos ajuda a realizar o nosso grande sonho.
      Escolha o seu número da sorte e venha torcer conosco.
    </p>
  </header>

  <main class="container">
    <section class="info-grid" aria-label="Informações da Rifa">
      <div class="info-card">
        <div class="info-label">Valor por número</div>
        <div class="info-value">R$ 20,00</div>
      </div>
      <div class="info-card">
        <div class="info-label">Prêmio Especial</div>
        <div class="info-value">R$ 500,00</div>
      </div>
      <div class="info-card">
        <div class="info-label">Data do sorteio</div>
        <div class="info-value">01/08/2027</div>
      </div>
    </section>

    <section class="section-header">
      <p class="section-instruction">
        Clique nos números desejados para selecionar. Você pode escolher quantos quiser!
      </p>

      <div class="legend-bar">
        <div class="legend-item"><span class="dot available"></span> Disponível</div>
        <div class="legend-item"><span class="dot selected"></span> Selecionado</div>
        <div class="legend-item"><span class="dot unavailable"></span> Indisponível</div>
      </div>
    </section>

    <div class="admin-bar">
      <button type="button" class="btn-danger-outline" id="btnReleaseAll">
        Liberar todos
      </button>
      <button type="button" class="btn-ghost" id="btnAdminToggle">
        Gerenciar (Noivos)
      </button>
    </div>

    <div class="admin-notice" id="adminNotice">
      Modo Gerenciar ativo: clique em qualquer número marcado como <strong>Indisponível</strong> para torná-lo disponível novamente, ou use <strong>Liberar todos</strong>.
    </div>

    <section class="board" id="board">
      <div class="grid" id="numbersGrid"></div>
    </section>

    <section class="closing">
      <p>
        Obrigado de coração por fazer parte da nossa história e por todo carinho com o nosso grande dia. Boa sorte no sorteio!
      </p>
    </section>

    <footer class="footer">
      Camila &amp; Michel • 2028
    </footer>
  </main>

  <!-- Barra Fixa de Resumo -->
  <div class="bottom-bar">
    <div class="bottom-inner">
      <div class="summary-info">
        <div class="summary-total" id="summaryTotal">Valor Total: R$ 0,00</div>
        <div class="summary-numbers" id="summaryNumbers">Números escolhidos: nenhum</div>
      </div>
      <div class="bottom-actions">
        <button type="button" class="btn-outline-gold" id="btnOpenPix">Pagar via Pix</button>
        <a href="#" target="_blank" rel="noopener noreferrer" class="btn-outline-gold" id="btnWhatsapp">WhatsApp</a>
        <button type="button" class="btn-gold btn-confirm-full" id="btnConfirm" disabled>Confirmar Escolha</button>
      </div>
    </div>
  </div>

  <!-- Modal Pix -->
  <div class="modal-backdrop" id="pixModal" role="dialog" aria-modal="true" aria-labelledby="pixModalTitle">
    <div class="modal">
      <button type="button" class="modal-close" id="btnClosePix" aria-label="Fechar">&times;</button>
      <h2 id="pixModalTitle">Pagamento via Pix</h2>
      <p id="pixModalSummary">Escolha seus números e realize o pagamento pela chave abaixo.</p>

      <div class="pix-box">
        <div class="pix-key-label">Chave Pix (Celular)</div>
        <div class="pix-key" id="pixKeyText">(11) 95705-6426</div>
        <button type="button" class="btn-gold" id="btnCopyPix" style="width: 100%;">Copiar Chave Pix</button>
      </div>

      <div class="modal-actions">
        <a href="#" target="_blank" rel="noopener noreferrer" class="btn-outline-gold" id="btnWhatsappModal" style="color: var(--navy); border-color: var(--navy);">
          Falar no WhatsApp
        </a>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const TOTAL_NUMBERS = 150;
    const PRICE_PER_NUMBER = 20;
    const PIX_KEY = "(11) 95705-6426";
    const WHATSAPP_NUMBER = "5511957056426";
    const STORAGE_KEY = "rifa_camila_michel_indisponiveis_v1";

    let unavailableNumbers = new Set(JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]"));
    let selectedNumbers = new Set();
    let adminMode = false;

    const grid = document.getElementById("numbersGrid");
    const board = document.getElementById("board");
    const summaryTotal = document.getElementById("summaryTotal");
    const summaryNumbers = document.getElementById("summaryNumbers");
    const btnConfirm = document.getElementById("btnConfirm");
    const btnOpenPix = document.getElementById("btnOpenPix");
    const btnClosePix = document.getElementById("btnClosePix");
    const btnCopyPix = document.getElementById("btnCopyPix");
    const btnWhatsapp = document.getElementById("btnWhatsapp");
    const btnWhatsappModal = document.getElementById("btnWhatsappModal");
    const pixModal = document.getElementById("pixModal");
    const pixModalSummary = document.getElementById("pixModalSummary");
    const btnAdminToggle = document.getElementById("btnAdminToggle");
    const btnReleaseAll = document.getElementById("btnReleaseAll");
    const adminNotice = document.getElementById("adminNotice");
    const toastEl = document.getElementById("toast");

    function pad(n) {
      return String(n).padStart(3, "0");
    }

    function formatBRL(value) {
      return value.toLocaleString("pt-BR", { style: "currency", currency: "BRL" });
    }

    function showToast(message) {
      toastEl.textContent = message;
      toastEl.classList.add("show");
      clearTimeout(showToast._timer);
      showToast._timer = setTimeout(() => toastEl.classList.remove("show"), 2600);
    }

    function saveUnavailable() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify([...unavailableNumbers]));
    }

    function buildWhatsappUrl() {
      const sorted = [...selectedNumbers].sort((a, b) => a - b).map(pad);
      const total = formatBRL(selectedNumbers.size * PRICE_PER_NUMBER);
      const msg = sorted.length > 0
        ? `Olá, Camila e Michel! Escolhi os números ${sorted.join(", ")} da Rifa dos Noivos (Total: ${total}).`
        : "Olá, Camila e Michel! Gostaria de falar sobre a Rifa dos Noivos.";
      return `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
    }

    function updateSummary() {
      const sorted = [...selectedNumbers].sort((a, b) => a - b).map(pad);
      const totalValue = selectedNumbers.size * PRICE_PER_NUMBER;

      summaryTotal.textContent = `Valor Total: ${formatBRL(totalValue)}`;
      summaryNumbers.textContent = sorted.length > 0
        ? `Números escolhidos: ${sorted.join(", ")}`
        : "Números escolhidos: nenhum";

      btnConfirm.disabled = selectedNumbers.size === 0;

      const waUrl = buildWhatsappUrl();
      btnWhatsapp.href = waUrl;
      btnWhatsappModal.href = waUrl;

      pixModalSummary.textContent = sorted.length > 0
        ? `Números: ${sorted.join(", ")} • Total: ${formatBRL(totalValue)}`
        : "Realize o pagamento pela chave Pix abaixo.";
    }

    function renderGrid() {
      grid.innerHTML = "";
      for (let i = 1; i <= TOTAL_NUMBERS; i++) {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "num-btn";
        btn.textContent = pad(i);

        const isUnavailable = unavailableNumbers.has(i);
        const isSelected = selectedNumbers.has(i);

        if (isUnavailable) {
          btn.classList.add("unavailable");
          btn.title = adminMode ? `Clique para tornar ${pad(i)} disponível` : `Número ${pad(i)} indisponível`;
        } else if (isSelected) {
          btn.classList.add("selected");
          btn.title = `Número ${pad(i)} selecionado`;
        } else {
          btn.title = `Número ${pad(i)} disponível`;
        }

        btn.addEventListener("click", () => handleNumberClick(i));
        grid.appendChild(btn);
      }
      updateSummary();
    }

    function handleNumberClick(num) {
      if (adminMode) {
        if (unavailableNumbers.has(num)) {
          unavailableNumbers.delete(num);
          saveUnavailable();
          showToast(`Número ${pad(num)} voltou a ficar disponível.`);
          renderGrid();
        } else {
          showToast(`O número ${pad(num)} já está disponível.`);
        }
        return;
      }

      if (unavailableNumbers.has(num)) {
        showToast(`O número ${pad(num)} está indisponível.`);
        return;
      }

      if (selectedNumbers.has(num)) {
        selectedNumbers.delete(num);
      } else {
        selectedNumbers.add(num);
      }
      renderGrid();
    }

    btnConfirm.addEventListener("click", () => {
      if (selectedNumbers.size === 0) return;
      selectedNumbers.forEach(num => unavailableNumbers.add(num));
      saveUnavailable();
      const sorted = [...selectedNumbers].sort((a, b) => a - b).map(pad);
      const total = formatBRL(selectedNumbers.size * PRICE_PER_NUMBER);
      pixModalSummary.textContent = `Escolha confirmada! Números: ${sorted.join(", ")} • Total: ${total}`;
      selectedNumbers.clear();
      renderGrid();
      pixModal.classList.add("open");
      showToast("Números confirmados!");
    });

    btnOpenPix.addEventListener("click", () => {
      updateSummary();
      pixModal.classList.add("open");
    });

    btnClosePix.addEventListener("click", () => {
      pixModal.classList.remove("open");
    });

    pixModal.addEventListener("click", (e) => {
      if (e.target === pixModal) pixModal.classList.remove("open");
    });

    btnCopyPix.addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText(PIX_KEY);
        showToast("Chave Pix copiada!");
      } catch {
        const temp = document.createElement("textarea");
        temp.value = PIX_KEY;
        document.body.appendChild(temp);
        temp.select();
        document.execCommand("copy");
        document.body.removeChild(temp);
        showToast("Chave Pix copiada!");
      }
    });

    btnAdminToggle.addEventListener("click", () => {
      adminMode = !adminMode;
      board.classList.toggle("admin-mode", adminMode);
      btnAdminToggle.classList.toggle("active", adminMode);
      adminNotice.classList.toggle("visible", adminMode);
      btnReleaseAll.classList.toggle("visible", adminMode);
      renderGrid();
    });

    btnReleaseAll.addEventListener("click", () => {
      if (unavailableNumbers.size === 0) {
        showToast("Todos os números já estão disponíveis.");
        return;
      }
      if (confirm("Deseja realmente liberar TODOS os números e deixá-los disponíveis novamente?")) {
        unavailableNumbers.clear();
        saveUnavailable();
        renderGrid();
        showToast("Todos os 150 números estão disponíveis!");
      }
    });

    renderGrid();
  </script>
</body>
</html>