<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#ea580c" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>PDV Garçom - Master &amp; Impressão RawBT</title>
  <style>
    :root {
      --primary: #ea580c;
      --primary-dark: #c2410c;
      --bg: #f3f4f6;
      --card: #ffffff;
      --text: #111827;
      --muted: #6b7280;
      --border: #e5e7eb;
      --success: #16a34a;
      --danger: #dc2626;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding-bottom: 145px; }

    /* Header */
    header {
      background: var(--primary);
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 30;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.12);
    }
    header h1 { margin: 0; font-size: 18px; font-weight: 800; letter-spacing: 0.3px; }
    .header-badges { display: flex; gap: 6px; align-items: center; }
    .badge-offline {
      background: rgba(255,255,255,0.2);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }
    .badge-role {
      background: #111827;
      color: #fb923c;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 800;
    }

    /* Views */
    .view { display: none; padding: 12px; }
    .view.active { display: block; }

    /* Search & Filter */
    .search-box {
      width: 100%;
      padding: 12px 14px;
      border: 1px solid var(--border);
      border-radius: 12px;
      font-size: 16px;
      background: #fff;
      margin-bottom: 10px;
      outline: none;
    }
    .categories {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 10px;
      margin-bottom: 8px;
      scrollbar-width: none;
    }
    .categories::-webkit-scrollbar { display: none; }
    .cat-btn {
      background: #fff;
      border: 1px solid var(--border);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 700;
      white-space: nowrap;
      color: var(--text);
      cursor: pointer;
    }
    .cat-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }

    /* Product Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }
    @media (min-width: 600px) { .grid { grid-template-columns: repeat(3, 1fr); } }
    .prod-card {
      background: var(--card);
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      box-shadow: 0 1px 3px rgba(0,0,0,0.05);
      position: relative;
    }
    .prod-img {
      width: 100%;
      height: 110px;
      object-fit: cover;
      background: #e5e7eb;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 36px;
      cursor: pointer;
    }
    .prod-info { padding: 10px; flex: 1; display: flex; flex-direction: column; justify-content: space-between; }
    .prod-name { font-weight: 700; font-size: 15px; margin: 0 0 4px; line-height: 1.2; }
    .prod-price { color: var(--primary-dark); font-weight: 700; font-size: 12px; margin-bottom: 8px; }
    .qty-controls {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #f9fafb;
      border-radius: 10px;
      border: 1px solid var(--border);
      overflow: hidden;
    }
    .qty-btn {
      width: 38px;
      height: 36px;
      border: none;
      background: transparent;
      font-size: 20px;
      font-weight: 800;
      color: var(--primary);
      cursor: pointer;
    }
    .qty-btn:active { background: #fed7aa; }
    .qty-val { font-weight: 800; font-size: 16px; }

    /* Floating Cart Bar */
    .cart-bar {
      position: fixed;
      bottom: 64px;
      left: 10px;
      right: 10px;
      background: #111827;
      color: #fff;
      border-radius: 14px;
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 6px 18px rgba(0,0,0,0.25);
      z-index: 40;
      cursor: pointer;
    }
    .cart-bar.hidden { display: none; }
    .cart-bar-total { font-size: 18px; font-weight: 800; color: #fb923c; }
    .cart-bar-btn {
      background: var(--success);
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 10px;
      font-weight: 800;
      font-size: 14px;
    }

    /* Bottom Navigation */
    nav.bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      height: 60px;
      background: #fff;
      border-top: 1px solid var(--border);
      display: flex;
      z-index: 50;
    }
    .nav-item {
      flex: 1;
      border: none;
      background: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
      gap: 3px;
    }
    .nav-item.active { color: var(--primary); }
    .nav-icon { font-size: 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.6);
      z-index: 100;
      display: none;
      align-items: flex-end;
    }
    .modal-backdrop.open { display: flex; }
    .modal-sheet {
      background: #fff;
      width: 100%;
      max-height: 92vh;
      border-radius: 20px 20px 0 0;
      padding: 18px;
      overflow-y: auto;
    }
    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
    }
    .modal-header h2 { margin: 0; font-size: 18px; }
    .close-btn { background: #f3f4f6; border: none; width: 34px; height: 34px; border-radius: 50%; font-size: 18px; font-weight: 700; }

    /* Form Controls */
    .form-group { margin-bottom: 14px; }
    .form-label { display: block; font-size: 13px; font-weight: 700; margin-bottom: 6px; color: #374151; }
    .form-input {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 16px;
    }
    .pill-group { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
    .pill-group-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .pill-btn {
      padding: 10px 6px;
      border: 2px solid var(--border);
      background: #fff;
      border-radius: 10px;
      font-weight: 800;
      font-size: 14px;
      text-align: center;
      cursor: pointer;
    }
    .pill-btn.active { border-color: var(--primary); background: #fff7ed; color: var(--primary-dark); }

    .split-box {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      padding: 12px;
      border-radius: 12px;
      text-align: center;
      margin-bottom: 14px;
    }
    .split-box strong { font-size: 20px; color: #1d4ed8; display: block; }

    .pay-entry-box {
      background: #f9fafb;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px;
      margin-bottom: 12px;
    }
    .pay-list-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 6px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 14px;
    }
    .pay-list-item:last-child { border-bottom: none; }
    .pay-status-row {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 700;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px solid var(--border);
    }

    .btn-primary {
      width: 100%;
      padding: 15px;
      background: var(--success);
      color: #fff;
      border: none;
      border-radius: 12px;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(22,163,74,0.25);
    }
    .btn-secondary {
      width: 100%;
      padding: 12px;
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 10px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }

    /* Cards & Lists */
    .card-box {
      background: #fff;
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
    }
    .cart-item-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px dashed var(--border);
    }
    .hist-item {
      border-bottom: 1px solid var(--border);
      padding: 12px 0;
    }
    .hist-item:last-child { border-bottom: none; }
    .reprint-btn {
      background: #111827;
      color: #fff;
      border: none;
      padding: 8px 12px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 13px;
      margin-top: 8px;
    }
  </style>
</head>
<body>

<header>
  <h1>PDV GARÇOM</h1>
  <div class="header-badges">
    <span id="roleBadge" class="badge-role">MASTER</span>
    <span class="badge-offline">● OFFLINE</span>
  </div>
</header>

<!-- TELA 1: PEDIDOS -->
<section id="view-pos" class="view active">
  <input type="text" id="searchInput" class="search-box" placeholder="🔍 Buscar produto..." oninput="renderProducts()" />
  <div id="categoryBar" class="categories"></div>
  <div id="productGrid" class="grid"></div>
</section>

<!-- TELA 2: PRODUTOS -->
<section id="view-products" class="view">
  <div class="card-box">
    <h3 style="margin-top:0">Cadastrar Novo Produto</h3>
    <div class="form-group">
      <label class="form-label">Nome do Produto</label>
      <input type="text" id="newProdName" class="form-input" placeholder="Ex: Espetinho de Carne" />
    </div>
    <div class="form-group" style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
      <div>
        <label class="form-label">Preço (R$)</label>
        <input type="number" id="newProdPrice" class="form-input" step="0.01" placeholder="12.00" />
      </div>
      <div>
        <label class="form-label">Categoria</label>
        <input type="text" id="newProdCat" class="form-input" placeholder="Espetinhos" />
      </div>
    </div>
    <div class="form-group">
      <label class="form-label">Foto (Câmera ou Galeria)</label>
      <input type="file" id="newProdImg" accept="image/*" class="form-input" onchange="handleImageUpload(event)" />
      <img id="imgPreview" style="display:none; width:90px; height:90px; object-fit:cover; border-radius:10px; margin-top:8px;" />
    </div>
    <button class="btn-secondary" onclick="saveNewProduct()">+ Salvar Produto</button>
  </div>

  <div class="card-box">
    <h3 style="margin-top:0">Produtos Cadastrados</h3>
    <div id="manageProductList"></div>
  </div>
</section>

<!-- TELA 3: HISTÓRICO -->
<section id="view-history" class="view">
  <div id="historyMasterNotice" class="card-box" style="display:none; background:#fff7ed; border-color:#fed7aa;">
    <strong>Modo Garçom (Celular 2):</strong> O histórico e o armazenamento ficam salvos exclusivamente no <strong>MASTER (Celular 1)</strong>.
  </div>
  <div id="historyContentBox">
    <div class="card-box" style="display:flex; justify-content:space-between; align-items:center;">
      <div>
        <div style="font-size:12px; color:var(--muted); font-weight:700;">TOTAL VENDIDO HOJE (MASTER)</div>
        <div id="todayTotalDisplay" style="font-size:22px; font-weight:800; color:var(--success);">R$ 0,00</div>
      </div>
      <button onclick="clearHistory()" style="background:#fee2e2; color:var(--danger); border:none; padding:8px 12px; border-radius:8px; font-weight:700;">Limpar</button>
    </div>
    <div class="card-box">
      <h3 style="margin-top:0">Pedidos Finalizados</h3>
      <div id="historyList"></div>
    </div>
  </div>
</section>

<!-- TELA 4: IMPRESSORA RAWBT & MODO MASTER -->
<section id="view-printer" class="view">
  <div class="card-box">
    <h3 style="margin-top:0">Aparelho e Impressora (RawBT)</h3>
    <p style="font-size:13px; color:var(--muted); line-height:1.4;">
      Defina este aparelho como <strong>MASTER</strong> (conectado via Bluetooth à impressora e salvando o histórico) ou como <strong>GARÇOM</strong> (Celular 2 enviando pedidos para o MASTER).
    </p>

    <div class="form-group">
      <label class="form-label">Função Deste Aparelho</label>
      <select id="cfgDeviceRole" class="form-input" onchange="saveConfig()">
        <option value="master">MASTER (Celular 1 - Impressora + Histórico)</option>
        <option value="garcom">GARÇOM (Celular 2 - Envia pedido p/ Master)</option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Código da Sala (Mesmo código no MASTER e GARÇOM)</label>
      <input type="text" id="cfgRoomCode" class="form-input" placeholder="Ex: LOJA123" onchange="saveConfig()" />
      <small style="color:var(--muted); display:block; margin-top:4px;">Deixe o mesmo código nos dois celulares para receber pedidos automaticamente sem abrir link.</small>
    </div>

    <div class="form-group">
      <label class="form-label">Nome do Estabelecimento (Topo do Cupom)</label>
      <input type="text" id="cfgStoreName" class="form-input" onchange="saveConfig()" />
    </div>

    <div class="form-group">
      <label class="form-label">Tamanho da Fonte na Impressão</label>
      <select id="cfgFontSize" class="form-input" onchange="saveConfig()">
        <option value="normal">Normal (Padrão - 32 col)</option>
        <option value="tall">Grande Alta (Altura Dupla - 32 col)</option>
        <option value="wide">Grande Larga (Largura Dupla - 16 col)</option>
        <option value="double">Extra Grande (Largura + Altura Dupla - 16 col)</option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Quantidade de Vias ao Finalizar</label>
      <select id="cfgCopies" class="form-input" onchange="saveConfig()">
        <option value="1">1 Via (Direto)</option>
        <option value="2">2 Vias (Cliente + Cozinha/Balcão)</option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Avanço do Papel após o Total</label>
      <select id="cfgFeedLines" class="form-input" onchange="saveConfig()">
        <option value="0">Sem avanço extra (0 linhas)</option>
        <option value="1">Mínimo (1 linha)</option>
        <option value="2">Curto (2 linhas)</option>
        <option value="3">Médio (3 linhas)</option>
        <option value="4">Longo (4 linhas)</option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Estilo do Nome do Produto</label>
      <div style="display:grid; grid-template-columns: 1fr 1fr; gap:8px; margin-bottom:8px;">
        <div>
          <label class="form-label" style="font-size:12px;">Fonte do Nome</label>
          <select id="cfgProdFontFamily" class="form-input" onchange="saveConfig()">
            <option value="sans">Padrão (Sans-Serif)</option>
            <option value="serif">Clássica (Serif)</option>
            <option value="mono">Monoespaçada (Mono)</option>
          </select>
        </div>
        <div>
          <label class="form-label" style="font-size:12px;">Tamanho do Nome (px)</label>
          <input type="number" id="cfgProdFontSize" class="form-input" min="11" max="28" step="1" onchange="saveConfig()" />
        </div>
      </div>
      <label style="display:flex; align-items:center; gap:8px; font-size:14px; font-weight:700; cursor:pointer;">
        <input type="checkbox" id="cfgProdBold" onchange="saveConfig()" />
        Negrito no Nome do Produto
      </label>
    </div>

    <div class="form-group">
      <label class="form-label">Estilo do Valor do Produto</label>
      <div style="display:grid; grid-template-columns: 1fr 1fr; gap:8px; margin-bottom:8px;">
        <div>
          <label class="form-label" style="font-size:12px;">Fonte do Valor</label>
          <select id="cfgPriceFontFamily" class="form-input" onchange="saveConfig()">
            <option value="sans">Padrão (Sans-Serif)</option>
            <option value="serif">Clássica (Serif)</option>
            <option value="mono">Monoespaçada (Mono)</option>
          </select>
        </div>
        <div>
          <label class="form-label" style="font-size:12px;">Tamanho do Valor (px)</label>
          <input type="number" id="cfgPriceFontSize" class="form-input" min="10" max="26" step="1" onchange="saveConfig()" />
        </div>
      </div>
      <label style="display:flex; align-items:center; gap:8px; font-size:14px; font-weight:700; cursor:pointer;">
        <input type="checkbox" id="cfgPriceBold" onchange="saveConfig()" />
        Negrito no Valor do Produto
      </label>
    </div>

    <button class="btn-primary" style="margin-bottom:10px;" onclick="saveConfig(true)">💾 Salvar Configurações</button>
    <div id="saveConfigFeedback" style="font-size:13px; font-weight:700; color:var(--success); text-align:center; min-height:20px; margin-bottom:10px;"></div>
    <button class="btn-secondary" onclick="testPrint()">🖨️ Testar Impressão na Tomate MTI-773</button>
  </div>
</section>

<!-- BARRA FLUTUANTE DO CARRINHO -->
<div id="cartBar" class="cart-bar hidden" onclick="openCheckoutModal()">
  <div>
    <div id="cartBarCount" style="font-size:12px; color:#d1d5db;">0 itens</div>
    <div id="cartBarTotal" class="cart-bar-total">R$ 0,00</div>
  </div>
  <button class="cart-bar-btn">FINALIZAR PEDIDO ➔</button>
</div>

<!-- MODAL DE FINALIZAÇÃO E PAGAMENTO -->
<div id="checkoutModal" class="modal-backdrop">
  <div class="modal-sheet">
    <div class="modal-header">
      <h2>Finalizar e Receber</h2>
      <button class="close-btn" onclick="closeCheckoutModal()">✕</button>
    </div>

    <div id="checkoutItemsList" style="margin-bottom:14px;"></div>

    <div class="form-group">
      <label class="form-label">Mesa / Cliente / Senha (Opcional)</label>
      <input type="text" id="orderCustomer" class="form-input" placeholder="Ex: Mesa 04 ou João" />
    </div>

    <div class="form-group">
      <label class="form-label">Dividir Conta (até 4 pessoas)</label>
      <div class="pill-group" id="splitGroup">
        <button type="button" class="pill-btn active" onclick="setSplit(1)">1x<br><small>Integral</small></button>
        <button type="button" class="pill-btn" onclick="setSplit(2)">2<br><small>Pessoas</small></button>
        <button type="button" class="pill-btn" onclick="setSplit(3)">3<br><small>Pessoas</small></button>
        <button type="button" class="pill-btn" onclick="setSplit(4)">4<br><small>Pessoas</small></button>
      </div>
    </div>

    <div id="splitResultBox" class="split-box">
      <span>Total a Receber</span>
      <strong id="modalTotalValue">R$ 0,00</strong>
      <small id="splitDetailText"></small>
    </div>

    <div class="form-group">
      <label class="form-label">Pagamentos (Salvo apenas no Histórico do MASTER — não imprime)</label>
      <div class="pill-group-3" id="payGroup" style="margin-bottom:8px;">
        <button type="button" class="pill-btn active" onclick="setPayMethod('DINHEIRO')">Dinheiro</button>
        <button type="button" class="pill-btn" onclick="setPayMethod('CARTÃO')">Cartão</button>
        <button type="button" class="pill-btn" onclick="setPayMethod('PIX')">Pix</button>
      </div>

      <div class="pay-entry-box">
        <div style="display:flex; gap:8px;">
          <input type="number" id="payAmountInput" class="form-input" step="0.01" placeholder="Valor (Ex: 10.00)" oninput="updatePaySummary()" />
          <button type="button" onclick="addPaymentEntry()" style="background:#111827; color:#fff; border:none; border-radius:10px; padding:0 14px; font-weight:800; white-space:nowrap;">+ Add</button>
        </div>

        <div id="paymentsList" style="margin-top:8px;"></div>

        <div class="pay-status-row">
          <span id="paidSumText">Pago: R$ 0,00</span>
          <span id="remainingOrChangeText" style="color:var(--primary-dark);">Falta: R$ 0,00</span>
        </div>
      </div>
    </div>

    <button id="finalizeBtn" class="btn-primary" onclick="finalizeAndPrint()">✅ RECEBER E IMPRIMIR NA HORA</button>
  </div>
</div>

<!-- NAVEGAÇÃO INFERIOR -->
<nav class="bottom-nav">
  <button class="nav-item active" onclick="switchView('pos', this)"><span class="nav-icon">🍔</span>Pedidos</button>
  <button class="nav-item" onclick="switchView('products', this)"><span class="nav-icon">📦</span>Produtos</button>
  <button class="nav-item" onclick="switchView('history', this)"><span class="nav-icon">🧾</span>Histórico</button>
  <button class="nav-item" onclick="switchView('printer', this)"><span class="nav-icon">🖨️</span>Impressora</button>
</nav>
<script>
  const DEFAULT_PRODUCTS = [
    { id: '1', name: 'Espetinho Carne', price: 12.00, category: 'Espetinhos', emoji: '🍢', img: '' },
    { id: '2', name: 'Espetinho Frango', price: 10.00, category: 'Espetinhos', emoji: '🍗', img: '' },
    { id: '3', name: 'Espetinho Queijo', price: 12.00, category: 'Espetinhos', emoji: '🧀', img: '' },
    { id: '4', name: 'Espetinho Kafta', price: 12.00, category: 'Espetinhos', emoji: '🥩', img: '' },
    { id: '5', name: 'Cerveja Lata', price: 7.00, category: 'Bebidas', emoji: '🍺', img: '' },
    { id: '6', name: 'Refrigerante Lata', price: 6.00, category: 'Bebidas', emoji: '🥤', img: '' },
    { id: '7', name: 'Água Mineral', price: 4.00, category: 'Bebidas', emoji: '💧', img: '' },
    { id: '8', name: 'Pão de Alho', price: 9.00, category: 'Acompanhamentos', emoji: '🥖', img: '' }
  ];


  function readStorageItem(key) {
    try {
      const val = window.localStorage.getItem(key);
      if (val !== null) return val;
    } catch (e) {}
    try {
      const match = document.cookie.match(new RegExp('(?:^|; )' + key.replace(/([.$?*|{}()\[\]\\/+^])/g, '\\$1') + '=([^;]*)'));
      if (match) return decodeURIComponent(match[1]);
    } catch (e) {}
    try {
      if (window.name && window.name.startsWith('PDV_STORE:')) {
        const bag = JSON.parse(window.name.slice('PDV_STORE:'.length));
        if (bag && Object.prototype.hasOwnProperty.call(bag, key)) return bag[key];
      }
    } catch (e) {}
    return null;
  }

  function writeStorageItem(key, value) {
    try {
      window.localStorage.setItem(key, value);
    } catch (e) {}
    try {
      document.cookie = key + '=' + encodeURIComponent(value) + '; max-age=31536000; path=/; SameSite=Lax';
    } catch (e) {}
    try {
      let bag = {};
      if (window.name && window.name.startsWith('PDV_STORE:')) {
        bag = JSON.parse(window.name.slice('PDV_STORE:'.length)) || {};
      }
      bag[key] = value;
      const serialized = 'PDV_STORE:' + JSON.stringify(bag);
      if (serialized.length < 1800000) {
        window.name = serialized;
      }
    } catch (e) {}
  }

  let config = JSON.parse(readStorageItem('pdv_config')) || {
    deviceRole: 'master',
    roomCode: 'PDV-MASTER-01',
    storeName: 'MEU ESTABELECIMENTO',
    fontSize: 'double',
    copies: '1',
    feedLines: 2,
    prodFontFamily: 'sans',
    prodFontSize: 15,
    prodBold: true,
    priceFontFamily: 'sans',
    priceFontSize: 12,
    priceBold: true
  };
  if (!config.prodFontFamily) config.prodFontFamily = 'sans';
  if (!config.prodFontSize) config.prodFontSize = 15;
  if (typeof config.prodBold !== 'boolean') config.prodBold = true;
  if (!config.priceFontFamily) config.priceFontFamily = 'sans';
  if (!config.priceFontSize) config.priceFontSize = 12;
  if (typeof config.priceBold !== 'boolean') config.priceBold = true;
  if (!config.roomCode) config.roomCode = 'PDV-MASTER-01';
  if (typeof config.feedLines !== 'number' || isNaN(config.feedLines)) {
    const parsedFeed = parseInt(config.feedLines, 10);
    config.feedLines = isNaN(parsedFeed) ? 2 : parsedFeed;
  }

  function isMaster() {
    return (config.deviceRole || 'master') === 'master';
  }

  let products = JSON.parse(readStorageItem('pdv_products')) || DEFAULT_PRODUCTS;
  if (!Array.isArray(products) || products.length === 0) {
    products = DEFAULT_PRODUCTS;
  }
  // Histórico fica salvo exclusivamente no MASTER
  let orders = isMaster() ? (JSON.parse(readStorageItem('pdv_orders')) || []) : [];

  let cart = {};
  let activeCategory = 'Todos';
  let splitCount = 1;
  let payMethod = 'DINHEIRO';
  let paymentEntries = [];
  let uploadedBase64 = '';

  const channel = ('BroadcastChannel' in window) ? new BroadcastChannel('pdv_master_channel') : null;
  if (channel) {
    channel.onmessage = function(ev) {
      if (isMaster() && ev.data && ev.data.type === 'NEW_REMOTE_ORDER') {
        receiveOrderOnMaster(ev.data.order);
      }
    };
  }

  function formatMoney(v) {
    return 'R$ ' + Number(v || 0).toFixed(2).replace('.', ',');
  }

  function saveState() {
    writeStorageItem('pdv_products', JSON.stringify(products));
    if (isMaster()) {
      writeStorageItem('pdv_orders', JSON.stringify(orders));
    }
  }

  function getFontCssFamily(key) {
    if (key === 'serif') return 'Georgia, "Times New Roman", serif';
    if (key === 'mono') return '"Courier New", Courier, monospace';
    return '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif';
  }

  function saveConfig(showToast) {
    config.deviceRole = document.getElementById('cfgDeviceRole').value || 'master';
    config.roomCode = (document.getElementById('cfgRoomCode').value || 'PDV-MASTER-01').trim().toUpperCase();
    config.storeName = document.getElementById('cfgStoreName').value || 'MEU ESTABELECIMENTO';
    config.fontSize = document.getElementById('cfgFontSize').value;
    config.copies = document.getElementById('cfgCopies').value;
    const rawFeed = parseInt(document.getElementById('cfgFeedLines').value, 10);
    config.feedLines = isNaN(rawFeed) ? 2 : Math.max(0, Math.min(8, rawFeed));
    config.prodFontFamily = document.getElementById('cfgProdFontFamily').value || 'sans';
    config.prodFontSize = Math.max(10, Math.min(32, parseInt(document.getElementById('cfgProdFontSize').value, 10) || 15));
    config.prodBold = !!document.getElementById('cfgProdBold').checked;
    config.priceFontFamily = document.getElementById('cfgPriceFontFamily').value || 'sans';
    config.priceFontSize = Math.max(9, Math.min(30, parseInt(document.getElementById('cfgPriceFontSize').value, 10) || 12));
    config.priceBold = !!document.getElementById('cfgPriceBold').checked;
    writeStorageItem('pdv_config', JSON.stringify(config));
    if (isMaster() && orders.length === 0) {
      orders = JSON.parse(readStorageItem('pdv_orders')) || [];
    }
    updateRoleUI();
    startSyncListener();
    renderProducts();
    if (showToast) {
      const fb = document.getElementById('saveConfigFeedback');
      if (fb) {
        fb.innerText = '✓ Configurações salvas neste aparelho!';
        setTimeout(() => { if (fb.innerText === '✓ Configurações salvas neste aparelho!') fb.innerText = ''; }, 2500);
      }
    }
  }

  function loadConfigUI() {
    document.getElementById('cfgDeviceRole').value = config.deviceRole || 'master';
    document.getElementById('cfgRoomCode').value = config.roomCode || 'PDV-MASTER-01';
    document.getElementById('cfgStoreName').value = config.storeName;
    document.getElementById('cfgFontSize').value = config.fontSize;
    document.getElementById('cfgCopies').value = config.copies;
    document.getElementById('cfgFeedLines').value = String(config.feedLines ?? 2);
    document.getElementById('cfgProdFontFamily').value = config.prodFontFamily || 'sans';
    document.getElementById('cfgProdFontSize').value = config.prodFontSize || 15;
    document.getElementById('cfgProdBold').checked = !!config.prodBold;
    document.getElementById('cfgPriceFontFamily').value = config.priceFontFamily || 'sans';
    document.getElementById('cfgPriceFontSize').value = config.priceFontSize || 12;
    document.getElementById('cfgPriceBold').checked = !!config.priceBold;
    updateRoleUI();
    startSyncListener();
  }

  function updateRoleUI() {
    const master = isMaster();
    document.getElementById('roleBadge').innerText = master ? 'MASTER' : 'GARÇOM';
    document.getElementById('historyMasterNotice').style.display = master ? 'none' : 'block';
    document.getElementById('historyContentBox').style.display = master ? 'block' : 'none';
    document.getElementById('finalizeBtn').innerText = master
      ? '✅ RECEBER E IMPRIMIR NA HORA'
      : '📤 ENVIAR PEDIDO PARA O MASTER';
  }

  function switchView(viewName, btn) {
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active'));
    document.getElementById('view-' + viewName).classList.add('active');
    if (btn) btn.classList.add('active');
    if (viewName === 'products') renderManageProducts();
    if (viewName === 'history') renderHistory();
  }

  function renderCategories() {
    const cats = ['Todos', ...new Set(products.map(p => p.category))];
    const bar = document.getElementById('categoryBar');
    bar.innerHTML = cats.map(c => `
      <button class="cat-btn ${activeCategory === c ? 'active' : ''}" onclick="setCategory('${c}')">${c}</button>
    `).join('');
  }

  function setCategory(c) {
    activeCategory = c;
    renderCategories();
    renderProducts();
  }

  function renderProducts() {
    const query = document.getElementById('searchInput').value.toLowerCase();
    const grid = document.getElementById('productGrid');
    const filtered = products.filter(p => {
      const matchCat = activeCategory === 'Todos' || p.category === activeCategory;
      const matchTxt = p.name.toLowerCase().includes(query);
      return matchCat && matchTxt;
    });

    grid.innerHTML = filtered.map(p => {
      const qty = cart[p.id] || 0;
      const media = p.img
        ? `<img src="${p.img}" class="prod-img" onclick="changeQty('${p.id}', 1)" />`
        : `<div class="prod-img" onclick="changeQty('${p.id}', 1)">${p.emoji || '🍽️'}</div>`;

      return `
        <div class="prod-card">
          ${media}
          <div class="prod-info">
            <div>
              <div class="prod-name" style="font-family:${getFontCssFamily(config.prodFontFamily)}; font-size:${config.prodFontSize}px; font-weight:${config.prodBold ? '700' : '400'};">${p.name}</div>
              <div class="prod-price" style="font-family:${getFontCssFamily(config.priceFontFamily)}; font-size:${config.priceFontSize}px; font-weight:${config.priceBold ? '700' : '400'};">${formatMoney(p.price)}</div>
            </div>
            <div class="qty-controls">
              <button class="qty-btn" onclick="changeQty('${p.id}', -1)">−</button>
              <span class="qty-val">${qty}</span>
              <button class="qty-btn" onclick="changeQty('${p.id}', 1)">+</button>
            </div>
          </div>
        </div>
      `;
    }).join('');
  }

  function changeQty(id, delta) {
    cart[id] = (cart[id] || 0) + delta;
    if (cart[id] <= 0) delete cart[id];
    renderProducts();
    updateCartBar();
  }

  function getCartDetails() {
    let items = [];
    let total = 0;
    let count = 0;
    for (const [id, qty] of Object.entries(cart)) {
      const prod = products.find(p => p.id === id);
      if (prod) {
        const sub = prod.price * qty;
        items.push({ ...prod, qty, subtotal: sub });
        total += sub;
        count += qty;
      }
    }
    return { items, total, count };
  }

  function updateCartBar() {
    const { total, count } = getCartDetails();
    const bar = document.getElementById('cartBar');
    if (count === 0) {
      bar.classList.add('hidden');
    } else {
      bar.classList.remove('hidden');
      document.getElementById('cartBarCount').innerText = count + (count === 1 ? ' item selecionado' : ' itens selecionados');
      document.getElementById('cartBarTotal').innerText = formatMoney(total);
    }
  }

  function openCheckoutModal() {
    const { items, total } = getCartDetails();
    if (items.length === 0) return;

    document.getElementById('checkoutItemsList').innerHTML = items.map(i => `
      <div class="cart-item-row">
        <span><strong>${i.qty}x</strong> ${i.name}</span>
        <strong>${formatMoney(i.subtotal)}</strong>
      </div>
    `).join('');

    paymentEntries = [];
    document.getElementById('payAmountInput').value = '';
    setSplit(1);
    setPayMethod('DINHEIRO');
    renderPaymentsList();
    updatePaySummary();
    document.getElementById('checkoutModal').classList.add('open');
  }

  function closeCheckoutModal() {
    document.getElementById('checkoutModal').classList.remove('open');
  }

  function setSplit(n) {
    splitCount = n;
    document.querySelectorAll('#splitGroup .pill-btn').forEach((btn, idx) => {
      btn.classList.toggle('active', idx + 1 === n);
    });
    const { total } = getCartDetails();
    document.getElementById('modalTotalValue').innerText = formatMoney(total);
    if (n > 1) {
      const perPerson = total / n;
      document.getElementById('splitDetailText').innerText = `Dividido por ${n} pessoas: ${formatMoney(perPerson)} cada`;
    } else {
      document.getElementById('splitDetailText').innerText = 'Pagamento integral (1 pessoa)';
    }
    updatePaySummary();
  }

  function setPayMethod(method) {
    payMethod = method;
    document.querySelectorAll('#payGroup .pill-btn').forEach(btn => {
      btn.classList.toggle('active', btn.innerText.toUpperCase() === method);
    });
  }

  function addPaymentEntry() {
    const val = parseFloat(document.getElementById('payAmountInput').value);
    if (isNaN(val) || val <= 0) {
      alert('Digite um valor válido para o pagamento.');
      return;
    }
    paymentEntries.push({ method: payMethod, amount: val });
    document.getElementById('payAmountInput').value = '';
    renderPaymentsList();
    updatePaySummary();
  }

  function removePaymentEntry(idx) {
    paymentEntries.splice(idx, 1);
    renderPaymentsList();
    updatePaySummary();
  }

  function renderPaymentsList() {
    const el = document.getElementById('paymentsList');
    if (paymentEntries.length === 0) {
      el.innerHTML = '<div style="font-size:12px; color:var(--muted);">Nenhum pagamento adicionado ainda (ou clique em finalizar para registrar integral).</div>';
      return;
    }
    el.innerHTML = paymentEntries.map((p, idx) => `
      <div class="pay-list-item">
        <span><strong>${p.method}</strong> ${formatMoney(p.amount)}</span>
        <button type="button" onclick="removePaymentEntry(${idx})" style="background:#fee2e2; color:var(--danger); border:none; border-radius:6px; padding:3px 8px; font-weight:700;">✕</button>
      </div>
    `).join('');
  }

  function updatePaySummary() {
    const { total } = getCartDetails();
    const pendingVal = parseFloat(document.getElementById('payAmountInput').value) || 0;
    const paidSum = paymentEntries.reduce((acc, p) => acc + p.amount, 0) + pendingVal;
    const diff = total - paidSum;

    document.getElementById('paidSumText').innerText = 'Pago: ' + formatMoney(paidSum);
    const remEl = document.getElementById('remainingOrChangeText');
    if (diff > 0.009) {
      remEl.style.color = 'var(--primary-dark)';
      remEl.innerText = 'Falta: ' + formatMoney(diff);
    } else if (diff < -0.009) {
      remEl.style.color = 'var(--success)';
      remEl.innerText = 'Troco: ' + formatMoney(Math.abs(diff));
    } else {
      remEl.style.color = 'var(--success)';
      remEl.innerText = 'Pago completo';
    }
  }

  function getFinalPayments(total) {
    const pendingVal = parseFloat(document.getElementById('payAmountInput').value);
    const list = paymentEntries.map(p => ({ ...p }));
    if (!isNaN(pendingVal) && pendingVal > 0) {
      list.push({ method: payMethod, amount: pendingVal });
    }
    if (list.length === 0) {
      return [{ method: payMethod, amount: total }];
    }
    return list;
  }

  // Sincronização automática via sala compartilhada (sem precisar abrir link)
  const SYNC_ENDPOINT = 'https://ntfy.sh/';
  let seenRemoteIds = JSON.parse(readStorageItem('pdv_seen_remote_ids') || '[]');
  let syncTimer = null;

  function getRoomTopic() {
    const clean = (config.roomCode || 'PDV-MASTER-01').replace(/[^A-Za-z0-9_-]/g, '');
    return 'pdv_garcom_sync_' + clean;
  }

  function markRemoteSeen(id) {
    if (!id) return;
    if (!seenRemoteIds.includes(id)) {
      seenRemoteIds.push(id);
      if (seenRemoteIds.length > 200) seenRemoteIds = seenRemoteIds.slice(-200);
      writeStorageItem('pdv_seen_remote_ids', JSON.stringify(seenRemoteIds));
    }
  }

  function sendOrderToMasterAuto(orderPayload) {
    if (channel) {
      channel.postMessage({ type: 'NEW_REMOTE_ORDER', order: orderPayload });
    }
    const topic = getRoomTopic();
    fetch(SYNC_ENDPOINT + topic, {
      method: 'POST',
      body: JSON.stringify({ type: 'NEW_ORDER', order: orderPayload })
    }).catch(() => {});
  }

  function pollMasterOrders() {
    if (!isMaster()) return;
    const topic = getRoomTopic();
    fetch(`${SYNC_ENDPOINT}${topic}/json?poll=1&since=5m`)
      .then(r => r.text())
      .then(txt => {
        const lines = txt.trim().split('\n').filter(Boolean);
        for (const line of lines) {
          try {
            const msg = JSON.parse(line);
            if (msg.event === 'message' && msg.message) {
              const parsed = JSON.parse(msg.message);
              if (parsed && parsed.type === 'NEW_ORDER' && parsed.order && parsed.order.remoteId) {
                if (!seenRemoteIds.includes(parsed.order.remoteId)) {
                  markRemoteSeen(parsed.order.remoteId);
                  receiveOrderOnMaster(parsed.order);
                }
              }
            }
          } catch (e) {}
        }
      })
      .catch(() => {});
  }

  function startSyncListener() {
    if (syncTimer) {
      clearInterval(syncTimer);
      syncTimer = null;
    }
    if (isMaster()) {
      pollMasterOrders();
      syncTimer = setInterval(pollMasterOrders, 2500);
    }
  }

  function receiveOrderOnMaster(orderData) {
    const masterOrders = JSON.parse(readStorageItem('pdv_orders')) || [];
    const orderNum = (masterOrders.length > 0 ? masterOrders[0].number : 100) + 1;
    const fullOrder = {
      ...orderData,
      number: orderNum
    };
    masterOrders.unshift(fullOrder);
    localStorage.setItem('pdv_orders', JSON.stringify(masterOrders));
    if (isMaster()) {
      orders = masterOrders;
      if (document.getElementById('view-history').classList.contains('active')) {
        renderHistory();
      }
    }
    printOrderRawBT(fullOrder);
  }

  function finalizeAndPrint() {
    const { items, total } = getCartDetails();
    if (items.length === 0) return;

    const customer = document.getElementById('orderCustomer').value.trim();
    const now = new Date();
    const dateStr = now.toLocaleDateString('pt-BR') + ' ' + now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
    const payments = getFinalPayments(total);

    const orderPayload = {
      remoteId: Date.now().toString() + '_' + Math.random().toString(36).slice(2, 7),
      date: dateStr,
      customer,
      items,
      total,
      splitCount,
      perPerson: total / splitCount,
      payments
    };

    cart = {};
    document.getElementById('orderCustomer').value = '';
    paymentEntries = [];
    renderProducts();
    updateCartBar();
    closeCheckoutModal();

    if (isMaster()) {
      receiveOrderOnMaster(orderPayload);
    } else {
      sendOrderToMasterAuto(orderPayload);
      alert('Pedido enviado automaticamente para o MASTER!');
    }
  }

  function removeAccents(str) {
    return str.normalize('NFD').replace(/[\u0300-\u036f]/g, '');
  }

  function buildEscPosReceipt(order) {
    const ESC = '\x1B';
    const GS = '\x1D';
    const INIT = ESC + '@';
    const BOLD_ON = ESC + 'E' + '\x01';
    const CENTER = ESC + 'a' + '\x01';
    const LEFT = ESC + 'a' + '\x00';

    let fontCmd = GS + '!' + '\x11';
    let lineWidth = 16;
    if (config.fontSize === 'normal') {
      fontCmd = GS + '!' + '\x00';
      lineWidth = 32;
    } else if (config.fontSize === 'tall') {
      fontCmd = GS + '!' + '\x01';
      lineWidth = 32;
    } else if (config.fontSize === 'wide') {
      fontCmd = GS + '!' + '\x10';
      lineWidth = 16;
    }
    const BIG_FONT = fontCmd;
    const LINE_WIDTH = lineWidth;
    const SEP = '-'.repeat(LINE_WIDTH) + '\n';

    let out = INIT + BOLD_ON + BIG_FONT;

    // Apenas nome do estabelecimento no topo, mesa, produtos e total (sem forma de pagamento)
    out += CENTER + removeAccents(config.storeName.toUpperCase()) + '\n\n';
    out += LEFT;
    if (order.customer) {
      out += removeAccents(order.customer.toUpperCase()) + '\n';
      out += SEP;
    }

    order.items.forEach(item => {
      const name = removeAccents(item.name.toUpperCase());
      const line1 = `${item.qty}X ${name}`;
      const line2 = `   ${formatMoney(item.subtotal)}`;
      out += line1 + '\n' + line2 + '\n';
    });

    out += SEP;
    const feedCount = Math.max(0, Math.min(8, parseInt(config.feedLines ?? 2, 10) || 0));
    out += 'TOTAL: ' + formatMoney(order.total) + '\n' + '\n'.repeat(feedCount);

    return out;
  }

  function sendToRawBT(rawText) {
    if (!isMaster()) return;
    const copies = parseInt(config.copies || '1', 10);
    let fullPayload = '';
    for (let i = 0; i < copies; i++) {
      fullPayload += rawText;
    }
    const base64 = btoa(unescape(encodeURIComponent(fullPayload)));
    window.location.href = 'rawbt:base64,' + base64;
  }

  function printOrderRawBT(order) {
    if (!isMaster()) return;
    const escPosData = buildEscPosReceipt(order);
    sendToRawBT(escPosData);
  }

  function testPrint() {
    if (!isMaster()) {
      alert('Apenas o aparelho MASTER imprime diretamente na Tomate MTI-773.');
      return;
    }
    const dummyOrder = {
      number: 999,
      date: '',
      customer: 'MESA 01',
      items: [
        { qty: 2, name: 'ESPETINHO CARNE', subtotal: 24.00 },
        { qty: 1, name: 'CERVEJA LATA', subtotal: 7.00 }
      ],
      total: 31.00,
      splitCount: 1,
      perPerson: 31.00,
      payments: [{ method: 'PIX', amount: 31.00 }]
    };
    printOrderRawBT(dummyOrder);
  }

  function handleImageUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = function(e) {
      const img = new Image();
      img.onload = function() {
        const canvas = document.createElement('canvas');
        const maxW = 300;
        const scale = maxW / img.width;
        canvas.width = maxW;
        canvas.height = img.height * scale;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        uploadedBase64 = canvas.toDataURL('image/jpeg', 0.7);
        const prev = document.getElementById('imgPreview');
        prev.src = uploadedBase64;
        prev.style.display = 'block';
      };
      img.src = e.target.result;
    };
    reader.readAsDataURL(file);
  }

  function saveNewProduct() {
    const name = document.getElementById('newProdName').value.trim();
    const price = parseFloat(document.getElementById('newProdPrice').value);
    const category = document.getElementById('newProdCat').value.trim() || 'Geral';

    if (!name || isNaN(price)) {
      alert('Preencha o nome e o preço do produto.');
      return;
    }

    products.push({
      id: Date.now().toString(),
      name,
      price,
      category,
      emoji: '🍽️',
      img: uploadedBase64
    });

    saveState();
    document.getElementById('newProdName').value = '';
    document.getElementById('newProdPrice').value = '';
    document.getElementById('newProdCat').value = '';
    document.getElementById('newProdImg').value = '';
    document.getElementById('imgPreview').style.display = 'none';
    uploadedBase64 = '';

    renderCategories();
    renderProducts();
    renderManageProducts();
    alert('Produto salvo!');
  }

  function deleteProduct(id) {
    if (!confirm('Excluir este produto?')) return;
    products = products.filter(p => p.id !== id);
    saveState();
    renderCategories();
    renderProducts();
    renderManageProducts();
  }

  function renderManageProducts() {
    const list = document.getElementById('manageProductList');
    list.innerHTML = products.map(p => `
      <div class="cart-item-row">
        <div>
          <strong>${p.name}</strong> <small style="color:var(--muted)">(${p.category})</small><br>
          <span style="color:var(--primary-dark); font-weight:700;">${formatMoney(p.price)}</span>
        </div>
        <button onclick="deleteProduct('${p.id}')" style="background:#fee2e2; color:var(--danger); border:none; padding:6px 10px; border-radius:8px; font-weight:700;">Excluir</button>
      </div>
    `).join('');
  }

  function formatPaymentsText(o) {
    if (Array.isArray(o.payments) && o.payments.length > 0) {
      return o.payments.map(p => `${p.method} ${formatMoney(p.amount)}`).join(' • ');
    }
    return o.payMethod || 'PIX';
  }

  function renderHistory() {
    if (!isMaster()) return;
    const totalSum = orders.reduce((acc, o) => acc + o.total, 0);
    document.getElementById('todayTotalDisplay').innerText = formatMoney(totalSum);

    const list = document.getElementById('historyList');
    if (orders.length === 0) {
      list.innerHTML = '<p style="color:var(--muted); text-align:center;">Nenhum pedido finalizado ainda.</p>';
      return;
    }

    list.innerHTML = orders.map((o, idx) => `
      <div class="hist-item">
        <div style="display:flex; justify-content:space-between;">
          <strong>Pedido #${o.number} ${o.customer ? '• ' + o.customer : ''}</strong>
          <strong style="color:var(--success);">${formatMoney(o.total)}</strong>
        </div>
        <div style="font-size:12px; color:var(--muted); margin:3px 0;">
          ${o.date} • ${formatPaymentsText(o)} ${o.splitCount > 1 ? `(Dividido ${o.splitCount}x de ${formatMoney(o.perPerson)})` : ''}
        </div>
        <div style="font-size:13px; margin-top:4px;">
          ${o.items.map(i => `${i.qty}x ${i.name}`).join(', ')}
        </div>
        <button class="reprint-btn" onclick="reprintOrder(${idx})">🖨️ Reimprimir no RawBT</button>
      </div>
    `).join('');
  }

  function reprintOrder(idx) {
    printOrderRawBT(orders[idx]);
  }

  function clearHistory() {
    if (!isMaster()) return;
    if (!confirm('Apagar todo o histórico de pedidos?')) return;
    orders = [];
    saveState();
    renderHistory();
  }

  loadConfigUI();
  renderCategories();
  renderProducts();

  document.querySelectorAll('#view-printer input, #view-printer select').forEach(el => {
    el.addEventListener('input', () => saveConfig(false));
    el.addEventListener('change', () => saveConfig(false));
  });

</script>
</body>
</html>
