<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dolphin Trainer — Prancheta Digital & Gestão de Franquias</title>

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Firebase SDK (v11.6.1 Modular) -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
      getAuth,
      GoogleAuthProvider,
      signInWithPopup,
      signInWithRedirect,
      getRedirectResult,
      signInAnonymously,
      signInWithCustomToken,
      onAuthStateChanged,
      signOut
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
      getFirestore,
      doc,
      getDoc,
      setDoc,
      updateDoc,
      deleteDoc,
      onSnapshot,
      collection
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // Configuração Firebase fornecida no prompt
    const providedConfig = {
      apiKey: "AIzaSyD-iuERHA_x1f69smJXh7b8wTLO1zTadIU",
      authDomain: "powfitpro-d8577.firebaseapp.com",
      projectId: "powfitpro-d8577",
      storageBucket: "powfitpro-d8577.firebasestorage.app",
      messagingSenderId: "651381183985",
      appId: "1:651381183985:web:9a425692372a9d67d9e050"
    };

    const firebaseConfig = (typeof __firebase_config !== "undefined" && __firebase_config)
      ? JSON.parse(__firebase_config)
      : providedConfig;

    const appId = (typeof __app_id !== "undefined" && __app_id)
      ? __app_id
      : "dolphin-trainer-powfitpro";

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);
    const googleProvider = new GoogleAuthProvider();
    googleProvider.setCustomParameters({ prompt: "select_account" });

    // Expor API Firebase para o script principal
    window.DolphinFirebase = {
      appId,
      auth,
      db,
      googleProvider,
      signInWithPopup,
      signInWithRedirect,
      getRedirectResult,
      signInAnonymously,
      signInWithCustomToken,
      onAuthStateChanged,
      signOut,
      doc,
      getDoc,
      setDoc,
      updateDoc,
      deleteDoc,
      onSnapshot,
      collection
    };

    window.dispatchEvent(new Event("dolphin:firebase-ready"));
  </script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            dolphin: {
              yellow: '#FACC15',
              amber: '#EAB308',
              dark: '#09090B',
              surface: '#111114',
              card: '#18181D',
              border: '#27272A'
            }
          }
        }
      }
    };
  </script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    /* Tema Padrão: Amarelo e Preto (Dolphin Trainer) / Masculino Escuro Fitness */
    body.theme-masculino,
    body.theme-default {
      background-color: #09090b;
      color: #f4f4f5;
    }

    /* Tema Feminino: Rosa Moderno Elegante com detalhes Dolphin */
    body.theme-feminino {
      background-color: #fff1f5;
      color: #27121c;
    }

    body.theme-feminino .adaptive-panel {
      background-color: #ffffff !important;
      color: #27121c !important;
      border-color: #fbcfe8 !important;
      box-shadow: 0 10px 25px -5px rgba(219, 39, 119, 0.08);
    }

    body.theme-feminino .adaptive-subpanel {
      background-color: #fdf2f8 !important;
      color: #3b1426 !important;
      border-color: #f9a8d4 !important;
    }

    body.theme-feminino .adaptive-input {
      background-color: #fff9fb !important;
      color: #1f0d16 !important;
      border-color: #f472b6 !important;
    }

    body.theme-feminino .adaptive-muted {
      color: #831843 !important;
    }

    body.theme-masculino .adaptive-panel,
    body.theme-default .adaptive-panel {
      background-color: #141418;
      color: #f4f4f5;
      border-color: #27272a;
    }

    body.theme-masculino .adaptive-subpanel,
    body.theme-default .adaptive-subpanel {
      background-color: #1c1c22;
      color: #e4e4e7;
      border-color: #32323a;
    }

    body.theme-masculino .adaptive-input,
    body.theme-default .adaptive-input {
      background-color: #0d0d10;
      color: #ffffff;
      border-color: #3f3f46;
    }

    body.theme-masculino .adaptive-muted,
    body.theme-default .adaptive-muted {
      color: #a1a1aa;
    }

    /* Garantia explícita para itens do histórico e listas */
    .history-card-item {
      opacity: 1 !important;
      visibility: visible !important;
    }

    .history-card-title {
      opacity: 1 !important;
      visibility: visible !important;
    }

    /* Área de impressão oculta na tela normal */
    #print-sheet-container {
      display: none;
    }

    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm 10mm 12mm 10mm;
      }

      html, body {
        background: #ffffff !important;
        color: #000000 !important;
        width: 100% !important;
        height: auto !important;
        overflow: visible !important;
        margin: 0 !important;
        padding: 0 !important;
      }

      .no-print,
      #app-shell,
      #toast-container,
      #custom-modal-backdrop {
        display: none !important;
      }

      #print-sheet-container {
        display: block !important;
        width: 100% !important;
        background: #ffffff !important;
        color: #111111 !important;
        font-family: 'Inter', Arial, sans-serif !important;
        font-size: 10pt !important;
        line-height: 1.38 !important;
      }

      .print-avoid-break {
        break-inside: avoid;
        page-break-inside: avoid;
      }

      .print-table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 4px;
        margin-bottom: 10px;
      }

      .print-table th,
      .print-table td {
        border: 1px solid #333333;
        padding: 5px 7px;
        text-align: left;
        vertical-align: top;
        color: #111111;
      }

      .print-table th {
        background-color: #facc15 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
        font-weight: 800;
        font-size: 9pt;
        text-transform: uppercase;
      }

      .print-banner-yellow {
        background-color: #facc15 !important;
        color: #09090b !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }

      .print-banner-dark {
        background-color: #111114 !important;
        color: #facc15 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
    }
  </style>
</head>
<body class="theme-masculino">

  <!-- Container de Notificações (Toast) -->
  <div id="toast-container" class="no-print fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-3 sm:px-0"></div>

  <!-- Modal Customizado (Sem alert() ou confirm()) -->
  <div id="custom-modal-backdrop" class="no-print hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-xs flex items-center justify-center p-4">
    <div id="custom-modal-box" class="w-full max-w-md rounded-2xl border border-yellow-400/40 bg-zinc-900 text-zinc-100 p-6 shadow-2xl">
      <h3 id="custom-modal-title" class="text-lg font-extrabold text-yellow-400 mb-2">Confirmação</h3>
      <p id="custom-modal-message" class="text-sm text-zinc-300 mb-6 leading-relaxed"></p>
      <div id="custom-modal-actions" class="flex justify-end gap-3">
        <button id="custom-modal-cancel" type="button" class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-zinc-800 hover:bg-zinc-700 text-zinc-200 border border-zinc-700 transition">
          Cancelar
        </button>
        <button id="custom-modal-confirm" type="button" class="px-4 py-2.5 rounded-xl text-sm font-bold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <!-- Shell Principal da Aplicação -->
  <div id="app-shell" class="min-h-screen flex flex-col">

    <!-- Cabeçalho Superior -->
    <header class="sticky top-0 z-30 border-b border-yellow-400/30 bg-zinc-950/95 backdrop-blur-md text-white shadow-lg">
      <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
        <!-- Marca Dolphin Trainer (Amarelo e Preto) -->
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bg-yellow-400 text-zinc-950 flex items-center justify-center shadow-md shadow-yellow-400/20 shrink-0">
            <!-- SVG Golfinho Dolphin Trainer -->
            <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M18.5 3.5c-2.6 0-4.9 1.3-6.4 3.4-1.8-.4-3.8-.1-5.6.8-2.1 1.1-3.5 2.9-4.2 5.1-.2.6.3 1.2.9 1.1 1.4-.2 2.7-.1 3.9.4-1.1 1.3-1.8 2.9-2 4.7-.1.6.4 1.1 1 1 1.7-.3 3.2-1.1 4.4-2.2 1.2 1.7 3.1 2.9 5.3 3.2.6.1 1.1-.4 1-1-.3-1.8-1-3.5-2.1-4.9 1.9-1.4 3.1-3.6 3.1-6.1 0-3.2-2.6-5.9-5.8-5.9zm-.5 4.2a1 1 0 1 1 0-2 1 1 0 0 1 0 2z"/>
            </svg>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="text-lg sm:text-xl font-black tracking-tight text-yellow-400">DOLPHIN TRAINER</span>
              <span class="hidden sm:inline-block px-2 py-0.5 text-[10px] font-extrabold uppercase tracking-wider rounded-full bg-yellow-400/15 text-yellow-300 border border-yellow-400/30">
                Prancheta Digital
              </span>
            </div>
            <p id="header-context-bar" class="text-xs text-zinc-400 truncate max-w-[240px] sm:max-w-md">
              Rede não configurada • Selecione sua unidade e treinador
            </p>
          </div>
        </div>

        <!-- Controles de Navegação e Conta Google -->
        <div class="flex items-center gap-2 sm:gap-3 flex-wrap">
          <nav class="flex items-center gap-1.5 bg-zinc-900 p-1 rounded-xl border border-zinc-800">
            <button id="nav-btn-workout" type="button" class="nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-yellow-400 text-zinc-950 transition">
              Ficha de Treino
            </button>
            <button id="nav-btn-admin" type="button" class="nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-zinc-300 hover:text-yellow-300 transition">
              Rede, Equipe &amp; Relatórios
            </button>
          </nav>

          <!-- Status do Usuário / Login Google -->
          <div id="auth-status-panel" class="flex items-center gap-2">
            <div id="user-badge" class="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-xl bg-zinc-900 border border-zinc-800 text-xs">
              <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
              <span id="user-email-label" class="text-zinc-200 font-medium max-w-[160px] truncate">Nuvem ativa</span>
            </div>
            <button id="btn-google-login" type="button" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 flex items-center gap-2 shadow transition">
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="currentColor">
                <path d="M21.35 11.1h-9.17v2.73h6.51c-.33 3.81-3.5 5.44-6.5 5.44C8.36 19.27 5 16.25 5 12c0-4.1 3.2-7.27 7.2-7.27 3.09 0 4.9 1.97 4.9 1.97L19 4.72S16.56 2 12.1 2C6.42 2 2.05 6.62 2.05 12c0 5.38 4.43 10 10.14 10 5.04 0 9.16-3.66 9.16-9.85 0-.83-.1-1.05-.1-1.05z"/>
              </svg>
              <span id="btn-google-login-text">Entrar com Google</span>
            </button>
            <button id="btn-google-logout" type="button" class="hidden px-3 py-2 rounded-xl text-xs font-semibold bg-zinc-800 hover:bg-zinc-700 text-zinc-300 border border-zinc-700 transition">
              Sair
            </button>
          </div>
        </div>
      </div>
    </header>

    <!-- Faixa de Identificação do Membro Ativo & Ações Rápidas -->
    <section class="no-print border-b border-yellow-400/20 bg-zinc-900/90 text-zinc-100">
      <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 flex-1">
          <!-- Rede -->
          <div>
            <label for="active-network-select" class="block text-[11px] font-bold uppercase tracking-wider text-yellow-400 mb-1">
              1. Rede de Franquias
            </label>
            <select id="active-network-select" class="w-full rounded-xl bg-zinc-950 border border-zinc-700 text-white text-xs sm:text-sm px-3 py-2 focus:border-yellow-400 focus:outline-none">
              <option value="">Carregando redes...</option>
            </select>
          </div>

          <!-- Unidade -->
          <div>
            <label for="active-unit-select" class="block text-[11px] font-bold uppercase tracking-wider text-yellow-400 mb-1">
              2. Unidade / Franquia
            </label>
            <select id="active-unit-select" class="w-full rounded-xl bg-zinc-950 border border-zinc-700 text-white text-xs sm:text-sm px-3 py-2 focus:border-yellow-400 focus:outline-none">
              <option value="">Selecione a unidade</option>
            </select>
          </div>

          <!-- Membro / Profissional -->
          <div>
            <label for="active-member-select" class="block text-[11px] font-bold uppercase tracking-wider text-yellow-400 mb-1">
              3. Membro (Assinatura da Ficha)
            </label>
            <select id="active-member-select" class="w-full rounded-xl bg-zinc-950 border border-zinc-700 text-white text-xs sm:text-sm px-3 py-2 focus:border-yellow-400 focus:outline-none">
              <option value="">Selecione o profissional</option>
            </select>
          </div>
        </div>

        <!-- Resumo do Profissional Selecionado -->
        <div id="active-member-pill" class="rounded-xl bg-zinc-950 border border-yellow-400/30 px-3.5 py-2 text-xs flex items-center justify-between lg:justify-start gap-3">
          <div>
            <div id="pill-member-name" class="font-bold text-yellow-300">Nenhum membro selecionado</div>
            <div id="pill-member-role" class="text-zinc-400 text-[11px]">Cadastre ou selecione na aba Rede, Equipe &amp; Relatórios</div>
          </div>
          <button id="btn-quick-new-sheet" type="button" class="px-3 py-2 rounded-xl bg-yellow-400 hover:bg-yellow-300 text-zinc-950 font-extrabold text-xs whitespace-nowrap transition">
            + Nova Ficha
          </button>
        </div>
      </div>
    </section>

    <!-- Conteúdo Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-6 space-y-6">

      <!-- ===================================================================== -->
      <!-- ABA 1: MONTAGEM MANUAL DA FICHA DE TREINO + HISTÓRICO NA NUVEM       -->
      <!-- ===================================================================== -->
      <div id="view-workout" class="space-y-6">

        <!-- Aviso de Prancheta 100% Manual -->
        <div class="adaptive-panel rounded-2xl border p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-start gap-3">
            <span class="px-2.5 py-1 rounded-lg bg-yellow-400 text-zinc-950 font-black text-xs shrink-0 mt-0.5">
              MODO MANUAL
            </span>
            <div>
              <h1 class="text-base sm:text-lg font-extrabold">
                Prancheta Digital de Treino — Dolphin Trainer
              </h1>
              <p class="adaptive-muted text-xs sm:text-sm">
                Montagem 100% manual pelo profissional. Nenhuma geração automática, bloqueio ou alteração forçada de exercícios.
              </p>
            </div>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <span id="editing-mode-badge" class="hidden px-3 py-1.5 rounded-xl text-xs font-extrabold bg-amber-500/20 text-amber-300 border border-amber-400/50">
              Editando ficha salva
            </span>
            <button id="btn-save-only" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-zinc-800 hover:bg-zinc-700 text-yellow-300 border border-yellow-400/40 transition">
              Salvar na Nuvem
            </button>
            <button id="btn-save-and-print" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 shadow-md transition">
              Salvar e Imprimir Ficha
            </button>
          </div>
        </div>

        <!-- Grid Superior: Dados do Aluno + Objetivo + Estado de Saúde -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

          <!-- Coluna Esquerda (7 cols): Dados do Aluno e Objetivo -->
          <div class="lg:col-span-7 adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-5">
            <div class="flex items-center justify-between border-b border-zinc-700/40 pb-3">
              <h2 class="text-base sm:text-lg font-extrabold flex items-center gap-2">
                <span class="w-2.5 h-6 rounded-full bg-yellow-400 inline-block"></span>
                Cadastro do Aluno e Objetivo
              </h2>
              <span class="text-xs adaptive-muted">Tema dinâmico por gênero</span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
              <div class="sm:col-span-2">
                <label for="student-name" class="block text-xs font-bold uppercase tracking-wide mb-1">Nome do Aluno *</label>
                <input id="student-name" type="text" placeholder="Ex: Marina Oliveira" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <div>
                <label for="student-age" class="block text-xs font-bold uppercase tracking-wide mb-1">Idade</label>
                <input id="student-age" type="number" min="5" max="110" placeholder="Ex: 28" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <div>
                <label for="student-gender" class="block text-xs font-bold uppercase tracking-wide mb-1">Gênero</label>
                <select id="student-gender" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                  <option value="Masculino">Masculino (Escuro Fitness)</option>
                  <option value="Feminino">Feminino (Rosa Moderno Elegante)</option>
                </select>
              </div>

              <div>
                <label for="student-weight" class="block text-xs font-bold uppercase tracking-wide mb-1">Peso (kg) <span class="font-normal opacity-70">(Opc.)</span></label>
                <input id="student-weight" type="number" step="0.1" min="20" max="350" placeholder="Ex: 72.5" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <div>
                <label for="student-height" class="block text-xs font-bold uppercase tracking-wide mb-1">Altura (m) <span class="font-normal opacity-70">(Opc.)</span></label>
                <input id="student-height" type="number" step="0.01" min="0.80" max="2.50" placeholder="Ex: 1.70" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <div>
                <label for="student-level" class="block text-xs font-bold uppercase tracking-wide mb-1">Nível</label>
                <select id="student-level" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400">
                  <option value="Iniciante">Iniciante</option>
                  <option value="Intermediário">Intermediário</option>
                  <option value="Avançado">Avançado</option>
                </select>
              </div>

              <div>
                <label for="student-frequency" class="block text-xs font-bold uppercase tracking-wide mb-1">Frequência Semanal</label>
                <select id="student-frequency" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400">
                  <option value="3 dias">3 dias</option>
                  <option value="5 dias">5 dias</option>
                  <option value="6 dias">6 dias</option>
                  <option value="Personalizado">Personalizado</option>
                </select>
              </div>
            </div>

            <!-- Campo Personalizado de Frequência (quando selecionado) -->
            <div id="custom-frequency-wrapper" class="hidden">
              <label for="student-frequency-custom" class="block text-xs font-bold uppercase tracking-wide mb-1">
                Detalhar Frequência Personalizada
              </label>
              <input id="student-frequency-custom" type="text" placeholder="Ex: 4 dias (Seg, Ter, Qui, Sex) + cardio leve sábados" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
            </div>

            <!-- Cálculo Automático de IMC -->
            <div id="imc-display-box" class="adaptive-subpanel rounded-xl border p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-yellow-500">IMC Calculado Automaticamente:</span>
                <span id="imc-value-text" class="ml-2 text-base font-black">—</span>
              </div>
              <span id="imc-status-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-zinc-700/40 border border-zinc-500/30">
                Informe peso e altura (opcional)
              </span>
            </div>

            <!-- Objetivo + Texto Informativo Automático (Não altera o treino) -->
            <div class="space-y-2.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="student-goal" class="block text-xs font-bold uppercase tracking-wide mb-1">Objetivo do Aluno</label>
                  <select id="student-goal" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                    <option value="Emagrecimento">Emagrecimento</option>
                    <option value="Hipertrofia">Hipertrofia</option>
                    <option value="Definição">Definição</option>
                    <option value="Condicionamento">Condicionamento</option>
                    <option value="Resistência">Resistência</option>
                    <option value="Força">Força</option>
                    <option value="Reabilitação">Reabilitação</option>
                    <option value="Saúde geral">Saúde geral</option>
                  </select>
                </div>

                <div>
                  <label for="sheet-validity" class="block text-xs font-bold uppercase tracking-wide mb-1">Validade da Ficha</label>
                  <select id="sheet-validity" class="adaptive-input w-full rounded-xl border px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                    <option value="15">15 dias</option>
                    <option value="30" selected>30 dias</option>
                    <option value="60">60 dias</option>
                    <option value="90">90 dias</option>
                  </select>
                </div>
              </div>

              <div class="adaptive-subpanel rounded-xl border p-3.5">
                <div class="text-[11px] font-bold uppercase tracking-wider text-yellow-500 mb-1">
                  Diretriz Informativa do Objetivo (Não altera o treino montado)
                </div>
                <p id="goal-info-text" class="text-xs sm:text-sm leading-relaxed"></p>
              </div>
            </div>
          </div>

          <!-- Coluna Direita (5 cols): Estado de Saúde (Multi-Seleção conforme Categoria) -->
          <div class="lg:col-span-5 adaptive-panel rounded-2xl border p-4 sm:p-6 flex flex-col justify-between space-y-4">
            <div class="space-y-3">
              <div class="flex items-center justify-between border-b border-zinc-700/40 pb-3">
                <div>
                  <h2 class="text-base sm:text-lg font-extrabold flex items-center gap-2">
                    <span class="w-2.5 h-6 rounded-full bg-yellow-400 inline-block"></span>
                    Estado de Saúde
                  </h2>
                  <p id="health-category-caption" class="adaptive-muted text-xs mt-0.5">
                    Multi-seleção • Textos gerados para impressão
                  </p>
                </div>
                <button id="btn-clear-health" type="button" class="text-xs font-bold text-yellow-500 hover:underline">
                  Limpar
                </button>
              </div>

              <div id="health-conditions-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-72 overflow-y-auto pr-1"></div>
            </div>

            <div class="adaptive-subpanel rounded-xl border p-3.5 space-y-2 max-h-44 overflow-y-auto">
              <div class="text-[11px] font-bold uppercase tracking-wider text-yellow-500">
                Prévia dos Textos de Saúde na Ficha
              </div>
              <div id="health-preview-box" class="text-xs space-y-1.5">
                <p class="adaptive-muted">Nenhuma condição de saúde selecionada.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Seção 6: Banco de Exercícios + Montagem 100% Manual com Abas de Treino -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

          <!-- Banco de Exercícios (5 cols) -->
          <div class="lg:col-span-5 adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
            <div class="flex items-center justify-between border-b border-zinc-700/40 pb-3">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold flex items-center gap-2">
                  <span class="w-2.5 h-6 rounded-full bg-yellow-400 inline-block"></span>
                  Banco de Exercícios
                </h2>
                <p class="adaptive-muted text-xs">Selecione um ou vários e adicione à aba ativa</p>
              </div>
            </div>

            <!-- Filtro por Grupo Muscular & Busca -->
            <div class="space-y-2.5">
              <select id="exercise-group-filter" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                <option value="ALL">Todos os Grupos Musculares</option>
                <option value="🔥 PEITO">🔥 PEITO</option>
                <option value="🦍 COSTAS">🦍 COSTAS</option>
                <option value="🦵 PERNAS">🦵 PERNAS</option>
                <option value="💪 BRAÇOS (Bíceps)">💪 BRAÇOS (Bíceps)</option>
                <option value="💪 BRAÇOS (Tríceps)">💪 BRAÇOS (Tríceps)</option>
                <option value="🪨 OMBROS">🪨 OMBROS</option>
                <option value="🧠 ABDÔMEN">🧠 ABDÔMEN</option>
                <option value="🫀 CARDIO">🫀 CARDIO</option>
              </select>

              <input id="exercise-search-input" type="text" placeholder="Buscar exercício pelo nome..." class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
            </div>

            <!-- Lista de Seleção Múltipla -->
            <div id="exercise-catalog-list" class="border border-zinc-700/40 rounded-xl p-2 max-h-80 overflow-y-auto space-y-1.5"></div>

            <div class="flex items-center justify-between gap-2 pt-1">
              <span id="selected-exercises-count" class="text-xs font-bold text-yellow-500">
                0 selecionados
              </span>
              <button id="btn-add-selected-exercises" type="button" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                + Adicionar Selecionados
              </button>
            </div>

            <!-- Cadastrar Exercício Personalizado na Nuvem -->
            <div class="adaptive-subpanel rounded-xl border p-3.5 space-y-2.5 mt-3">
              <div class="text-xs font-extrabold uppercase tracking-wider text-yellow-500">
                Novo Exercício Personalizado (Salvo na Nuvem)
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <input id="custom-ex-name" type="text" placeholder="Nome do exercício" class="adaptive-input rounded-xl border px-3 py-2 text-xs focus:outline-none focus:ring-2 focus:ring-yellow-400" />
                <select id="custom-ex-group" class="adaptive-input rounded-xl border px-3 py-2 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                  <option value="🔥 PEITO">🔥 PEITO</option>
                  <option value="🦍 COSTAS">🦍 COSTAS</option>
                  <option value="🦵 PERNAS">🦵 PERNAS</option>
                  <option value="💪 BRAÇOS (Bíceps)">💪 BRAÇOS (Bíceps)</option>
                  <option value="💪 BRAÇOS (Tríceps)">💪 BRAÇOS (Tríceps)</option>
                  <option value="🪨 OMBROS">🪨 OMBROS</option>
                  <option value="🧠 ABDÔMEN">🧠 ABDÔMEN</option>
                  <option value="🫀 CARDIO">🫀 CARDIO</option>
                </select>
              </div>
              <button id="btn-create-custom-exercise" type="button" class="w-full py-2 rounded-xl text-xs font-extrabold bg-zinc-800 hover:bg-zinc-700 text-yellow-300 border border-yellow-400/40 transition">
                Salvar Exercício na Base do Usuário
              </button>
            </div>
          </div>

          <!-- Prancheta de Montagem por Seções / Dias de Treino (7 cols) -->
          <div class="lg:col-span-7 adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-zinc-700/40 pb-3">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold flex items-center gap-2">
                  <span class="w-2.5 h-6 rounded-full bg-yellow-400 inline-block"></span>
                  Planilha de Treino (Manual)
                </h2>
                <p class="adaptive-muted text-xs">Crie abas como "Treino Segunda", "Treino Terça", reordene, duplique ou edite</p>
              </div>

              <div class="flex items-center gap-2">
                <input id="new-day-tab-name" type="text" placeholder="Ex: Treino Quarta" class="adaptive-input rounded-xl border px-3 py-1.5 text-xs sm:text-sm w-36 sm:w-44 focus:outline-none focus:ring-2 focus:ring-yellow-400" />
                <button id="btn-add-day-tab" type="button" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 whitespace-nowrap transition">
                  + Nova Aba
                </button>
              </div>
            </div>

            <!-- Abas dos Treinos (Treino Segunda, Treino Terça, etc.) -->
            <div id="workout-day-tabs" class="flex items-center gap-2 flex-wrap"></div>

            <!-- Barra de Controle da Aba Ativa -->
            <div class="adaptive-subpanel rounded-xl border p-3 flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2 flex-wrap">
                <label for="active-day-title-input" class="text-xs font-bold uppercase text-yellow-500">Título da Aba:</label>
                <input id="active-day-title-input" type="text" class="adaptive-input rounded-lg border px-2.5 py-1 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>
              <div class="flex items-center gap-2">
                <button id="btn-add-blank-row" type="button" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-zinc-800 hover:bg-zinc-700 text-zinc-100 border border-zinc-600 transition">
                  + Linha em Branco
                </button>
                <button id="btn-delete-day-tab" type="button" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-rose-950/70 hover:bg-rose-900 text-rose-200 border border-rose-700/50 transition">
                  Excluir Aba
                </button>
              </div>
            </div>

            <!-- Tabela de Exercícios: Exercício | Séries | Reps | Observações -->
            <div class="overflow-x-auto rounded-xl border border-zinc-700/40">
              <table class="w-full text-left border-collapse min-w-[640px]">
                <thead>
                  <tr class="bg-yellow-400 text-zinc-950 text-xs font-black uppercase">
                    <th class="py-2.5 px-3">Exercício</th>
                    <th class="py-2.5 px-2 w-24">Séries</th>
                    <th class="py-2.5 px-2 w-28">Reps</th>
                    <th class="py-2.5 px-3">Observações / Técnica</th>
                    <th class="py-2.5 px-2 w-32 text-center">Ações</th>
                  </tr>
                </thead>
                <tbody id="workout-rows-tbody" class="divide-y divide-zinc-700/30 text-xs sm:text-sm"></tbody>
              </table>
            </div>

            <!-- Recomendações Manuais do Profissional -->
            <div class="space-y-1.5 pt-2">
              <label for="manual-recommendations" class="block text-xs font-extrabold uppercase tracking-wider text-yellow-500">
                Recomendações Manuais (Hidratação, Descanso, Cuidados, Intensidade)
              </label>
              <textarea id="manual-recommendations" rows="3" placeholder="Escreva aqui orientações livres sobre hidratação, descanso entre séries, cadência, cuidados ou intensidade..." class="adaptive-input w-full rounded-xl border p-3 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400"></textarea>
            </div>
          </div>
        </div>

        <!-- =================================================================== -->
        <!-- HISTÓRICO DE FICHAS NA NUVEM (CORRIGIDO E SEMPRE VISÍVEL)           -->
        <!-- =================================================================== -->
        <section class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-zinc-700/40 pb-3">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold flex items-center gap-2">
                <span class="w-2.5 h-6 rounded-full bg-yellow-400 inline-block"></span>
                Histórico de Fichas Salvas na Nuvem
              </h2>
              <p class="adaptive-muted text-xs">
                Todas as fichas gravadas com assinatura do profissional, validade monitorada, edição e impressão instantânea
              </p>
            </div>
            <div class="flex items-center gap-2 flex-wrap">
              <input id="history-search-input" type="text" placeholder="Buscar aluno ou profissional..." class="adaptive-input rounded-xl border px-3.5 py-2 text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              <select id="history-validity-filter" class="adaptive-input rounded-xl border px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                <option value="ALL">Todas as fichas</option>
                <option value="VALID">Dentro da validade</option>
                <option value="EXPIRED">Validade vencida</option>
              </select>
            </div>
          </div>

          <div id="saved-sheets-list" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
        </section>
      </div>

      <!-- ===================================================================== -->
      <!-- ABA 2: REDE, UNIDADES, MEMBROS & RELATÓRIO DE PRODUTIVIDADE MENSAL  -->
      <!-- ===================================================================== -->
      <div id="view-admin" class="hidden space-y-6">

        <!-- Hierarquia Estrita: 1º Rede -> 2º Unidades -> 3º Membros -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">

          <!-- Etapa 1: Cadastro da Rede -->
          <div class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
            <div class="border-b border-zinc-700/40 pb-3">
              <span class="text-[11px] font-black uppercase tracking-wider text-yellow-400">Etapa 1 • Hierarquia</span>
              <h2 class="text-lg font-extrabold mt-0.5">Cadastro da Rede</h2>
            </div>

            <form id="form-create-network" class="space-y-3">
              <div>
                <label for="network-name-input" class="block text-xs font-bold uppercase mb-1">Nome da Rede</label>
                <input id="network-name-input" type="text" placeholder="Ex: Power Fitness" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                Salvar / Adicionar Rede
              </button>
            </form>

            <div class="space-y-2 pt-2">
              <div class="text-xs font-bold uppercase adaptive-muted">Redes Cadastradas</div>
              <div id="admin-networks-list" class="space-y-2 max-h-60 overflow-y-auto"></div>
            </div>
          </div>

          <!-- Etapa 2: Unidades da Rede -->
          <div class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
            <div class="border-b border-zinc-700/40 pb-3">
              <span class="text-[11px] font-black uppercase tracking-wider text-yellow-400">Etapa 2 • Expansão</span>
              <h2 class="text-lg font-extrabold mt-0.5">Unidades da Rede</h2>
            </div>

            <form id="form-create-unit" class="space-y-3">
              <div>
                <label for="unit-network-select" class="block text-xs font-bold uppercase mb-1">Rede Vinculada</label>
                <select id="unit-network-select" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400"></select>
              </div>
              <div>
                <label for="unit-name-input" class="block text-xs font-bold uppercase mb-1">Nome da Unidade</label>
                <input id="unit-name-input" type="text" placeholder="Ex: Unidade Centro / Pipa" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label for="unit-city-input" class="block text-xs font-bold uppercase mb-1">Cidade</label>
                  <input id="unit-city-input" type="text" placeholder="Ex: Natal" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
                </div>
                <div>
                  <label for="unit-uf-input" class="block text-xs font-bold uppercase mb-1">UF</label>
                  <input id="unit-uf-input" type="text" maxlength="2" placeholder="RN" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm uppercase focus:outline-none focus:ring-2 focus:ring-yellow-400" />
                </div>
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                Adicionar Unidade
              </button>
            </form>

            <div class="space-y-2 pt-2">
              <div class="text-xs font-bold uppercase adaptive-muted">Clique numa Unidade para ver a Equipe</div>
              <div id="admin-units-list" class="space-y-2 max-h-60 overflow-y-auto"></div>
            </div>
          </div>

          <!-- Etapa 3: Cadastro de Membros da Unidade -->
          <div class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
            <div class="border-b border-zinc-700/40 pb-3">
              <span class="text-[11px] font-black uppercase tracking-wider text-yellow-400">Etapa 3 • Equipe Técnica</span>
              <h2 class="text-lg font-extrabold mt-0.5">Cadastro de Membro</h2>
            </div>

            <form id="form-create-member" class="space-y-3">
              <div>
                <label for="member-unit-select" class="block text-xs font-bold uppercase mb-1">Unidade do Membro *</label>
                <select id="member-unit-select" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400"></select>
              </div>

              <div>
                <label for="member-name-input" class="block text-xs font-bold uppercase mb-1">Nome Completo *</label>
                <input id="member-name-input" type="text" placeholder="Ex: Ricardo Alves" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label for="member-cpf-input" class="block text-xs font-bold uppercase mb-1">CPF *</label>
                  <input id="member-cpf-input" type="text" placeholder="000.000.000-00" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
                </div>
                <div>
                  <label for="member-uf-input" class="block text-xs font-bold uppercase mb-1">Estado (UF) *</label>
                  <select id="member-uf-input" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                    <option value="AC">AC</option><option value="AL">AL</option><option value="AP">AP</option><option value="AM">AM</option>
                    <option value="BA">BA</option><option value="CE">CE</option><option value="DF">DF</option><option value="ES">ES</option>
                    <option value="GO">GO</option><option value="MA">MA</option><option value="MT">MT</option><option value="MS">MS</option>
                    <option value="MG">MG</option><option value="PA">PA</option><option value="PB">PB</option><option value="PR">PR</option>
                    <option value="PE">PE</option><option value="PI">PI</option><option value="RJ">RJ</option><option value="RN" selected>RN</option>
                    <option value="RS">RS</option><option value="RO">RO</option><option value="RR">RR</option><option value="SC">SC</option>
                    <option value="SP">SP</option><option value="SE">SE</option><option value="TO">TO</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="member-role-select" class="block text-xs font-bold uppercase mb-1">Categoria de Atuação *</label>
                <select id="member-role-select" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-yellow-400">
                  <option value="PEF">Profissional de Educação Física (PEF)</option>
                  <option value="TE">Treinador Esportivo (TE)</option>
                </select>
              </div>

              <!-- CREF exibido SOMENTE se a categoria for PEF -->
              <div id="member-cref-wrapper">
                <label for="member-cref-input" class="block text-xs font-bold uppercase mb-1">CREF *</label>
                <input id="member-cref-input" type="text" placeholder="Ex: 004512-G/RN" class="adaptive-input w-full rounded-xl border px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>

              <button type="submit" class="w-full py-2.5 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                Cadastrar Membro na Unidade
              </button>
            </form>
          </div>
        </div>

        <!-- Equipe da Unidade Selecionada -->
        <div class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-zinc-700/40 pb-3">
            <div>
              <h3 id="selected-unit-team-title" class="text-base sm:text-lg font-extrabold">
                Equipe da Unidade Selecionada
              </h3>
              <p class="adaptive-muted text-xs">
                Selecione um membro para atuar na prancheta ou remova membros se necessário
              </p>
            </div>
          </div>
          <div id="unit-members-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3"></div>
        </div>

        <!-- Relatório de Produtividade Mensal por Unidade e Membro -->
        <div class="adaptive-panel rounded-2xl border p-4 sm:p-6 space-y-4">
          <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-zinc-700/40 pb-4">
            <div>
              <span class="text-[11px] font-black uppercase tracking-wider text-yellow-400">Gestão &amp; Auditoria</span>
              <h3 class="text-lg font-extrabold">Relatório de Produtividade Mensal</h3>
              <p class="adaptive-muted text-xs">
                Mostra o total de fichas emitidas na unidade e a produtividade individual de cada membro no mês
              </p>
            </div>

            <div class="flex flex-wrap items-center gap-2.5">
              <div>
                <label for="report-month-input" class="sr-only">Mês de Referência</label>
                <input id="report-month-input" type="month" class="adaptive-input rounded-xl border px-3 py-2 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-yellow-400" />
              </div>
              <div>
                <label for="report-unit-select" class="sr-only">Unidade do Relatório</label>
                <select id="report-unit-select" class="adaptive-input rounded-xl border px-3 py-2 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-yellow-400"></select>
              </div>
              <button id="btn-print-productivity-report" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                Imprimir Relatório
              </button>
            </div>
          </div>

          <div id="productivity-report-card" class="adaptive-subpanel rounded-2xl border p-4 sm:p-5 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <div id="report-unit-heading" class="text-base font-extrabold text-yellow-500">Unidade</div>
                <div id="report-period-heading" class="text-xs adaptive-muted">Período</div>
              </div>
              <div class="px-4 py-2 rounded-xl bg-yellow-400 text-zinc-950 font-black text-sm">
                Total da Unidade: <span id="report-unit-total">0</span> fichas
              </div>
            </div>

            <div id="report-members-breakdown" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3"></div>
          </div>
        </div>
      </div>
    </main>
  </div>

  <!-- ======================================================================= -->
  <!-- CONTAINER EXCLUSIVO PARA IMPRESSÃO A4 (FICHA OU RELATÓRIO)            -->
  <!-- ======================================================================= -->
  <div id="print-sheet-container"></div>

  <!-- ======================================================================= -->
  <!-- LÓGICA PRINCIPAL (VANILLA JS + FIRESTORE + IMPRESSÃO A4)              -->
  <!-- ======================================================================= -->
  <script>
    (function () {
      "use strict";

      // -----------------------------------------------------------------------
      // 1. BANCO NATIVO DE EXERCÍCIOS (EXATAMENTE CONFORME PROMPT)
      // -----------------------------------------------------------------------
      const NATIVE_EXERCISES_BY_GROUP = {
        "🔥 PEITO": [
          "Supino Reto",
          "Supino Inclinado",
          "Supino Inclinado com Halteres",
          "Supino Fechado com Halteres",
          "Cross Over",
          "Cross Over Alto",
          "Cross Over Baixo",
          "Crucifixo Reto",
          "Crucifixo Inclinado com Halteres",
          "Crucifixo na Máquina",
          "Peck Fly",
          "Peck Fly Unilateral",
          "Pullover",
          "Flexão de Braço",
          "Flexão com Pés Elevados",
          "Flexão Explosiva"
        ],
        "🦍 COSTAS": [
          "Puxada Alta",
          "Puxada de Frente Supinada",
          "Pulldown",
          "Remada Aberta",
          "Remada Baixa",
          "Remada Curvada",
          "Remada Curvada Supinada",
          "Remada Cavalinho (T-Bar)",
          "Serrote",
          "Facepull (puxada de cima para baixo)"
        ],
        "🦵 PERNAS": [
          "Agachamento Livre",
          "Agachamento Taça",
          "Agachamento no Smith",
          "Agachamento com passada lateral",
          "Squat",
          "Hack Machine",
          "Leg 45°",
          "Leg 90°",
          "Agachamento Sumô",
          "Agachamento Sissy (Livre)",
          "Afundo",
          "Recuo",
          "Avanço",
          "Passada",
          "Búlgaro",
          "Step-up",
          "Levantamento Terra",
          "Levantamento Terra Romeno",
          "Terra Sumô",
          "Stiff",
          "Bom Dia",
          "Mesa Flexora",
          "Cadeira Flexora",
          "Elevação Pélvica no Banco",
          "Elevação Pélvica no Chão",
          "Elevação Pélvica Unilateral no Chão",
          "Extensão de Quadril (Glúteo Máximo)",
          "Extensão Cruzada (Glúteo Médio)",
          "Coice",
          "Cachorrinho",
          "Cadeira Extensora",
          "Adução",
          "Abdução",
          "Abdução Inclinada",
          "Flexão Nórdica",
          "Flexão Nórdica Invertida",
          "Panturrilha Livre",
          "Panturrilha no Leg Press",
          "Panturrilha Banco",
          "Panturrilha Squat",
          "Panturrilha Unilateral"
        ],
        "💪 BRAÇOS (Bíceps)": [
          "Rosca Direta",
          "Rosca Alternada",
          "Rosca 21",
          "Rosca Scott Barra W",
          "Rosca Scott Unilateral",
          "Rosca Scott com Halteres",
          "Rosca Martelo",
          "Rosca Cross",
          "Rosca Inversa",
          "Rosca 45°"
        ],
        "💪 BRAÇOS (Tríceps)": [
          "Triceps Pulley Unilateral",
          "Tríceps Pulley Barra",
          "Tríceps Pulley Corda",
          "Tríceps Pulley Pegada Inversa",
          "Tríceps Francês na Corda",
          "Tríceps Francês com Halter",
          "Tríceps Francês Unilateral",
          "Tríceps Cruzado Polia Dupla",
          "Tríceps Coice Unilateral",
          "Tríceps Arremesso",
          "Tríceps Testa",
          "Mergulho no Banco"
        ],
        "🪨 OMBROS": [
          "Elevação Frontal",
          "Elevação Frontal no Cross",
          "Elevação Lateral",
          "Elevação Lateral Unilateral Cross",
          "Elevação Lateral Sentado",
          "Desenvolvimento com Halteres",
          "Desenvolvimento com Barra",
          "Arnold Press",
          "Elevação Borboleta",
          "Crucifixo Inverso Sentado com Halteres",
          "Crucifixo Inverso na Polia",
          "Crucifixo Inverso Unilateral na Polia",
          "Facepull (puxada reta)",
          "Remada Alta",
          "Encolhimento (Trapézio)"
        ],
        "🧠 ABDÔMEN": [
          "Infra com Elevação de Perna",
          "Abdominal Supra",
          "Abdominal Remador",
          "Abdominal Bicicleta",
          "Abdominal Twister com Peso",
          "Prancha",
          "Prancha Lateral",
          "Trituração de Cabos em Pé",
          "Isometria na parede"
        ],
        "🫀 CARDIO": [
          "Bicicleta 10 Minutos",
          "Bicicleta 15 Minutos",
          "Bicicleta 20 Minutos",
          "Esteira 10 Minutos",
          "Esteira 15 Minutos",
          "Esteira 20 Minutos",
          "Pular Corda"
        ]
      };

      // Técnicas de intensidade manuais
      const INTENSITY_TECHNIQUES = [
        "Nenhuma",
        "Drop set",
        "Bi-set",
        "Tri-set",
        "Série gigante",
        "Rest-pause",
        "FST-7",
        "Pré-exaustão",
        "Pós-exaustão",
        "Negativa",
        "Isometria",
        "Parciais",
        "Pirâmide"
      ];

      // Textos informativos automáticos de Objetivo (não alteram o treino)
      const GOAL_DESCRIPTIONS = {
        "Emagrecimento": "Foco em déficit calórico com treinos mistos de força (manter massa magra) e aeróbicos (maior gasto).",
        "Hipertrofia": "Prioridade na progressão de carga e volume adequado. Essencial superávit calórico e descanso.",
        "Definição": "Manutenção de massa muscular enquanto reduz o percentual de gordura. Atenção estrita à dieta.",
        "Condicionamento": "Treinos com menor tempo de intervalo, circuitos e alta integração cardiopulmonar.",
        "Resistência": "Séries mais longas, cadência controlada e aprimoramento da capacidade muscular.",
        "Força": "Cargas altas, baixas repetições e intervalos de descanso maiores.",
        "Reabilitação": "Treino focado em fortalecimento específico, mobilidade e controle motor. Respeitar limites.",
        "Saúde geral": "Equilíbrio entre força, cardio e flexibilidade. O principal objetivo é a constância e bem-estar."
      };

      // Estado de Saúde conforme categoria (PEF vs TE)
      const HEALTH_CONDITIONS_PEF = [
        { key: "saudavel", label: "🟢 Saudável", text: "Saudável: Manter treinos regulares 3–5x por semana, combinando musculação e cardio. Foco em evolução e constância." },
        { key: "sedentario", label: "⚪ Sedentário", text: "Sedentário: Iniciar com treinos leves 2–3x por semana. Priorizar adaptação, técnica e evitar excesso de carga." },
        { key: "sobrepeso", label: "🟡 Sobrepeso", text: "Sobrepeso: Treinar 3–5x por semana com foco em gasto calórico. Combinar musculação e cardio moderado." },
        { key: "obesidade", label: "🔴 Obesidade", text: "Obesidade: Iniciar com exercícios de baixo impacto. Evolução gradual, priorizando saúde e segurança." },
        { key: "baixo_peso", label: "⚖️ Baixo peso", text: "Baixo peso: Foco em musculação para ganho de massa. Treinos moderados com alimentação adequada." },
        { key: "diabetes", label: "🍬 Diabetes", text: "Diabetes: Treinos regulares moderados. Monitorar glicemia e evitar treinos em jejum." },
        { key: "hipertensao", label: "❤️ Hipertensão", text: "Hipertensão: Treinos moderados, evitar prender a respiração. Priorizar controle da intensidade." },
        { key: "hipotensao", label: "🔵 Hipotensão", text: "Hipotensão: Evitar mudanças bruscas. Manter hidratação e intensidade leve a moderada." },
        { key: "problemas_cardiacos", label: "💔 Problemas cardíacos", text: "Problemas cardíacos: Treinos leves com liberação médica. Monitorar frequência cardíaca." },
        { key: "problemas_articulares", label: "🦴 Problemas articulares", text: "Problemas articulares: Evitar impacto. Priorizar exercícios controlados e máquinas." },
        { key: "problemas_respiratorios", label: "🫁 Problemas respiratórios", text: "Problemas respiratórios: Treinos leves a moderados com progressão gradual. Atenção à respiração." },
        { key: "lesoes", label: "⚠️ Lesões", text: "Lesões: Adaptar exercícios. Evitar dor e focar na recuperação." },
        { key: "gestante", label: "🤰 Gestante", text: "Gestante: Treinos leves a moderados, sem impacto ou risco. Foco em mobilidade e bem-estar." },
        { key: "lactante", label: "🤱 Lactante", text: "Lactante: Treinar normalmente com atenção à hidratação e energia." },
        { key: "idoso", label: "👴 Idoso", text: "Idoso: Foco em força, equilíbrio e mobilidade. Intensidade moderada com segurança." }
      ];

      const HEALTH_CONDITIONS_TE = [
        { key: "saudavel", label: "🟢 Saudável", text: "Saudável: Manter treinos regulares de 3–5x por semana, combinando musculação e atividades cardiovasculares. A constância, descanso adequado e boa alimentação contribuem para melhores resultados." },
        { key: "sedentario", label: "⚪ Sedentário", text: "Sedentário: O início deve ser gradual, com treinos leves e foco na adaptação do corpo. A prioridade é desenvolver constância, aprender a execução correta e evitar excesso de carga." },
        { key: "sobrepeso", label: "🟡 Sobrepeso", text: "Sobrepeso: A prática regular de musculação associada ao cardio pode contribuir para melhora do condicionamento físico e composição corporal. A progressão deve respeitar a individualidade e o nível de adaptação." },
        { key: "obesidade", label: "🔴 Obesidade", text: "Obesidade: É recomendado iniciar com exercícios de menor impacto e progressão gradual. A segurança, mobilidade e constância são prioridades durante o processo." },
        { key: "baixo_peso", label: "⚖️ Baixo peso", text: "Baixo peso: A musculação pode auxiliar no ganho de massa muscular quando associada a alimentação adequada e descanso. O treino deve priorizar evolução progressiva e recuperação muscular." },
        { key: "diabetes", label: "🍬 Diabetes", text: "Diabetes: Pessoas com diabetes devem manter acompanhamento médico regular antes e durante a prática de exercícios. A musculação pode auxiliar na rotina de atividade física quando liberada por profissional de saúde. Em casos de tontura, mal-estar ou alteração de glicemia, o treino deve ser interrompido e o aluno deve procurar orientação médica." },
        { key: "hipertensao", label: "❤️ Hipertensão", text: "Hipertensão: Pessoas com hipertensão devem manter acompanhamento médico regular e respeitar as orientações profissionais. Durante o treino, é importante evitar prender a respiração e controlar a intensidade dos exercícios." },
        { key: "hipotensao", label: "🔵 Hipotensão", text: "Hipotensão: Pessoas com hipotensão devem evitar mudanças bruscas de posição durante o treino. Manter boa hidratação e respeitar a intensidade adequada ajuda a reduzir episódios de mal-estar." },
        { key: "problemas_cardiacos", label: "💔 Problemas cardíacos", text: "Problemas cardíacos: A prática de exercícios deve ocorrer apenas com liberação e acompanhamento médico. O treino deve respeitar limites individuais, com controle de intensidade e atenção aos sinais do corpo." },
        { key: "problemas_articulares", label: "🦴 Problemas articulares", text: "Problemas articulares: Exercícios com menor impacto e maior controle de movimento costumam ser mais indicados. O acompanhamento profissional e a adaptação dos exercícios ajudam na segurança durante o treino." },
        { key: "problemas_respiratorios", label: "🫁 Problemas respiratórios", text: "Problemas respiratórios: A progressão do treino deve ser gradual e respeitar a capacidade respiratória individual. Em caso de falta de ar excessiva ou desconforto, o exercício deve ser interrompido." },
        { key: "lesoes", label: "⚠️ Lesões", text: "Lesões: A adaptação dos exercícios deve respeitar a limitação existente e evitar dor durante a execução. Em situações de lesão, é importante seguir orientação profissional adequada antes da prática." },
        { key: "gestante", label: "🤰 Gestante", text: "Gestante: A prática de exercícios deve ocorrer com liberação médica e acompanhamento adequado. O foco deve ser segurança, mobilidade e bem-estar, evitando impacto excessivo e situações de risco." },
        { key: "lactante", label: "🤱 Lactante", text: "Lactante: A atividade física pode ser mantida normalmente, respeitando a recuperação individual e mantendo boa hidratação e alimentação adequada." },
        { key: "idoso", label: "👴 Idoso", text: "Idoso: A musculação pode contribuir para força, equilíbrio, mobilidade e autonomia. O treino deve respeitar limitações individuais, com intensidade moderada e foco na segurança." }
      ];

      // Observações legais obrigatórias por categoria
      const LEGAL_FOOTER_PEF = {
        heading: "⚠️ OBSERVAÇÃO LEGAL – PROFISSIONAL DE EDUCAÇÃO FÍSICA",
        body: "Conforme a Lei nº 9.696/1998, Art. 1º, o exercício das atividades de Educação Física e a designação de Profissional de Educação Física são prerrogativas dos profissionais regularmente registrados no CREF. O Art. 3º da mesma lei estabelece que compete ao profissional de Educação Física coordenar, planejar, programar, supervisionar, organizar, avaliar e executar treinamentos especializados nas áreas de atividades físicas e do desporto."
      };

      const LEGAL_FOOTER_TE = {
        heading: "⚠️ OBSERVAÇÃO LEGAL – TREINADOR ESPORTIVO",
        body: "Conforme a Lei nº 14.597/2023 (Lei Geral do Esporte), Art. 75, a profissão de treinador esportivo é reconhecida e regulada no Brasil, com atuação de caráter técnico e esportivo voltada à preparação, supervisão, orientação e acompanhamento de treinos físicos e esportivos. A atuação possui finalidade orientativa e não substitui avaliação médica, diagnóstico clínico, prescrição medicamentosa ou acompanhamento de profissionais da saúde. Em casos de doenças, lesões, gestação, limitações físicas, uso de medicações ou qualquer condição específica de saúde, recomenda-se avaliação prévia por profissional habilitado antes do início ou continuidade da prática de exercícios. O treinamento proposto respeita os limites individuais, priorizando segurança, execução correta e evolução progressiva, dentro da atuação técnica e esportiva permitida por lei. As recomendações desta ficha possuem caráter informativo e orientativo, voltadas ao treinamento esportivo e prática de musculação."
      };

      // -----------------------------------------------------------------------
      // 2. ESTADO DA APLICAÇÃO
      // -----------------------------------------------------------------------
      const state = {
        user: null,
        storageKeyId: "guest-session",
        activeTab: "workout", // "workout" | "admin"
        networks: [],
        units: [],
        members: [],
        customExercises: [],
        sheets: [],
        selectedNetworkId: "",
        selectedUnitId: "",
        selectedMemberId: "",
        adminInspectUnitId: "",
        selectedCatalogKeys: new Set(),
        // Ficha atual na prancheta
        currentSheet: createBlankSheet()
      };

      function createBlankSheet() {
        const nowIso = new Date().toISOString();
        return {
          id: null, // null = nova ficha; string = edição de ficha existente
          createdAt: nowIso,
          updatedAt: nowIso,
          networkId: state.selectedNetworkId || "",
          networkName: "",
          unitId: state.selectedUnitId || "",
          unitName: "",
          memberId: state.selectedMemberId || "",
          memberName: "",
          memberCpf: "",
          memberUf: "",
          memberRole: "PEF", // "PEF" | "TE"
          memberCref: "",
          student: {
            name: "",
            age: "",
            weight: "",
            height: "",
            gender: "Masculino",
            level: "Iniciante",
            frequency: "3 dias",
            customFrequency: "",
            goal: "Hipertrofia"
          },
          validityDays: 30,
          healthKeys: [],
          days: [
            {
              id: "day-" + Date.now() + "-1",
              title: "Treino Segunda",
              rows: []
            },
            {
              id: "day-" + Date.now() + "-2",
              title: "Treino Terça",
              rows: []
            }
          ],
          activeDayIndex: 0,
          recommendations: ""
        };
      }

      // Clonar objeto de forma segura para evitar mutações indesejadas
      function deepClone(obj) {
        return JSON.parse(JSON.stringify(obj));
      }

      // Gerar ID único
      function uid(prefix = "id") {
        return `${prefix}-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`;
      }

      // Toast de feedback visual (sem alert)
      function showToast(message, type = "info") {
        const container = document.getElementById("toast-container");
        if (!container) return;

        const colorClasses = {
          success: "bg-emerald-950 border-emerald-400 text-emerald-200",
          error: "bg-rose-950 border-rose-400 text-rose-200",
          warning: "bg-amber-950 border-amber-400 text-amber-200",
          info: "bg-zinc-900 border-yellow-400 text-yellow-200"
        };

        const el = document.createElement("div");
        el.className = `rounded-xl border px-4 py-3 text-xs sm:text-sm font-semibold shadow-xl transition-all ${colorClasses[type] || colorClasses.info}`;
        el.textContent = message;
        container.appendChild(el);

        setTimeout(() => {
          el.style.opacity = "0";
          setTimeout(() => el.remove(), 250);
        }, 3400);
      }

      // Modal customizado de confirmação (substitui confirm())
      function showConfirmModal(title, message, confirmLabel = "Confirmar") {
        return new Promise((resolve) => {
          const backdrop = document.getElementById("custom-modal-backdrop");
          const titleEl = document.getElementById("custom-modal-title");
          const msgEl = document.getElementById("custom-modal-message");
          const btnCancel = document.getElementById("custom-modal-cancel");
          const btnConfirm = document.getElementById("custom-modal-confirm");

          titleEl.textContent = title;
          msgEl.textContent = message;
          btnConfirm.textContent = confirmLabel;

          backdrop.classList.remove("hidden");

          function cleanup(result) {
            backdrop.classList.add("hidden");
            btnCancel.removeEventListener("click", onCancel);
            btnConfirm.removeEventListener("click", onConfirm);
            resolve(result);
          }

          function onCancel() {
            cleanup(false);
          }

          function onConfirm() {
            cleanup(true);
          }

          btnCancel.addEventListener("click", onCancel);
          btnConfirm.addEventListener("click", onConfirm);
        });
      }

      // -----------------------------------------------------------------------
      // 3. IMC & VALIDADE DE FICHA
      // -----------------------------------------------------------------------
      function calculateIMC(weightRaw, heightRaw) {
        const w = parseFloat(String(weightRaw || "").replace(",", "."));
        const h = parseFloat(String(heightRaw || "").replace(",", "."));
        if (!w || !h || w <= 0 || h <= 0) {
          return { value: null, formatted: "—", situation: "Informe peso e altura (opcional)" };
        }
        const heightMeters = h > 3 ? h / 100 : h;
        const imc = w / (heightMeters * heightMeters);
        if (!isFinite(imc) || imc <= 0) {
          return { value: null, formatted: "—", situation: "Dados inválidos" };
        }

        const formatted = imc.toFixed(1).replace(".", ",");
        let situation = "";
        if (imc < 18.5) {
          situation = "Abaixo do peso";
        } else if (imc <= 24.9) {
          situation = "Peso normal";
        } else if (imc <= 29.9) {
          situation = "Sobrepeso";
        } else if (imc <= 34.9) {
          situation = "Obesidade Grau I";
        } else if (imc <= 39.9) {
          situation = "Obesidade Grau II";
        } else {
          situation = "Obesidade Grau III";
        }

        return { value: imc, formatted, situation };
      }

      function evaluateSheetValidity(sheet) {
        const baseDateStr = sheet.updatedAt || sheet.createdAt;
        const baseDate = new Date(baseDateStr);
        const validityDays = parseInt(sheet.validityDays || 30, 10) || 30;
        if (isNaN(baseDate.getTime())) {
          return { isExpired: false, expiresAt: null, daysLeft: validityDays };
        }
        const expiresAt = new Date(baseDate.getTime() + validityDays * 24 * 60 * 60 * 1000);
        const now = new Date();
        const diffMs = expiresAt.getTime() - now.getTime();
        const daysLeft = Math.ceil(diffMs / (24 * 60 * 60 * 1000));
        return {
          isExpired: diffMs < 0,
          expiresAt,
          daysLeft
        };
      }

      // -----------------------------------------------------------------------
      // 4. TEMA DINÂMICO POR GÊNERO DO ALUNO
      // -----------------------------------------------------------------------
      function applyGenderTheme(gender) {
        const body = document.body;
        body.classList.remove("theme-masculino", "theme-feminino", "theme-default");
        if (gender === "Feminino") {
          body.classList.add("theme-feminino");
        } else {
          body.classList.add("theme-masculino");
        }
      }

      // -----------------------------------------------------------------------
      // 5. PERSISTÊNCIA NA NUVEM (FIRESTORE) + CACHE EM MEMÓRIA DA SESSÃO
      // -----------------------------------------------------------------------
      // Cache em memória por usuário/sessão (sem localStorage)
      const sessionMemoryStore = new Map();

      function getMemoryBucket() {
        const key = state.storageKeyId || "guest-session";
        if (!sessionMemoryStore.has(key)) {
          sessionMemoryStore.set(key, {
            networks: [],
            units: [],
            members: [],
            customExercises: [],
            sheets: []
          });
        }
        return sessionMemoryStore.get(key);
      }

      function getFirestoreCollectionRef(colName) {
        const fb = window.DolphinFirebase;
        if (!fb || !state.user) return null;
        return fb.collection(fb.db, "artifacts", fb.appId, "users", state.user.uid, colName);
      }

      async function saveRecordToCloud(colName, id, dataObj) {
        const fb = window.DolphinFirebase;
        const bucket = getMemoryBucket();

        // Limpa campos undefined para evitar erro no Firestore
        const cleanData = JSON.parse(JSON.stringify(dataObj));

        // Atualiza array local em memória imediatamente
        const arr = bucket[colName] || [];
        const existingIdx = arr.findIndex((item) => item.id === id);
        if (existingIdx >= 0) {
          arr[existingIdx] = { ...cleanData, id };
        } else {
          arr.push({ ...cleanData, id });
        }
        bucket[colName] = arr;
        syncStateFromMemoryBucket();

        if (!fb || !state.user) {
          return { savedToFirestore: false };
        }

        try {
          const ref = fb.doc(fb.db, "artifacts", fb.appId, "users", state.user.uid, colName, id);
          await fb.setDoc(ref, { ...cleanData, id, ownerUid: state.user.uid, ownerEmail: state.user.email || "" }, { merge: true });
          return { savedToFirestore: true };
        } catch (err) {
          console.error(`Erro ao salvar em ${colName}:`, err);
          showToast(`Salvo na sessão; falha ao sincronizar nuvem: ${err.message}`, "warning");
          return { savedToFirestore: false };
        }
      }

      async function deleteRecordFromCloud(colName, id) {
        const fb = window.DolphinFirebase;
        const bucket = getMemoryBucket();

        bucket[colName] = (bucket[colName] || []).filter((item) => item.id !== id);
        syncStateFromMemoryBucket();

        if (!fb || !state.user) return;

        try {
          const ref = fb.doc(fb.db, "artifacts", fb.appId, "users", state.user.uid, colName, id);
          await fb.deleteDoc(ref);
        } catch (err) {
          console.error(`Erro ao excluir de ${colName}:`, err);
          showToast(`Erro ao remover da nuvem: ${err.message}`, "error");
        }
      }

      function syncStateFromMemoryBucket() {
        const bucket = getMemoryBucket();
        state.networks = [...(bucket.networks || [])];
        state.units = [...(bucket.units || [])];
        state.members = [...(bucket.members || [])];
        state.customExercises = [...(bucket.customExercises || [])];
        state.sheets = [...(bucket.sheets || [])];

        // Garante seleções válidas
        if (!state.selectedNetworkId && state.networks.length > 0) {
          state.selectedNetworkId = state.networks[0].id;
        }
        if (state.selectedNetworkId && !state.networks.some((n) => n.id === state.selectedNetworkId)) {
          state.selectedNetworkId = state.networks[0]?.id || "";
        }

        const networkUnits = state.units.filter((u) => !state.selectedNetworkId || u.networkId === state.selectedNetworkId);
        if (!state.selectedUnitId && networkUnits.length > 0) {
          state.selectedUnitId = networkUnits[0].id;
        }
        if (state.selectedUnitId && !state.units.some((u) => u.id === state.selectedUnitId)) {
          state.selectedUnitId = networkUnits[0]?.id || "";
        }

        if (!state.adminInspectUnitId && state.units.length > 0) {
          state.adminInspectUnitId = state.selectedUnitId || state.units[0].id;
        }
        if (state.adminInspectUnitId && !state.units.some((u) => u.id === state.adminInspectUnitId)) {
          state.adminInspectUnitId = state.units[0]?.id || "";
        }

        const unitMembers = state.members.filter((m) => !state.selectedUnitId || m.unitId === state.selectedUnitId);
        if (!state.selectedMemberId && unitMembers.length > 0) {
          state.selectedMemberId = unitMembers[0].id;
        }
        if (state.selectedMemberId && !state.members.some((m) => m.id === state.selectedMemberId)) {
          state.selectedMemberId = unitMembers[0]?.id || "";
        }
      }

      // Escuta em tempo real coleções do usuário autenticado no Firestore
      let unsubscribeListeners = [];

      function detachFirestoreListeners() {
        unsubscribeListeners.forEach((unsub) => {
          try {
            if (typeof unsub === "function") unsub();
          } catch (_) {}
        });
        unsubscribeListeners = [];
      }

      function attachFirestoreListeners() {
        detachFirestoreListeners();
        const fb = window.DolphinFirebase;
        if (!fb || !state.user) return;

        const collectionsToWatch = ["networks", "units", "members", "customExercises", "sheets"];
        const bucket = getMemoryBucket();

        collectionsToWatch.forEach((colName) => {
          const colRef = fb.collection(fb.db, "artifacts", fb.appId, "users", state.user.uid, colName);
          const unsub = fb.onSnapshot(
            colRef,
            (snapshot) => {
              const items = [];
              snapshot.forEach((docSnap) => {
                items.push({ id: docSnap.id, ...docSnap.data() });
              });
              bucket[colName] = items;
              syncStateFromMemoryBucket();
              renderAll();
            },
            (err) => {
              console.error(`Erro no listener de ${colName}:`, err);
            }
          );
          unsubscribeListeners.push(unsub);
        });
      }

      // -----------------------------------------------------------------------
      // 6. CATEGORIA ATIVA DO PROFISSIONAL (PEF vs TE)
      // -----------------------------------------------------------------------
      function getActiveMember() {
        return state.members.find((m) => m.id === state.selectedMemberId) || null;
      }

      // Retorna a categoria efetiva para textos de saúde, direção técnica e rodapé legal
      function getEffectiveProfessionalRole() {
        const activeMember = getActiveMember();
        if (activeMember && activeMember.role) {
          return activeMember.role; // "PEF" ou "TE"
        }
        if (state.currentSheet && state.currentSheet.memberRole) {
          return state.currentSheet.memberRole;
        }
        return "PEF";
      }

      function getHealthListForRole(role) {
        return role === "TE" ? HEALTH_CONDITIONS_TE : HEALTH_CONDITIONS_PEF;
      }

      // -----------------------------------------------------------------------
      // 7. RENDERIZAÇÃO DA INTERFACE
      // -----------------------------------------------------------------------
      function renderAll() {
        renderHeaderContext();
        renderHierarchySelectors();
        renderStudentForm();
        renderHealthSection();
        renderExerciseCatalog();
        renderWorkoutTabsAndTable();
        renderSavedSheetsHistory();
        renderAdminView();
      }

      function renderHeaderContext() {
        const net = state.networks.find((n) => n.id === state.selectedNetworkId);
        const unit = state.units.find((u) => u.id === state.selectedUnitId);
        const member = getActiveMember();

        const parts = [];
        parts.push(net ? `Rede: ${net.name}` : "Rede não cadastrada");
        parts.push(unit ? `Unidade: ${unit.name}` : "Sem unidade");
        if (member) {
          const roleLabel = member.role === "TE" ? "Treinador Esportivo" : "Profissional de Educação Física";
          parts.push(`${member.name} (${roleLabel})`);
        }
        document.getElementById("header-context-bar").textContent = parts.join(" • ");

        const userBadge = document.getElementById("user-badge");
        const userEmailLabel = document.getElementById("user-email-label");
        const btnLogin = document.getElementById("btn-google-login");
        const btnLoginText = document.getElementById("btn-google-login-text");
        const btnLogout = document.getElementById("btn-google-logout");

        if (state.user && !state.user.isAnonymous) {
          userBadge.classList.remove("hidden");
          userBadge.classList.add("flex");
          userEmailLabel.textContent = state.user.email || state.user.displayName || "Conta Google";
          btnLoginText.textContent = "Trocar Conta Google";
          btnLogout.classList.remove("hidden");
        } else {
          userBadge.classList.add("hidden");
          userBadge.classList.remove("flex");
          btnLoginText.textContent = "Entrar com Google";
          btnLogout.classList.add("hidden");
        }
      }

      function renderHierarchySelectors() {
        const netSelect = document.getElementById("active-network-select");
        const unitSelect = document.getElementById("active-unit-select");
        const memberSelect = document.getElementById("active-member-select");

        // Redes
        if (state.networks.length === 0) {
          netSelect.innerHTML = `<option value="">Nenhuma rede — vá em Rede, Equipe & Relatórios</option>`;
        } else {
          netSelect.innerHTML = state.networks
            .map((n) => `<option value="${escapeAttr(n.id)}" ${n.id === state.selectedNetworkId ? "selected" : ""}>${escapeHtml(n.name)}</option>`)
            .join("");
        }

        // Unidades da rede selecionada
        const filteredUnits = state.units.filter((u) => !state.selectedNetworkId || u.networkId === state.selectedNetworkId);
        if (filteredUnits.length === 0) {
          unitSelect.innerHTML = `<option value="">Nenhuma unidade cadastrada</option>`;
        } else {
          unitSelect.innerHTML = filteredUnits
            .map((u) => `<option value="${escapeAttr(u.id)}" ${u.id === state.selectedUnitId ? "selected" : ""}>${escapeHtml(u.name)}${u.uf ? ` (${escapeHtml(u.uf)})` : ""}</option>`)
            .join("");
        }

        // Membros da unidade selecionada
        const filteredMembers = state.members.filter((m) => !state.selectedUnitId || m.unitId === state.selectedUnitId);
        if (filteredMembers.length === 0) {
          memberSelect.innerHTML = `<option value="">Nenhum membro nesta unidade</option>`;
        } else {
          memberSelect.innerHTML = filteredMembers
            .map((m) => {
              const tag = m.role === "TE" ? "TE" : "PEF";
              return `<option value="${escapeAttr(m.id)}" ${m.id === state.selectedMemberId ? "selected" : ""}>${escapeHtml(m.name)} [${tag}]</option>`;
            })
            .join("");
        }

        // Badge do membro ativo
        const member = getActiveMember();
        const pillName = document.getElementById("pill-member-name");
        const pillRole = document.getElementById("pill-member-role");

        if (member) {
          const roleText = member.role === "TE"
            ? "Treinador Esportivo"
            : `Profissional de Educação Física${member.cref ? ` • CREF: ${member.cref}` : ""}`;
          pillName.textContent = member.name;
          pillRole.textContent = `${roleText} • UF: ${member.uf || "—"}`;
        } else {
          pillName.textContent = "Nenhum membro selecionado";
          pillRole.textContent = "Cadastre ou selecione na aba Rede, Equipe & Relatórios";
        }

        // Badge de edição de ficha salva
        const editBadge = document.getElementById("editing-mode-badge");
        if (state.currentSheet.id) {
          editBadge.classList.remove("hidden");
          editBadge.textContent = `Editando ficha salva (${state.currentSheet.student.name || "Sem nome"})`;
        } else {
          editBadge.classList.add("hidden");
        }
      }

      function renderStudentForm() {
        const s = state.currentSheet.student;
        applyGenderTheme(s.gender);

        setValIfNotFocused("student-name", s.name);
        setValIfNotFocused("student-age", s.age);
        setValIfNotFocused("student-weight", s.weight);
        setValIfNotFocused("student-height", s.height);
        setValIfNotFocused("student-gender", s.gender);
        setValIfNotFocused("student-level", s.level);
        setValIfNotFocused("student-frequency", s.frequency);
        setValIfNotFocused("student-frequency-custom", s.customFrequency || "");
        setValIfNotFocused("student-goal", s.goal);
        setValIfNotFocused("sheet-validity", String(state.currentSheet.validityDays || 30));
        setValIfNotFocused("manual-recommendations", state.currentSheet.recommendations || "");

        const customFreqWrap = document.getElementById("custom-frequency-wrapper");
        if (s.frequency === "Personalizado") {
          customFreqWrap.classList.remove("hidden");
        } else {
          customFreqWrap.classList.add("hidden");
        }

        // IMC
        const imc = calculateIMC(s.weight, s.height);
        document.getElementById("imc-value-text").textContent = imc.formatted;
        document.getElementById("imc-status-badge").textContent = imc.situation;

        // Texto informativo do objetivo
        document.getElementById("goal-info-text").textContent =
          GOAL_DESCRIPTIONS[s.goal] || GOAL_DESCRIPTIONS["Hipertrofia"];
      }

      function renderHealthSection() {
        const role = getEffectiveProfessionalRole();
        const list = getHealthListForRole(role);
        const selectedSet = new Set(state.currentSheet.healthKeys || []);

        const roleLabel = role === "TE" ? "Treinador Esportivo (TE)" : "Profissional de Educação Física (PEF)";
        document.getElementById("health-category-caption").textContent =
          `Categoria ativa: ${roleLabel} • Multi-seleção`;

        const container = document.getElementById("health-conditions-list");
        container.innerHTML = list
          .map((item) => {
            const checked = selectedSet.has(item.key) ? "checked" : "";
            return `
              <label class="flex items-center gap-2 rounded-xl border border-zinc-700/30 px-2.5 py-2 text-xs font-semibold cursor-pointer hover:border-yellow-400/60 transition">
                <input type="checkbox" data-health-key="${escapeAttr(item.key)}" ${checked} class="health-checkbox rounded accent-yellow-400 w-4 h-4 shrink-0" />
                <span class="truncate">${escapeHtml(item.label)}</span>
              </label>
            `;
          })
          .join("");

        // Prévia dos textos selecionados
        const previewBox = document.getElementById("health-preview-box");
        const selectedItems = list.filter((item) => selectedSet.has(item.key));
        if (selectedItems.length === 0) {
          previewBox.innerHTML = `<p class="adaptive-muted">Nenhuma condição de saúde selecionada.</p>`;
        } else {
          previewBox.innerHTML = selectedItems
            .map((item) => `<p class="leading-snug">• ${escapeHtml(item.text)}</p>`)
            .join("");
        }
      }

      function getCombinedExerciseCatalog() {
        const map = new Map();
        Object.entries(NATIVE_EXERCISES_BY_GROUP).forEach(([group, names]) => {
          names.forEach((name) => {
            map.set(`${group}|||${name}`, {
              key: `${group}|||${name}`,
              group,
              name,
              isCustom: false
            });
          });
        });
        state.customExercises.forEach((ex) => {
          const group = ex.group || "🔥 PEITO";
          const name = ex.name;
          const key = `custom|||${ex.id}`;
          map.set(key, {
            key,
            id: ex.id,
            group,
            name,
            isCustom: true
          });
        });
        return Array.from(map.values());
      }

      function renderExerciseCatalog() {
        const groupFilter = document.getElementById("exercise-group-filter").value;
        const searchTerm = (document.getElementById("exercise-search-input").value || "").trim().toLowerCase();

        const all = getCombinedExerciseCatalog().filter((item) => {
          const matchGroup = groupFilter === "ALL" || item.group === groupFilter;
          const matchSearch = !searchTerm || item.name.toLowerCase().includes(searchTerm) || item.group.toLowerCase().includes(searchTerm);
          return matchGroup && matchSearch;
        });

        const listEl = document.getElementById("exercise-catalog-list");
        if (all.length === 0) {
          listEl.innerHTML = `<div class="text-xs adaptive-muted p-4 text-center">Nenhum exercício encontrado com esse filtro.</div>`;
        } else {
          listEl.innerHTML = all
            .map((item) => {
              const isChecked = state.selectedCatalogKeys.has(item.key);
              return `
                <div class="flex items-center justify-between gap-2 rounded-lg px-2.5 py-2 hover:bg-yellow-400/10 transition">
                  <label class="flex items-center gap-2.5 flex-1 cursor-pointer min-w-0">
                    <input type="checkbox" data-catalog-key="${escapeAttr(item.key)}" ${isChecked ? "checked" : ""} class="catalog-checkbox accent-yellow-400 w-4 h-4 shrink-0" />
                    <div class="min-w-0">
                      <div class="text-xs sm:text-sm font-semibold truncate">${escapeHtml(item.name)}</div>
                      <div class="text-[10px] adaptive-muted truncate">
                        ${escapeHtml(item.group)} ${item.isCustom ? "• Personalizado (Nuvem)" : ""}
                      </div>
                    </div>
                  </label>
                  ${
                    item.isCustom
                      ? `<button type="button" data-delete-custom-id="${escapeAttr(item.id)}" class="btn-delete-custom-ex px-2 py-1 rounded-md text-[11px] font-bold bg-rose-950/70 hover:bg-rose-900 text-rose-200 border border-rose-700/40 shrink-0" title="Excluir exercício personalizado">
                          Excluir
                        </button>`
                      : ""
                  }
                </div>
              `;
            })
            .join("");
        }

        document.getElementById("selected-exercises-count").textContent =
          `${state.selectedCatalogKeys.size} selecionado(s)`;
      }

      function renderWorkoutTabsAndTable() {
        const sheet = state.currentSheet;
        if (!Array.isArray(sheet.days) || sheet.days.length === 0) {
          sheet.days = [{ id: uid("day"), title: "Treino A", rows: [] }];
        }
        if (sheet.activeDayIndex >= sheet.days.length) {
          sheet.activeDayIndex = 0;
        }
        if (sheet.activeDayIndex < 0) {
          sheet.activeDayIndex = 0;
        }

        const tabsContainer = document.getElementById("workout-day-tabs");
        tabsContainer.innerHTML = sheet.days
          .map((day, idx) => {
            const active = idx === sheet.activeDayIndex;
            const cls = active
              ? "bg-yellow-400 text-zinc-950 font-black shadow"
              : "bg-zinc-800 hover:bg-zinc-700 text-zinc-200 font-semibold border border-zinc-700";
            return `
              <button type="button" data-day-index="${idx}" class="workout-tab-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm transition">
                ${escapeHtml(day.title || `Treino ${idx + 1}`)} (${(day.rows || []).length})
              </button>
            `;
          })
          .join("");

        const activeDay = sheet.days[sheet.activeDayIndex];
        setValIfNotFocused("active-day-title-input", activeDay.title || "");

        const tbody = document.getElementById("workout-rows-tbody");
        const rows = activeDay.rows || [];

        if (rows.length === 0) {
          tbody.innerHTML = `
            <tr>
              <td colspan="5" class="py-8 px-4 text-center adaptive-muted text-xs sm:text-sm">
                Nenhum exercício nesta aba ainda. Selecione exercícios no banco à esquerda ou clique em "+ Linha em Branco".
              </td>
            </tr>
          `;
          return;
        }

        tbody.innerHTML = rows
          .map((row, rIdx) => {
            const techOptions = INTENSITY_TECHNIQUES.map(
              (tech) => `<option value="${escapeAttr(tech)}" ${row.technique === tech ? "selected" : ""}>${escapeHtml(tech)}</option>`
            ).join("");

            return `
              <tr data-row-index="${rIdx}" class="hover:bg-yellow-400/5 transition">
                <td class="p-2 align-top">
                  <input type="text" data-field="exercise" value="${escapeAttr(row.exercise || "")}" placeholder="Nome do exercício" class="row-input adaptive-input w-full rounded-lg border px-2.5 py-1.5 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-1 focus:ring-yellow-400" />
                  <div class="text-[10px] adaptive-muted mt-0.5 truncate">${escapeHtml(row.group || "")}</div>
                </td>
                <td class="p-2 align-top">
                  <input type="text" data-field="sets" value="${escapeAttr(row.sets || "")}" placeholder="Ex: 4" class="row-input adaptive-input w-full rounded-lg border px-2 py-1.5 text-xs sm:text-sm text-center focus:outline-none focus:ring-1 focus:ring-yellow-400" />
                </td>
                <td class="p-2 align-top">
                  <input type="text" data-field="reps" value="${escapeAttr(row.reps || "")}" placeholder="Ex: 8-12" class="row-input adaptive-input w-full rounded-lg border px-2 py-1.5 text-xs sm:text-sm text-center focus:outline-none focus:ring-1 focus:ring-yellow-400" />
                </td>
                <td class="p-2 align-top space-y-1.5">
                  <select data-field="technique" class="row-input adaptive-input w-full rounded-lg border px-2 py-1 text-xs font-semibold focus:outline-none focus:ring-1 focus:ring-yellow-400">
                    ${techOptions}
                  </select>
                  <input type="text" data-field="notes" value="${escapeAttr(row.notes || "")}" placeholder="Observações (carga, cadência, descanso...)" class="row-input adaptive-input w-full rounded-lg border px-2.5 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-yellow-400" />
                </td>
                <td class="p-2 align-top text-center">
                  <div class="flex items-center justify-center gap-1 flex-wrap">
                    <button type="button" data-action="up" data-row-index="${rIdx}" class="row-action-btn px-2 py-1 rounded bg-zinc-800 hover:bg-zinc-700 text-zinc-200 text-xs font-bold" title="Mover para cima">↑</button>
                    <button type="button" data-action="down" data-row-index="${rIdx}" class="row-action-btn px-2 py-1 rounded bg-zinc-800 hover:bg-zinc-700 text-zinc-200 text-xs font-bold" title="Mover para baixo">↓</button>
                    <button type="button" data-action="duplicate" data-row-index="${rIdx}" class="row-action-btn px-2 py-1 rounded bg-zinc-800 hover:bg-zinc-700 text-yellow-300 text-xs font-bold" title="Duplicar linha">⧉</button>
                    <button type="button" data-action="delete" data-row-index="${rIdx}" class="row-action-btn px-2 py-1 rounded bg-rose-950 hover:bg-rose-900 text-rose-200 text-xs font-bold" title="Remover linha">✕</button>
                  </div>
                </td>
              </tr>
            `;
          })
          .join("");
      }

      // -----------------------------------------------------------------------
      // 8. HISTÓRICO DE FICHAS NA NUVEM (VISIBILIDADE GARANTIDA + VALIDADE)
      // -----------------------------------------------------------------------
      function renderSavedSheetsHistory() {
        const listEl = document.getElementById("saved-sheets-list");
        if (!listEl) return;

        const searchQ = (document.getElementById("history-search-input")?.value || "").trim().toLowerCase();
        const validityFilter = document.getElementById("history-validity-filter")?.value || "ALL";

        // Ordena do mais recente para o mais antigo
        const sorted = [...state.sheets].sort((a, b) => {
          const da = new Date(a.updatedAt || a.createdAt || 0).getTime();
          const dbTime = new Date(b.updatedAt || b.createdAt || 0).getTime();
          return dbTime - da;
        });

        const filtered = sorted.filter((sheet) => {
          const val = evaluateSheetValidity(sheet);
          if (validityFilter === "VALID" && val.isExpired) return false;
          if (validityFilter === "EXPIRED" && !val.isExpired) return false;

          if (!searchQ) return true;
          const studentName = (sheet.student?.name || "").toLowerCase();
          const memberName = (sheet.memberName || "").toLowerCase();
          const unitName = (sheet.unitName || "").toLowerCase();
          const goal = (sheet.student?.goal || "").toLowerCase();
          return studentName.includes(searchQ) || memberName.includes(searchQ) || unitName.includes(searchQ) || goal.includes(searchQ);
        });

        if (filtered.length === 0) {
          listEl.innerHTML = `
            <div class="col-span-full rounded-2xl border border-dashed border-zinc-700/50 p-8 text-center">
              <p class="font-bold text-sm">Nenhuma ficha encontrada no histórico.</p>
              <p class="adaptive-muted text-xs mt-1">Monte uma ficha acima e clique em "Salvar na Nuvem" ou "Salvar e Imprimir Ficha".</p>
            </div>
          `;
          return;
        }

        listEl.innerHTML = filtered
          .map((sheet) => {
            const val = evaluateSheetValidity(sheet);
            const studentName = sheet.student?.name || "Aluno sem nome";
            const goal = sheet.student?.goal || "Objetivo não informado";
            const memberName = sheet.memberName || "Profissional não informado";
            const roleBadge = sheet.memberRole === "TE" ? "Treinador Esportivo" : "Prof. Educação Física";
            const dateLabel = formatDateBR(sheet.updatedAt || sheet.createdAt);
            const totalExercises = (sheet.days || []).reduce((acc, d) => acc + ((d.rows || []).length), 0);

            const validityBadge = val.isExpired
              ? `<span class="px-2.5 py-1 rounded-full text-[11px] font-extrabold bg-rose-600 text-white shrink-0">
                   VALIDADE VENCIDA
                 </span>`
              : `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/40 shrink-0">
                   Válida (${val.daysLeft}d)
                 </span>`;

            const expiredNotice = val.isExpired
              ? `<div class="rounded-lg bg-rose-950/60 border border-rose-500/40 px-3 py-2 text-[11px] font-semibold text-rose-200">
                   ⚠️ Ficha fora da validade (${sheet.validityDays || 30} dias). Você pode editar ou excluir esta ficha.
                 </div>`
              : "";

            return `
              <article data-sheet-id="${escapeAttr(sheet.id)}" class="history-card-item adaptive-subpanel rounded-2xl border p-4 flex flex-col justify-between gap-3 shadow-sm">
                <div class="space-y-2">
                  <div class="flex items-start justify-between gap-2">
                    <h3 class="history-card-title text-base font-extrabold leading-snug">
                      ${escapeHtml(studentName)}
                    </h3>
                    ${validityBadge}
                  </div>

                  <div class="text-xs font-semibold text-yellow-500">
                    Objetivo: ${escapeHtml(goal)} • ${(sheet.days || []).length} aba(s) • ${totalExercises} exercício(s)
                  </div>

                  <div class="text-xs adaptive-muted space-y-0.5">
                    <div><strong>Assinatura:</strong> ${escapeHtml(memberName)} (${escapeHtml(roleBadge)})</div>
                    <div><strong>Unidade:</strong> ${escapeHtml(sheet.unitName || "—")} • <strong>Atualizada:</strong> ${escapeHtml(dateLabel)}</div>
                  </div>

                  ${expiredNotice}
                </div>

                <div class="flex items-center gap-2 pt-2 border-t border-zinc-700/30">
                  <button type="button" data-edit-sheet-id="${escapeAttr(sheet.id)}" class="btn-edit-sheet flex-1 px-3 py-2 rounded-xl text-xs font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                    Editar Ficha
                  </button>
                  <button type="button" data-print-sheet-id="${escapeAttr(sheet.id)}" class="btn-print-saved-sheet px-3 py-2 rounded-xl text-xs font-bold bg-zinc-800 hover:bg-zinc-700 text-zinc-100 border border-zinc-600 transition">
                    Imprimir
                  </button>
                  <button type="button" data-delete-sheet-id="${escapeAttr(sheet.id)}" class="btn-delete-sheet px-3 py-2 rounded-xl text-xs font-bold bg-rose-950/80 hover:bg-rose-900 text-rose-200 border border-rose-700/50 transition">
                    Excluir
                  </button>
                </div>
              </article>
            `;
          })
          .join("");
      }

      // -----------------------------------------------------------------------
      // 9. SALVAR, EDITAR, EXCLUIR E IMPRIMIR FICHAS (SEM DEPENDÊNCIA DE "DO ZERO")
      // -----------------------------------------------------------------------
      function collectCurrentSheetPayload() {
        const net = state.networks.find((n) => n.id === state.selectedNetworkId);
        const unit = state.units.find((u) => u.id === state.selectedUnitId);
        const member = getActiveMember();

        const role = member ? member.role : (state.currentSheet.memberRole || "PEF");
        const nowIso = new Date().toISOString();

        return {
          ...deepClone(state.currentSheet),
          id: state.currentSheet.id || uid("sheet"),
          createdAt: state.currentSheet.createdAt || nowIso,
          updatedAt: nowIso,
          networkId: net ? net.id : (state.currentSheet.networkId || ""),
          networkName: net ? net.name : (state.currentSheet.networkName || "Dolphin Trainer"),
          unitId: unit ? unit.id : (state.currentSheet.unitId || ""),
          unitName: unit ? unit.name : (state.currentSheet.unitName || ""),
          memberId: member ? member.id : (state.currentSheet.memberId || ""),
          memberName: member ? member.name : (state.currentSheet.memberName || "Profissional Responsável"),
          memberCpf: member ? (member.cpf || "") : (state.currentSheet.memberCpf || ""),
          memberUf: member ? (member.uf || "") : (state.currentSheet.memberUf || ""),
          memberRole: role,
          memberCref: role === "PEF" ? (member ? (member.cref || "") : (state.currentSheet.memberCref || "")) : "",
          validityDays: parseInt(document.getElementById("sheet-validity").value || "30", 10) || 30,
          recommendations: document.getElementById("manual-recommendations").value || ""
        };
      }

      async function saveCurrentSheet(silent = false) {
        const payload = collectCurrentSheetPayload();

        if (!payload.student.name || !payload.student.name.trim()) {
          payload.student.name = "Aluno Sem Nome";
        }

        // Mantém o ID na ficha atual para que sucessivas edições atualizem o mesmo registro
        state.currentSheet.id = payload.id;
        state.currentSheet.createdAt = payload.createdAt;
        state.currentSheet.updatedAt = payload.updatedAt;
        state.currentSheet.memberRole = payload.memberRole;
        state.currentSheet.memberName = payload.memberName;
        state.currentSheet.memberCref = payload.memberCref;

        await saveRecordToCloud("sheets", payload.id, payload);
        renderSavedSheetsHistory();
        renderProductivityReport();

        if (!silent) {
          showToast(`Ficha de "${payload.student.name}" salva com sucesso!`, "success");
        }
        return payload;
      }

      async function loadSheetForEditing(sheetId) {
        const target = state.sheets.find((s) => s.id === sheetId);
        if (!target) {
          showToast("Ficha não encontrada para edição.", "error");
          return;
        }

        // Sincroniza rede/unidade/membro se existirem
        if (target.networkId && state.networks.some((n) => n.id === target.networkId)) {
          state.selectedNetworkId = target.networkId;
        }
        if (target.unitId && state.units.some((u) => u.id === target.unitId)) {
          state.selectedUnitId = target.unitId;
        }
        if (target.memberId && state.members.some((m) => m.id === target.memberId)) {
          state.selectedMemberId = target.memberId;
        }

        state.currentSheet = deepClone(target);
        if (!Array.isArray(state.currentSheet.days) || state.currentSheet.days.length === 0) {
          state.currentSheet.days = [{ id: uid("day"), title: "Treino A", rows: [] }];
        }
        state.currentSheet.activeDayIndex = 0;

        switchTab("workout");
        renderAll();
        window.scrollTo({ top: 0, behavior: "smooth" });
        showToast(`Editando ficha de ${state.currentSheet.student.name || "Aluno"}.`, "info");
      }

      async function deleteSheetById(sheetId) {
        const target = state.sheets.find((s) => s.id === sheetId);
        const name = target?.student?.name || "esta ficha";
        const confirmed = await showConfirmModal(
          "Excluir Ficha",
          `Deseja realmente excluir permanentemente a ficha de "${name}"?`,
          "Excluir"
        );
        if (!confirmed) return;

        await deleteRecordFromCloud("sheets", sheetId);
        if (state.currentSheet.id === sheetId) {
          state.currentSheet = createBlankSheet();
          renderAll();
        } else {
          renderSavedSheetsHistory();
          renderProductivityReport();
        }
        showToast("Ficha excluída.", "success");
      }

      // -----------------------------------------------------------------------
      // 10. IMPRESSÃO A4 — DIREÇÃO TÉCNICA DINÂMICA + RODAPÉ LEGAL OBRIGATÓRIO
      // -----------------------------------------------------------------------
      function buildWorkoutPrintHtml(sheet) {
        const role = sheet.memberRole === "TE" ? "TE" : "PEF";
        const direcaoTecnicaLabel = role === "TE" ? "Treinador Esportivo" : "Profissional de Educação Física";
        const legalBlock = role === "TE" ? LEGAL_FOOTER_TE : LEGAL_FOOTER_PEF;

        const student = sheet.student || {};
        const imc = calculateIMC(student.weight, student.height);
        const freqDisplay = student.frequency === "Personalizado" && student.customFrequency
          ? `${student.frequency} (${student.customFrequency})`
          : (student.frequency || "—");

        const healthCatalog = getHealthListForRole(role);
        const selectedHealth = healthCatalog.filter((h) => (sheet.healthKeys || []).includes(h.key));
        const val = evaluateSheetValidity(sheet);

        const daysHtml = (sheet.days || [])
          .map((day) => {
            const rows = day.rows || [];
            const rowsHtml = rows.length > 0
              ? rows
                  .map((r) => {
                    const obsParts = [];
                    if (r.technique && r.technique !== "Nenhuma") obsParts.push(`Técnica: ${r.technique}`);
                    if (r.notes) obsParts.push(r.notes);
                    return `
                      <tr>
                        <td><strong>${escapeHtml(r.exercise || "")}</strong>${r.group ? `<br><span style="font-size:8pt;color:#555;">${escapeHtml(r.group)}</span>` : ""}</td>
                        <td style="text-align:center;">${escapeHtml(r.sets || "—")}</td>
                        <td style="text-align:center;">${escapeHtml(r.reps || "—")}</td>
                        <td>${escapeHtml(obsParts.join(" • ") || "—")}</td>
                      </tr>
                    `;
                  })
                  .join("")
              : `<tr><td colspan="4" style="text-align:center;color:#666;">Nenhum exercício registrado nesta seção.</td></tr>`;

            return `
              <div class="print-avoid-break" style="margin-bottom:12px;">
                <div class="print-banner-dark" style="padding:5px 10px;font-weight:800;font-size:10pt;border-radius:4px 4px 0 0;">
                  ${escapeHtml(day.title || "Treino")}
                </div>
                <table class="print-table" style="margin-top:0;">
                  <thead>
                    <tr>
                      <th style="width:36%;">Exercício</th>
                      <th style="width:11%;text-align:center;">Séries</th>
                      <th style="width:14%;text-align:center;">Reps</th>
                      <th style="width:39%;">Observações</th>
                    </tr>
                  </thead>
                  <tbody>
                    ${rowsHtml}
                  </tbody>
                </table>
              </div>
            `;
          })
          .join("");

        return `
          <div style="color:#111;">
            <!-- Cabeçalho Dolphin Trainer -->
            <div class="print-banner-yellow" style="padding:10px 14px;border:2px solid #111;border-radius:6px;display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
              <div>
                <div style="font-size:15pt;font-weight:900;letter-spacing:-0.3px;">DOLPHIN TRAINER</div>
                <div style="font-size:8.5pt;font-weight:700;">
                  ${escapeHtml(sheet.networkName || "Rede de Franquias")}${sheet.unitName ? ` • Unidade: ${escapeHtml(sheet.unitName)}` : ""}
                </div>
              </div>
              <div style="text-align:right;font-size:8.5pt;font-weight:700;">
                <div>Validade: ${escapeHtml(String(sheet.validityDays || 30))} dias ${val.isExpired ? "(VENCIDA)" : ""}</div>
                <div>Emitida em: ${escapeHtml(formatDateBR(sheet.updatedAt || sheet.createdAt))}</div>
              </div>
            </div>

            <!-- Dados do Aluno e Direção Técnica -->
            <table class="print-table">
              <tbody>
                <tr>
                  <td style="width:50%;"><strong>Aluno(a):</strong> ${escapeHtml(student.name || "—")}</td>
                  <td style="width:25%;"><strong>Idade:</strong> ${escapeHtml(student.age ? `${student.age} anos` : "—")}</td>
                  <td style="width:25%;"><strong>Gênero:</strong> ${escapeHtml(student.gender || "—")}</td>
                </tr>
                <tr>
                  <td><strong>Objetivo:</strong> ${escapeHtml(student.goal || "—")}</td>
                  <td><strong>Nível:</strong> ${escapeHtml(student.level || "—")}</td>
                  <td><strong>Frequência:</strong> ${escapeHtml(freqDisplay)}</td>
                </tr>
                <tr>
                  <td><strong>Peso / Altura:</strong> ${escapeHtml(student.weight ? `${student.weight} kg` : "—")} / ${escapeHtml(student.height ? `${student.height} m` : "—")}</td>
                  <td colspan="2"><strong>IMC:</strong> ${escapeHtml(imc.formatted)} ${imc.value ? `(${escapeHtml(imc.situation)})` : ""}</td>
                </tr>
                <tr>
                  <td colspan="2">
                    <strong>Direção Técnica:</strong> ${escapeHtml(direcaoTecnicaLabel)} — ${escapeHtml(sheet.memberName || "—")}
                    ${role === "PEF" && sheet.memberCref ? ` (CREF: ${escapeHtml(sheet.memberCref)})` : ""}
                  </td>
                  <td><strong>UF:</strong> ${escapeHtml(sheet.memberUf || "—")}</td>
                </tr>
              </tbody>
            </table>

            <!-- Diretriz do Objetivo -->
            <div class="print-avoid-break" style="border:1px solid #333;border-radius:4px;padding:7px 10px;margin-bottom:10px;background:#fafafa;">
              <div style="font-size:8.5pt;font-weight:800;text-transform:uppercase;margin-bottom:2px;">
                Diretriz Informativa do Objetivo (${escapeHtml(student.goal || "")})
              </div>
              <div style="font-size:9pt;">${escapeHtml(GOAL_DESCRIPTIONS[student.goal] || "")}</div>
            </div>

            <!-- Estado de Saúde -->
            ${
              selectedHealth.length > 0
                ? `<div class="print-avoid-break" style="border:1px solid #333;border-radius:4px;padding:7px 10px;margin-bottom:10px;">
                    <div style="font-size:8.5pt;font-weight:800;text-transform:uppercase;margin-bottom:4px;">
                      Estado de Saúde (${escapeHtml(direcaoTecnicaLabel)})
                    </div>
                    ${selectedHealth.map((h) => `<div style="font-size:9pt;margin-bottom:2px;">• ${escapeHtml(h.text)}</div>`).join("")}
                  </div>`
                : ""
            }

            <!-- Planilhas de Treino -->
            ${daysHtml}

            <!-- Recomendações Manuais -->
            <div class="print-avoid-break" style="border:1px solid #333;border-radius:4px;padding:7px 10px;margin-bottom:10px;">
              <div style="font-size:8.5pt;font-weight:800;text-transform:uppercase;margin-bottom:3px;">
                Recomendações Manuais (Hidratação, Descanso, Cuidados e Intensidade)
              </div>
              <div style="font-size:9pt;white-space:pre-line;">${escapeHtml(sheet.recommendations || "Sem recomendações adicionais registradas.")}</div>
            </div>

            <!-- Rodapé / Observação Legal Obrigatória -->
            <div class="print-avoid-break" style="border:1.5px solid #111;border-radius:4px;padding:8px 10px;background:#fffbeb;">
              <div style="font-size:9pt;font-weight:900;margin-bottom:3px;">
                ${escapeHtml(legalBlock.heading)}
              </div>
              <div style="font-size:8.5pt;line-height:1.35;">
                ${escapeHtml(legalBlock.body)}
              </div>
            </div>
          </div>
        `;
      }

      async function handleSaveAndPrintCurrentSheet() {
        const savedPayload = await saveCurrentSheet(true);
        const printContainer = document.getElementById("print-sheet-container");
        printContainer.innerHTML = buildWorkoutPrintHtml(savedPayload);
        showToast("Ficha salva e preparada para impressão!", "success");
        setTimeout(() => {
          window.print();
        }, 150);
      }

      function handlePrintSavedSheetById(sheetId) {
        const target = state.sheets.find((s) => s.id === sheetId);
        if (!target) {
          showToast("Ficha não encontrada para impressão.", "error");
          return;
        }
        const printContainer = document.getElementById("print-sheet-container");
        printContainer.innerHTML = buildWorkoutPrintHtml(target);
        setTimeout(() => {
          window.print();
        }, 120);
      }

      // -----------------------------------------------------------------------
      // 11. GESTÃO DE REDE, UNIDADES, MEMBROS & RELATÓRIO DE PRODUTIVIDADE
      // -----------------------------------------------------------------------
      function renderAdminView() {
        const unitNetSelect = document.getElementById("unit-network-select");
        const memberUnitSelect = document.getElementById("member-unit-select");
        const reportUnitSelect = document.getElementById("report-unit-select");

        // Select de Rede no cadastro de Unidade
        if (state.networks.length === 0) {
          unitNetSelect.innerHTML = `<option value="">Cadastre uma rede primeiro</option>`;
        } else {
          unitNetSelect.innerHTML = state.networks
            .map((n) => `<option value="${escapeAttr(n.id)}" ${n.id === state.selectedNetworkId ? "selected" : ""}>${escapeHtml(n.name)}</option>`)
            .join("");
        }

        // Lista de Redes
        const netListEl = document.getElementById("admin-networks-list");
        if (state.networks.length === 0) {
          netListEl.innerHTML = `<div class="text-xs adaptive-muted">Nenhuma rede cadastrada ainda.</div>`;
        } else {
          netListEl.innerHTML = state.networks
            .map((n) => {
              const isSelected = n.id === state.selectedNetworkId;
              return `
                <div class="flex items-center justify-between gap-2 rounded-xl border px-3 py-2 text-xs ${isSelected ? "border-yellow-400 bg-yellow-400/10 font-bold" : "border-zinc-700/30"}">
                  <button type="button" data-select-network-id="${escapeAttr(n.id)}" class="admin-select-network flex-1 text-left truncate">
                    ${escapeHtml(n.name)}
                  </button>
                  <button type="button" data-delete-network-id="${escapeAttr(n.id)}" class="admin-delete-network px-2 py-1 rounded bg-rose-950/70 text-rose-200 text-[11px] font-bold">
                    ✕
                  </button>
                </div>
              `;
            })
            .join("");
        }

        // Lista de Unidades da Rede Selecionada
        const unitsForNet = state.units.filter((u) => !state.selectedNetworkId || u.networkId === state.selectedNetworkId);
        const unitsListEl = document.getElementById("admin-units-list");
        if (unitsForNet.length === 0) {
          unitsListEl.innerHTML = `<div class="text-xs adaptive-muted">Nenhuma unidade nesta rede.</div>`;
        } else {
          unitsListEl.innerHTML = unitsForNet
            .map((u) => {
              const inspecting = u.id === state.adminInspectUnitId;
              const teamCount = state.members.filter((m) => m.unitId === u.id).length;
              return `
                <div class="flex items-center justify-between gap-2 rounded-xl border px-3 py-2 text-xs ${inspecting ? "border-yellow-400 bg-yellow-400/10 font-bold" : "border-zinc-700/30"}">
                  <button type="button" data-inspect-unit-id="${escapeAttr(u.id)}" class="admin-inspect-unit flex-1 text-left">
                    <div>${escapeHtml(u.name)} ${u.uf ? `(${escapeHtml(u.uf)})` : ""}</div>
                    <div class="text-[10px] adaptive-muted">${teamCount} membro(s) • Clique para ver equipe</div>
                  </button>
                  <button type="button" data-delete-unit-id="${escapeAttr(u.id)}" class="admin-delete-unit px-2 py-1 rounded bg-rose-950/70 text-rose-200 text-[11px] font-bold">
                    ✕
                  </button>
                </div>
              `;
            })
            .join("");
        }

        // Select de Unidade no cadastro de Membro e no Relatório
        if (state.units.length === 0) {
          memberUnitSelect.innerHTML = `<option value="">Cadastre uma unidade primeiro</option>`;
          reportUnitSelect.innerHTML = `<option value="">Sem unidades</option>`;
        } else {
          memberUnitSelect.innerHTML = state.units
            .map((u) => `<option value="${escapeAttr(u.id)}" ${u.id === (state.adminInspectUnitId || state.selectedUnitId) ? "selected" : ""}>${escapeHtml(u.name)} ${u.uf ? `(${escapeHtml(u.uf)})` : ""}</option>`)
            .join("");

          const currentReportUnit = reportUnitSelect.value || state.adminInspectUnitId || state.selectedUnitId || state.units[0].id;
          reportUnitSelect.innerHTML = state.units
            .map((u) => `<option value="${escapeAttr(u.id)}" ${u.id === currentReportUnit ? "selected" : ""}>${escapeHtml(u.name)} ${u.uf ? `(${escapeHtml(u.uf)})` : ""}</option>`)
            .join("");
        }

        // Campo CREF exibido SOMENTE se a categoria selecionada no form for PEF
        const roleVal = document.getElementById("member-role-select").value;
        const crefWrapper = document.getElementById("member-cref-wrapper");
        if (roleVal === "PEF") {
          crefWrapper.classList.remove("hidden");
        } else {
          crefWrapper.classList.add("hidden");
          document.getElementById("member-cref-input").value = "";
        }

        // Equipe da Unidade Selecionada/Inspecionada
        const inspectUnit = state.units.find((u) => u.id === state.adminInspectUnitId);
        document.getElementById("selected-unit-team-title").textContent = inspectUnit
          ? `Equipe da Unidade: ${inspectUnit.name} ${inspectUnit.uf ? `(${inspectUnit.uf})` : ""}`
          : "Equipe da Unidade Selecionada";

        const membersOfInspectUnit = state.members.filter((m) => m.unitId === state.adminInspectUnitId);
        const membersContainer = document.getElementById("unit-members-list");

        if (!inspectUnit) {
          membersContainer.innerHTML = `<div class="col-span-full text-xs adaptive-muted">Selecione ou cadastre uma unidade para visualizar a equipe.</div>`;
        } else if (membersOfInspectUnit.length === 0) {
          membersContainer.innerHTML = `<div class="col-span-full text-xs adaptive-muted">Nenhum membro cadastrado nesta unidade ainda.</div>`;
        } else {
          membersContainer.innerHTML = membersOfInspectUnit
            .map((m) => {
              const isSelected = m.id === state.selectedMemberId;
              const catLabel = m.role === "TE" ? "Treinador Esportivo" : "Profissional de Educação Física";
              return `
                <div class="adaptive-subpanel rounded-xl border p-3.5 flex flex-col justify-between gap-2 ${isSelected ? "border-yellow-400" : ""}">
                  <div>
                    <div class="flex items-center justify-between gap-2">
                      <span class="font-extrabold text-sm">${escapeHtml(m.name)}</span>
                      <span class="px-2 py-0.5 rounded-full text-[10px] font-black bg-yellow-400 text-zinc-950">${escapeHtml(m.role)}</span>
                    </div>
                    <div class="text-xs adaptive-muted mt-0.5">${escapeHtml(catLabel)}</div>
                    <div class="text-[11px] adaptive-muted mt-1">
                      CPF: ${escapeHtml(m.cpf || "—")} • UF: ${escapeHtml(m.uf || "—")}
                      ${m.role === "PEF" && m.cref ? ` • CREF: ${escapeHtml(m.cref)}` : ""}
                    </div>
                  </div>
                  <div class="flex items-center gap-2 pt-2 border-t border-zinc-700/30">
                    <button type="button" data-use-member-id="${escapeAttr(m.id)}" class="btn-use-member flex-1 py-1.5 rounded-lg text-xs font-extrabold bg-yellow-400 hover:bg-yellow-300 text-zinc-950 transition">
                      ${isSelected ? "Ativo na Prancheta ✓" : "Selecionar Treinador"}
                    </button>
                    <button type="button" data-delete-member-id="${escapeAttr(m.id)}" class="btn-delete-member px-2.5 py-1.5 rounded-lg text-xs font-bold bg-rose-950/70 hover:bg-rose-900 text-rose-200 border border-rose-700/40">
                      Excluir
                    </button>
                  </div>
                </div>
              `;
            })
            .join("");
        }

        renderProductivityReport();
      }

      function renderProductivityReport() {
        const monthInput = document.getElementById("report-month-input");
        if (!monthInput.value) {
          const now = new Date();
          const yyyy = now.getFullYear();
          const mm = String(now.getMonth() + 1).padStart(2, "0");
          monthInput.value = `${yyyy}-${mm}`;
        }

        const selectedMonth = monthInput.value; // "YYYY-MM"
        const unitId = document.getElementById("report-unit-select").value || state.adminInspectUnitId || state.selectedUnitId;
        const unit = state.units.find((u) => u.id === unitId);

        const unitHeading = document.getElementById("report-unit-heading");
        const periodHeading = document.getElementById("report-period-heading");
        const totalEl = document.getElementById("report-unit-total");
        const breakdownEl = document.getElementById("report-members-breakdown");

        unitHeading.textContent = unit ? `Unidade: ${unit.name} ${unit.uf ? `(${unit.uf})` : ""}` : "Nenhuma unidade selecionada";
        periodHeading.textContent = `Mês de referência: ${selectedMonth}`;

        if (!unit) {
          totalEl.textContent = "0";
          breakdownEl.innerHTML = `<div class="col-span-full text-xs adaptive-muted">Cadastre e selecione uma unidade para visualizar a produtividade.</div>`;
          return;
        }

        // Fichas desta unidade no mês selecionado
        const unitMonthSheets = state.sheets.filter((s) => {
          const sameUnit = s.unitId === unit.id;
          const dateStr = s.createdAt || s.updatedAt || "";
          const ym = dateStr.slice(0, 7);
          return sameUnit && ym === selectedMonth;
        });

        totalEl.textContent = String(unitMonthSheets.length);

        const unitMembers = state.members.filter((m) => m.unitId === unit.id);
        const countsByMember = new Map();

        unitMembers.forEach((m) => {
          countsByMember.set(m.id, { name: m.name, role: m.role, count: 0 });
        });

        unitMonthSheets.forEach((s) => {
          const key = s.memberId || `name:${s.memberName || "Sem nome"}`;
          if (!countsByMember.has(key)) {
            countsByMember.set(key, {
              name: s.memberName || "Profissional",
              role: s.memberRole || "PEF",
              count: 0
            });
          }
          countsByMember.get(key).count += 1;
        });

        const rows = Array.from(countsByMember.values()).sort((a, b) => b.count - a.count);

        if (rows.length === 0) {
          breakdownEl.innerHTML = `<div class="col-span-full text-xs adaptive-muted">Nenhum membro ou ficha registrada nesta unidade no período selecionado.</div>`;
          return;
        }

        breakdownEl.innerHTML = rows
          .map((item) => `
            <div class="rounded-xl border border-zinc-700/30 p-3 flex items-center justify-between gap-2">
              <div>
                <div class="text-sm font-extrabold">${escapeHtml(item.name)}</div>
                <div class="text-[11px] adaptive-muted">${item.role === "TE" ? "Treinador Esportivo" : "Profissional de Educação Física"}</div>
              </div>
              <div class="px-3 py-1 rounded-lg bg-yellow-400/15 border border-yellow-400/40 text-yellow-500 font-black text-sm">
                ${item.count} ${item.count === 1 ? "ficha" : "fichas"}
              </div>
            </div>
          `)
          .join("");
      }

      function handlePrintProductivityReport() {
        const selectedMonth = document.getElementById("report-month-input").value || "";
        const unitId = document.getElementById("report-unit-select").value || state.adminInspectUnitId || state.selectedUnitId;
        const unit = state.units.find((u) => u.id === unitId);
        const net = state.networks.find((n) => n.id === (unit?.networkId || state.selectedNetworkId));

        const unitMonthSheets = state.sheets.filter((s) => {
          const sameUnit = unit && s.unitId === unit.id;
          const ym = (s.createdAt || s.updatedAt || "").slice(0, 7);
          return sameUnit && ym === selectedMonth;
        });

        const unitMembers = unit ? state.members.filter((m) => m.unitId === unit.id) : [];
        const map = new Map();
        unitMembers.forEach((m) => map.set(m.id, { name: m.name, role: m.role, count: 0 }));
        unitMonthSheets.forEach((s) => {
          const k = s.memberId || `name:${s.memberName}`;
          if (!map.has(k)) map.set(k, { name: s.memberName || "Profissional", role: s.memberRole || "PEF", count: 0 });
          map.get(k).count += 1;
        });

        const list = Array.from(map.values()).sort((a, b) => b.count - a.count);

        const printContainer = document.getElementById("print-sheet-container");
        printContainer.innerHTML = `
          <div style="color:#111;">
            <div class="print-banner-yellow" style="padding:10px 14px;border:2px solid #111;border-radius:6px;margin-bottom:12px;">
              <div style="font-size:14pt;font-weight:900;">DOLPHIN TRAINER — RELATÓRIO DE PRODUTIVIDADE MENSAL</div>
              <div style="font-size:9pt;font-weight:700;">
                Rede: ${escapeHtml(net?.name || "—")} • Unidade: ${escapeHtml(unit?.name || "—")} ${unit?.uf ? `(${escapeHtml(unit.uf)})` : ""} • Mês: ${escapeHtml(selectedMonth)}
              </div>
            </div>

            <div style="font-size:11pt;font-weight:800;margin-bottom:8px;">
              Total de Fichas da Unidade no Mês: ${unitMonthSheets.length}
            </div>

            <table class="print-table">
              <thead>
                <tr>
                  <th>Membro / Treinador</th>
                  <th>Categoria</th>
                  <th style="text-align:center;">Fichas no Mês</th>
                </tr>
              </thead>
              <tbody>
                ${
                  list.length > 0
                    ? list
                        .map(
                          (item) => `
                            <tr>
                              <td><strong>${escapeHtml(item.name)}</strong></td>
                              <td>${item.role === "TE" ? "Treinador Esportivo (TE)" : "Profissional de Educação Física (PEF)"}</td>
                              <td style="text-align:center;font-weight:800;">${item.count}</td>
                            </tr>
                          `
                        )
                        .join("")
                    : `<tr><td colspan="3" style="text-align:center;">Sem registros no período.</td></tr>`
                }
              </tbody>
            </table>
          </div>
        `;

        setTimeout(() => {
          window.print();
        }, 120);
      }

      // -----------------------------------------------------------------------
      // 12. NAVEGAÇÃO ENTRE ABAS E AUTENTICAÇÃO GOOGLE (FIREBASE)
      // -----------------------------------------------------------------------
      function switchTab(tabName) {
        state.activeTab = tabName;
        const workoutView = document.getElementById("view-workout");
        const adminView = document.getElementById("view-admin");
        const btnWorkout = document.getElementById("nav-btn-workout");
        const btnAdmin = document.getElementById("nav-btn-admin");

        if (tabName === "admin") {
          workoutView.classList.add("hidden");
          adminView.classList.remove("hidden");
          btnAdmin.className = "nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-yellow-400 text-zinc-950 transition";
          btnWorkout.className = "nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-zinc-300 hover:text-yellow-300 transition";
          renderAdminView();
        } else {
          adminView.classList.add("hidden");
          workoutView.classList.remove("hidden");
          btnWorkout.className = "nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-bold bg-yellow-400 text-zinc-950 transition";
          btnAdmin.className = "nav-tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-zinc-300 hover:text-yellow-300 transition";
          renderAll();
        }
      }

      async function handleGoogleLogin() {
        const fb = window.DolphinFirebase;
        if (!fb) {
          showToast("Serviço de autenticação carregando, tente novamente em instantes.", "warning");
          return;
        }
        try {
          await fb.signInWithPopup(fb.auth, fb.googleProvider);
          showToast("Login com Google realizado com sucesso!", "success");
        } catch (err) {
          console.error("Erro no login Google:", err);
          if (err.code === "auth/popup-blocked" || err.code === "auth/operation-not-supported-in-this-environment") {
            try {
              await fb.signInWithRedirect(fb.auth, fb.googleProvider);
            } catch (redirErr) {
              showToast(`Não foi possível autenticar via Google: ${redirErr.message}`, "error");
            }
          } else if (err.code !== "auth/popup-closed-by-user") {
            showToast(`Erro ao entrar com Google: ${err.message}`, "error");
          }
        }
      }

      async function handleGoogleLogout() {
        const fb = window.DolphinFirebase;
        if (!fb) return;
        try {
          await fb.signOut(fb.auth);
          showToast("Sessão encerrada.", "info");
        } catch (err) {
          showToast(`Erro ao sair: ${err.message}`, "error");
        }
      }

      function initFirebaseAuthBridge() {
        const fb = window.DolphinFirebase;
        if (!fb) return;

        fb.getRedirectResult(fb.auth).catch(() => {});

        fb.onAuthStateChanged(fb.auth, async (user) => {
          if (user) {
            state.user = user;
            state.storageKeyId = user.uid;
            syncStateFromMemoryBucket();
            attachFirestoreListeners();
            renderAll();
          } else {
            state.user = null;
            state.storageKeyId = "guest-session";
            detachFirestoreListeners();
            syncStateFromMemoryBucket();
            renderAll();
          }
        });
      }

      // -----------------------------------------------------------------------
      // 13. EVENT LISTENERS (DELEGAÇÃO E FORMULÁRIOS)
      // -----------------------------------------------------------------------
      function bindEvents() {
        // Navegação entre abas
        document.getElementById("nav-btn-workout").addEventListener("click", () => switchTab("workout"));
        document.getElementById("nav-btn-admin").addEventListener("click", () => switchTab("admin"));

        // Login / Logout Google
        document.getElementById("btn-google-login").addEventListener("click", handleGoogleLogin);
        document.getElementById("btn-google-logout").addEventListener("click", handleGoogleLogout);

        // Nova ficha limpa
        document.getElementById("btn-quick-new-sheet").addEventListener("click", () => {
          state.currentSheet = createBlankSheet();
          renderAll();
          showToast("Nova ficha em branco iniciada.", "info");
        });

        // Salvar / Salvar e Imprimir
        document.getElementById("btn-save-only").addEventListener("click", () => saveCurrentSheet(false));
        document.getElementById("btn-save-and-print").addEventListener("click", handleSaveAndPrintCurrentSheet);

        // Seletores da barra de Rede -> Unidade -> Membro
        document.getElementById("active-network-select").addEventListener("change", (e) => {
          state.selectedNetworkId = e.target.value;
          const units = state.units.filter((u) => u.networkId === state.selectedNetworkId);
          state.selectedUnitId = units[0]?.id || "";
          state.adminInspectUnitId = state.selectedUnitId;
          const members = state.members.filter((m) => m.unitId === state.selectedUnitId);
          state.selectedMemberId = members[0]?.id || "";
          renderAll();
        });

        document.getElementById("active-unit-select").addEventListener("change", (e) => {
          state.selectedUnitId = e.target.value;
          state.adminInspectUnitId = state.selectedUnitId;
          const members = state.members.filter((m) => m.unitId === state.selectedUnitId);
          state.selectedMemberId = members[0]?.id || "";
          renderAll();
        });

        document.getElementById("active-member-select").addEventListener("change", (e) => {
          state.selectedMemberId = e.target.value;
          const member = getActiveMember();
          if (member) {
            state.currentSheet.memberRole = member.role;
            state.currentSheet.memberName = member.name;
            state.currentSheet.memberCref = member.cref || "";
          }
          renderAll();
        });

        // Campos do aluno
        const studentFieldBindings = [
          { id: "student-name", key: "name" },
          { id: "student-age", key: "age" },
          { id: "student-weight", key: "weight" },
          { id: "student-height", key: "height" },
          { id: "student-gender", key: "gender" },
          { id: "student-level", key: "level" },
          { id: "student-frequency", key: "frequency" },
          { id: "student-frequency-custom", key: "customFrequency" },
          { id: "student-goal", key: "goal" }
        ];

        studentFieldBindings.forEach(({ id, key }) => {
          const el = document.getElementById(id);
          const handler = () => {
            state.currentSheet.student[key] = el.value;
            if (key === "gender") {
              applyGenderTheme(el.value);
            }
            if (key === "weight" || key === "height") {
              const imc = calculateIMC(state.currentSheet.student.weight, state.currentSheet.student.height);
              document.getElementById("imc-value-text").textContent = imc.formatted;
              document.getElementById("imc-status-badge").textContent = imc.situation;
            }
            if (key === "frequency") {
              const wrap = document.getElementById("custom-frequency-wrapper");
              if (el.value === "Personalizado") wrap.classList.remove("hidden");
              else wrap.classList.add("hidden");
            }
            if (key === "goal") {
              document.getElementById("goal-info-text").textContent = GOAL_DESCRIPTIONS[el.value] || "";
            }
          };
          el.addEventListener("input", handler);
          el.addEventListener("change", handler);
        });

        document.getElementById("sheet-validity").addEventListener("change", (e) => {
          state.currentSheet.validityDays = parseInt(e.target.value || "30", 10) || 30;
        });

        document.getElementById("manual-recommendations").addEventListener("input", (e) => {
          state.currentSheet.recommendations = e.target.value;
        });

        // Estado de Saúde (Multi-seleção)
        document.getElementById("health-conditions-list").addEventListener("change", (e) => {
          const cb = e.target.closest(".health-checkbox");
          if (!cb) return;
          const key = cb.dataset.healthKey;
          const arr = new Set(state.currentSheet.healthKeys || []);
          if (cb.checked) arr.add(key);
          else arr.delete(key);
          state.currentSheet.healthKeys = Array.from(arr);
          renderHealthSection();
        });

        document.getElementById("btn-clear-health").addEventListener("click", () => {
          state.currentSheet.healthKeys = [];
          renderHealthSection();
        });

        // Filtro e busca no Banco de Exercícios
        document.getElementById("exercise-group-filter").addEventListener("change", renderExerciseCatalog);
        document.getElementById("exercise-search-input").addEventListener("input", renderExerciseCatalog);

        document.getElementById("exercise-catalog-list").addEventListener("change", (e) => {
          const cb = e.target.closest(".catalog-checkbox");
          if (!cb) return;
          const key = cb.dataset.catalogKey;
          if (cb.checked) state.selectedCatalogKeys.add(key);
          else state.selectedCatalogKeys.delete(key);
          document.getElementById("selected-exercises-count").textContent =
            `${state.selectedCatalogKeys.size} selecionado(s)`;
        });

        // Excluir exercício personalizado na nuvem com confirmação
        document.getElementById("exercise-catalog-list").addEventListener("click", async (e) => {
          const btn = e.target.closest(".btn-delete-custom-ex");
          if (!btn) return;
          const exId = btn.dataset.deleteCustomId;
          const exObj = state.customExercises.find((c) => c.id === exId);
          const ok = await showConfirmModal(
            "Excluir Exercício Personalizado",
            `Deseja excluir o exercício "${exObj?.name || ""}" da sua base na nuvem?`,
            "Excluir"
          );
          if (!ok) return;
          state.selectedCatalogKeys.delete(`custom|||${exId}`);
          await deleteRecordFromCloud("customExercises", exId);
          renderExerciseCatalog();
          showToast("Exercício personalizado excluído.", "success");
        });

        // Adicionar exercícios selecionados à aba ativa
        document.getElementById("btn-add-selected-exercises").addEventListener("click", () => {
          if (state.selectedCatalogKeys.size === 0) {
            showToast("Marque pelo menos um exercício na lista.", "warning");
            return;
          }
          const catalogMap = new Map(getCombinedExerciseCatalog().map((c) => [c.key, c]));
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (!activeDay.rows) activeDay.rows = [];

          let added = 0;
          state.selectedCatalogKeys.forEach((key) => {
            const item = catalogMap.get(key);
            if (item) {
              activeDay.rows.push({
                id: uid("row"),
                exercise: item.name,
                group: item.group,
                sets: "3",
                reps: "10-12",
                technique: "Nenhuma",
                notes: ""
              });
              added += 1;
            }
          });

          state.selectedCatalogKeys.clear();
          renderExerciseCatalog();
          renderWorkoutTabsAndTable();
          showToast(`${added} exercício(s) adicionado(s) a "${activeDay.title}".`, "success");
        });

        // Cadastrar novo exercício personalizado na nuvem
        document.getElementById("btn-create-custom-exercise").addEventListener("click", async () => {
          const nameInput = document.getElementById("custom-ex-name");
          const groupSelect = document.getElementById("custom-ex-group");
          const name = (nameInput.value || "").trim();
          const group = groupSelect.value;

          if (!name) {
            showToast("Digite o nome do exercício personalizado.", "warning");
            return;
          }

          const newEx = {
            id: uid("cex"),
            name,
            group,
            createdAt: new Date().toISOString()
          };

          await saveRecordToCloud("customExercises", newEx.id, newEx);
          nameInput.value = "";
          renderExerciseCatalog();
          showToast(`Exercício "${name}" salvo na sua base na nuvem!`, "success");
        });

        // Abas de Treino (Treino Segunda, Treino Terça, etc.)
        document.getElementById("btn-add-day-tab").addEventListener("click", () => {
          const input = document.getElementById("new-day-tab-name");
          const idx = state.currentSheet.days.length + 1;
          const title = (input.value || "").trim() || `Treino ${idx}`;
          state.currentSheet.days.push({
            id: uid("day"),
            title,
            rows: []
          });
          state.currentSheet.activeDayIndex = state.currentSheet.days.length - 1;
          input.value = "";
          renderWorkoutTabsAndTable();
        });

        document.getElementById("workout-day-tabs").addEventListener("click", (e) => {
          const btn = e.target.closest(".workout-tab-btn");
          if (!btn) return;
          const idx = parseInt(btn.dataset.dayIndex, 10);
          if (!isNaN(idx)) {
            state.currentSheet.activeDayIndex = idx;
            renderWorkoutTabsAndTable();
          }
        });

        document.getElementById("active-day-title-input").addEventListener("input", (e) => {
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (activeDay) {
            activeDay.title = e.target.value;
            const tabButtons = document.querySelectorAll("#workout-day-tabs .workout-tab-btn");
            const activeTabBtn = tabButtons[state.currentSheet.activeDayIndex];
            if (activeTabBtn) {
              activeTabBtn.textContent = `${activeDay.title || "Treino"} (${(activeDay.rows || []).length})`;
            }
          }
        });

        document.getElementById("btn-add-blank-row").addEventListener("click", () => {
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (!activeDay.rows) activeDay.rows = [];
          activeDay.rows.push({
            id: uid("row"),
            exercise: "",
            group: "",
            sets: "",
            reps: "",
            technique: "Nenhuma",
            notes: ""
          });
          renderWorkoutTabsAndTable();
        });

        document.getElementById("btn-delete-day-tab").addEventListener("click", async () => {
          if (state.currentSheet.days.length <= 1) {
            showToast("A ficha precisa manter pelo menos uma aba de treino.", "warning");
            return;
          }
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          const ok = await showConfirmModal(
            "Excluir Aba de Treino",
            `Deseja excluir a aba "${activeDay.title}" e seus exercícios?`,
            "Excluir Aba"
          );
          if (!ok) return;
          state.currentSheet.days.splice(state.currentSheet.activeDayIndex, 1);
          state.currentSheet.activeDayIndex = 0;
          renderWorkoutTabsAndTable();
        });

        // Edição em tempo real das linhas da tabela
        document.getElementById("workout-rows-tbody").addEventListener("input", (e) => {
          const input = e.target.closest(".row-input");
          if (!input) return;
          const tr = input.closest("tr");
          const rIdx = parseInt(tr.dataset.rowIndex, 10);
          const field = input.dataset.field;
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (activeDay && activeDay.rows[rIdx] && field) {
            activeDay.rows[rIdx][field] = input.value;
          }
        });

        document.getElementById("workout-rows-tbody").addEventListener("change", (e) => {
          const select = e.target.closest(".row-input");
          if (!select) return;
          const tr = select.closest("tr");
          const rIdx = parseInt(tr.dataset.rowIndex, 10);
          const field = select.dataset.field;
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (activeDay && activeDay.rows[rIdx] && field) {
            activeDay.rows[rIdx][field] = select.value;
          }
        });

        // Reordenar, duplicar ou remover linhas
        document.getElementById("workout-rows-tbody").addEventListener("click", (e) => {
          const btn = e.target.closest(".row-action-btn");
          if (!btn) return;
          const action = btn.dataset.action;
          const rIdx = parseInt(btn.dataset.rowIndex, 10);
          const activeDay = state.currentSheet.days[state.currentSheet.activeDayIndex];
          if (!activeDay || !activeDay.rows[rIdx]) return;

          if (action === "up" && rIdx > 0) {
            const temp = activeDay.rows[rIdx - 1];
            activeDay.rows[rIdx - 1] = activeDay.rows[rIdx];
            activeDay.rows[rIdx] = temp;
            renderWorkoutTabsAndTable();
          } else if (action === "down" && rIdx < activeDay.rows.length - 1) {
            const temp = activeDay.rows[rIdx + 1];
            activeDay.rows[rIdx + 1] = activeDay.rows[rIdx];
            activeDay.rows[rIdx] = temp;
            renderWorkoutTabsAndTable();
          } else if (action === "duplicate") {
            const copy = { ...deepClone(activeDay.rows[rIdx]), id: uid("row") };
            activeDay.rows.splice(rIdx + 1, 0, copy);
            renderWorkoutTabsAndTable();
          } else if (action === "delete") {
            activeDay.rows.splice(rIdx, 1);
            renderWorkoutTabsAndTable();
          }
        });

        // Histórico de Fichas: Busca, Filtro e Ações (Editar, Imprimir, Excluir)
        document.getElementById("history-search-input").addEventListener("input", renderSavedSheetsHistory);
        document.getElementById("history-validity-filter").addEventListener("change", renderSavedSheetsHistory);

        document.getElementById("saved-sheets-list").addEventListener("click", async (e) => {
          const editBtn = e.target.closest(".btn-edit-sheet");
          if (editBtn) {
            await loadSheetForEditing(editBtn.dataset.editSheetId);
            return;
          }

          const printBtn = e.target.closest(".btn-print-saved-sheet");
          if (printBtn) {
            handlePrintSavedSheetById(printBtn.dataset.printSheetId);
            return;
          }

          const delBtn = e.target.closest(".btn-delete-sheet");
          if (delBtn) {
            await deleteSheetById(delBtn.dataset.deleteSheetId);
          }
        });

        // -------------------------------------------------------------------
        // ABA ADMIN: REDE -> UNIDADES -> MEMBROS & RELATÓRIO
        // -------------------------------------------------------------------
        document.getElementById("form-create-network").addEventListener("submit", async (e) => {
          e.preventDefault();
          const input = document.getElementById("network-name-input");
          const name = (input.value || "").trim();
          if (!name) {
            showToast("Informe o nome da rede.", "warning");
            return;
          }
          const net = {
            id: uid("net"),
            name,
            createdAt: new Date().toISOString()
          };
          state.selectedNetworkId = net.id;
          await saveRecordToCloud("networks", net.id, net);
          input.value = "";
          renderAll();
          showToast(`Rede "${name}" cadastrada!`, "success");
        });

        document.getElementById("admin-networks-list").addEventListener("click", async (e) => {
          const selBtn = e.target.closest(".admin-select-network");
          if (selBtn) {
            state.selectedNetworkId = selBtn.dataset.selectNetworkId;
            const units = state.units.filter((u) => u.networkId === state.selectedNetworkId);
            state.selectedUnitId = units[0]?.id || "";
            state.adminInspectUnitId = state.selectedUnitId;
            renderAll();
            return;
          }

          const delBtn = e.target.closest(".admin-delete-network");
          if (delBtn) {
            const netId = delBtn.dataset.deleteNetworkId;
            const ok = await showConfirmModal("Excluir Rede", "Deseja remover esta rede?", "Excluir");
            if (!ok) return;
            await deleteRecordFromCloud("networks", netId);
            renderAll();
          }
        });

        document.getElementById("form-create-unit").addEventListener("submit", async (e) => {
          e.preventDefault();
          const netId = document.getElementById("unit-network-select").value || state.selectedNetworkId;
          const nameInput = document.getElementById("unit-name-input");
          const cityInput = document.getElementById("unit-city-input");
          const ufInput = document.getElementById("unit-uf-input");

          if (!netId) {
            showToast("Cadastre ou selecione uma Rede antes de criar a Unidade.", "warning");
            return;
          }
          const name = (nameInput.value || "").trim();
          if (!name) {
            showToast("Informe o nome da Unidade.", "warning");
            return;
          }

          const unit = {
            id: uid("unit"),
            networkId: netId,
            name,
            city: (cityInput.value || "").trim(),
            uf: (ufInput.value || "").trim().toUpperCase(),
            createdAt: new Date().toISOString()
          };

          state.selectedNetworkId = netId;
          state.selectedUnitId = unit.id;
          state.adminInspectUnitId = unit.id;

          await saveRecordToCloud("units", unit.id, unit);
          nameInput.value = "";
          cityInput.value = "";
          ufInput.value = "";
          renderAll();
          showToast(`Unidade "${name}" adicionada!`, "success");
        });

        document.getElementById("admin-units-list").addEventListener("click", async (e) => {
          const inspBtn = e.target.closest(".admin-inspect-unit");
          if (inspBtn) {
            const uId = inspBtn.dataset.inspectUnitId;
            state.adminInspectUnitId = uId;
            state.selectedUnitId = uId;
            const members = state.members.filter((m) => m.unitId === uId);
            if (members.length > 0 && !members.some((m) => m.id === state.selectedMemberId)) {
              state.selectedMemberId = members[0].id;
            }
            renderAll();
            return;
          }

          const delBtn = e.target.closest(".admin-delete-unit");
          if (delBtn) {
            const uId = delBtn.dataset.deleteUnitId;
            const ok = await showConfirmModal("Excluir Unidade", "Deseja remover esta unidade?", "Excluir");
            if (!ok) return;
            await deleteRecordFromCloud("units", uId);
            renderAll();
          }
        });

        // Exibir CREF somente quando categoria for PEF
        document.getElementById("member-role-select").addEventListener("change", () => {
          const roleVal = document.getElementById("member-role-select").value;
          const crefWrapper = document.getElementById("member-cref-wrapper");
          if (roleVal === "PEF") {
            crefWrapper.classList.remove("hidden");
          } else {
            crefWrapper.classList.add("hidden");
            document.getElementById("member-cref-input").value = "";
          }
        });

        document.getElementById("form-create-member").addEventListener("submit", async (e) => {
          e.preventDefault();
          const unitId = document.getElementById("member-unit-select").value || state.adminInspectUnitId || state.selectedUnitId;
          const nameInput = document.getElementById("member-name-input");
          const cpfInput = document.getElementById("member-cpf-input");
          const ufSelect = document.getElementById("member-uf-input");
          const roleSelect = document.getElementById("member-role-select");
          const crefInput = document.getElementById("member-cref-input");

          if (!unitId) {
            showToast("Selecione ou cadastre uma Unidade antes de adicionar o membro.", "warning");
            return;
          }

          const name = (nameInput.value || "").trim();
          const cpf = (cpfInput.value || "").trim();
          const uf = ufSelect.value;
          const role = roleSelect.value; // "PEF" ou "TE"
          const cref = role === "PEF" ? (crefInput.value || "").trim() : "";

          if (!name || !cpf) {
            showToast("Preencha Nome e CPF do membro.", "warning");
            return;
          }

          if (role === "PEF" && !cref) {
            showToast("Informe o CREF para Profissional de Educação Física (PEF).", "warning");
            return;
          }

          const unitObj = state.units.find((u) => u.id === unitId);
          const member = {
            id: uid("mem"),
            unitId,
            networkId: unitObj?.networkId || state.selectedNetworkId || "",
            name,
            cpf,
            uf,
            role,
            cref,
            createdAt: new Date().toISOString()
          };

          state.selectedUnitId = unitId;
          state.adminInspectUnitId = unitId;
          state.selectedMemberId = member.id;

          await saveRecordToCloud("members", member.id, member);
          nameInput.value = "";
          cpfInput.value = "";
          crefInput.value = "";
          renderAll();
          showToast(`Membro "${name}" cadastrado na equipe!`, "success");
        });

        document.getElementById("unit-members-list").addEventListener("click", async (e) => {
          const useBtn = e.target.closest(".btn-use-member");
          if (useBtn) {
            const mId = useBtn.dataset.useMemberId;
            state.selectedMemberId = mId;
            const m = state.members.find((item) => item.id === mId);
            if (m && m.unitId) {
              state.selectedUnitId = m.unitId;
              state.currentSheet.memberRole = m.role;
              state.currentSheet.memberName = m.name;
              state.currentSheet.memberCref = m.cref || "";
            }
            renderAll();
            showToast(`${m?.name || "Membro"} selecionado para assinar as fichas.`, "success");
            return;
          }

          const delBtn = e.target.closest(".btn-delete-member");
          if (delBtn) {
            const mId = delBtn.dataset.deleteMemberId;
            const ok = await showConfirmModal("Excluir Membro", "Deseja remover este membro da equipe?", "Excluir");
            if (!ok) return;
            await deleteRecordFromCloud("members", mId);
            renderAll();
          }
        });

        // Relatório de Produtividade Mensal
        document.getElementById("report-month-input").addEventListener("change", renderProductivityReport);
        document.getElementById("report-unit-select").addEventListener("change", renderProductivityReport);
        document.getElementById("btn-print-productivity-report").addEventListener("click", handlePrintProductivityReport);
      }

      // -----------------------------------------------------------------------
      // 14. UTILITÁRIOS DE FORMATAÇÃO E SEGURANÇA HTML
      // -----------------------------------------------------------------------
      function escapeHtml(str) {
        return String(str ?? "")
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#39;");
      }

      function escapeAttr(str) {
        return escapeHtml(str);
      }

      function setValIfNotFocused(id, value) {
        const el = document.getElementById(id);
        if (!el) return;
        if (document.activeElement !== el) {
          el.value = value ?? "";
        }
      }

      function formatDateBR(isoStr) {
        if (!isoStr) return "—";
        const d = new Date(isoStr);
        if (isNaN(d.getTime())) return "—";
        return d.toLocaleDateString("pt-BR");
      }

      // -----------------------------------------------------------------------
      // 15. INICIALIZAÇÃO
      // -----------------------------------------------------------------------
      function boot() {
        syncStateFromMemoryBucket();
        bindEvents();
        renderAll();

        if (window.DolphinFirebase) {
          initFirebaseAuthBridge();
        } else {
          window.addEventListener("dolphin:firebase-ready", initFirebaseAuthBridge, { once: true });
        }
      }

      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", boot);
      } else {
        boot();
      }
    })();
  </script>
</body>
</html>
