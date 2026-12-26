```html
<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Meu Financeiro 2027 — Administração Pessoal</title>

  <!-- Fonte Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    // Configuração do Tailwind com suporte a dark mode via classe e paleta azul-escuro moderna
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            navy: {
              950: '#060c18',
              900: '#0b1222',
              850: '#101a2e',
              800: '#15213b',
              700: '#1f3052',
              600: '#2d436e',
            },
            mp: {
              400: '#38bdf8',
              500: '#009ee3',
              600: '#0284c7',
            },
          },
        },
      },
    };
  </script>

  <!-- D3.js v7 para gráficos interativos SVG de alta definição -->
  <script src="https://d3js.org/d3.v7.min.js"></script>

  <style>
    /* Configurações base e suavidade tipográfica */
    html {
      scroll-behavior: smooth;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }

    body {
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* Números tabulares para alinhamento perfeito de valores monetários */
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* Fundo com leve brilho radial no tema escuro */
    .dark body {
      background-color: #060c18;
      background-image:
        radial-gradient(ellipse 80% 50% at 15% -10%, rgba(16, 185, 129, 0.11), transparent 60%),
        radial-gradient(ellipse 70% 45% at 85% -10%, rgba(0, 158, 227, 0.12), transparent 60%);
      background-attachment: fixed;
    }

    body {
      background-color: #f1f5f9;
      background-image:
        radial-gradient(ellipse 75% 40% at 15% -10%, rgba(16, 185, 129, 0.09), transparent 60%),
        radial-gradient(ellipse 70% 40% at 85% -10%, rgba(0, 158, 227, 0.09), transparent 60%);
      background-attachment: fixed;
    }

    /* Scrollbar discreta e elegante */
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.3);
      border-radius: 9999px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(148, 163, 184, 0.5);
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Slider customizado */
    input[type='range'] {
      -webkit-appearance: none;
      appearance: none;
      height: 6px;
      border-radius: 9999px;
      outline: none;
    }
    input[type='range']::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      border-radius: 9999px;
      background: #10b981;
      border: 2px solid #ffffff;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
      transition: transform 0.15s ease;
    }
    input[type='range']::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }
    input[type='range']::-moz-range-thumb {
      width: 18px;
      height: 18px;
      border-radius: 9999px;
      background: #10b981;
      border: 2px solid #ffffff;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
    }

    /* Animação suave de entrada das abas e modais */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-fade-in {
      animation: fadeSlideUp 0.24s ease-out forwards;
    }

    @keyframes popIn {
      from {
        opacity: 0;
        transform: scale(0.96);
      }
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
    .animate-pop-in {
      animation: popIn 0.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Efeito visual Mercado Pago para os cards de Cofrinho */
    .mp-card-glow {
      position: relative;
      overflow: hidden;
    }
    .mp-card-glow::before {
      content: '';
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(circle at top right, rgba(0, 158, 227, 0.14), transparent 55%);
    }

    /* Tooltip flutuante dos gráficos D3 */
    #chart-tooltip {
      pointer-events: none;
      transition: opacity 0.12s ease;
      z-index: 60;
    }
  </style>
</head>
<body class="text-slate-800 dark:text-slate-100 min-h-screen flex flex-col transition-colors duration-200">

  <!-- Cabeçalho Fixo Superior -->
  <header class="sticky top-0 z-40 backdrop-blur-xl bg-white/85 dark:bg-navy-900/85 border-b border-slate-200/80 dark:border-navy-700/70">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex items-center justify-between gap-2">
      <!-- Marca e Título -->
      <div class="flex items-center gap-2.5 sm:gap-3 min-w-0">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-sky-500 flex items-center justify-center shadow-lg shadow-emerald-500/20 shrink-0">
          <!-- Ícone inline SVG de carteira/crescimento -->
          <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
          </svg>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg font-bold tracking-tight truncate text-slate-900 dark:text-white">
              Meu Financeiro <span class="text-emerald-600 dark:text-emerald-400">2027</span>
            </h1>
            <span id="save-badge" class="hidden sm:inline-flex items-center gap-1.5 text-[11px] font-medium px-2 py-0.5 rounded-full bg-emerald-500/10 text-emerald-700 dark:text-emerald-300 border border-emerald-500/20">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
              Salvo
            </span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-500 dark:text-slate-400 truncate">
            Controle pessoal em R$ • Auto-save ativo
          </p>
        </div>
      </div>

      <!-- Ações do Cabeçalho -->
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <!-- Botão Editar Renda Rápida -->
        <button
          type="button"
          onclick="openIncomeModal()"
          title="Configurar renda mensal e benefícios"
          class="hidden sm:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-700 dark:text-emerald-300 border border-emerald-500/25 transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          Editar Renda
        </button>

        <!-- Botão Dados (Exportar / Importar / Resetar) -->
        <button
          type="button"
          onclick="openDataModal()"
          title="Exportar, importar ou resetar dados"
          class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-navy-800 dark:hover:bg-navy-700 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-navy-600 transition min-h-[40px]"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4" />
          </svg>
          <span class="hidden sm:inline">Dados JSON</span>
        </button>

        <!-- Alternar Tema Escuro / Claro -->
        <button
          type="button"
          id="theme-toggle-btn"
          onclick="toggleTheme()"
          title="Alternar tema escuro/claro"
          aria-label="Alternar tema"
          class="inline-flex items-center justify-center w-10 h-10 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-navy-800 dark:hover:bg-navy-700 text-slate-700 dark:text-amber-300 border border-slate-200 dark:border-navy-600 transition"
        >
          <svg id="theme-icon-sun" class="w-5 h-5 hidden dark:block" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <svg id="theme-icon-moon" class="w-5 h-5 block dark:hidden text-slate-700" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Navegação de Abas (Desktop) -->
    <div class="hidden md:block border-t border-slate-200/70 dark:border-navy-700/60 bg-slate-50/70 dark:bg-navy-950/50">
      <nav class="max-w-7xl mx-auto px-6 py-2 flex items-center gap-1.5" aria-label="Abas principais">
        <button data-tab="dashboard" onclick="switchTab('dashboard')" class="tab-btn-desktop px-4 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2"></button>
        <button data-tab="despesas" onclick="switchTab('despesas')" class="tab-btn-desktop px-4 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2"></button>
        <button data-tab="cofrinhos" onclick="switchTab('cofrinhos')" class="tab-btn-desktop px-4 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2"></button>
        <button data-tab="decimo" onclick="switchTab('decimo')" class="tab-btn-desktop px-4 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2"></button>
        <button data-tab="projecoes" onclick="switchTab('projecoes')" class="tab-btn-desktop px-4 py-2 rounded-xl text-sm font-semibold transition flex items-center gap-2"></button>
      </nav>
    </div>
  </header>

  <!-- Barra de Seleção de Mês (Jan a Dez 2027) -->
  <section class="max-w-7xl w-full mx-auto px-3 sm:px-6 pt-4">
    <div class="rounded-2xl bg-white dark:bg-navy-900 border border-slate-200 dark:border-navy-700/80 shadow-sm p-2.5 sm:p-3 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5">
      <div class="flex items-center gap-1.5 min-w-0">
        <button
          type="button"
          onclick="changeMonth(-1)"
          aria-label="Mês anterior"
          class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-navy-800 dark:hover:bg-navy-700 text-slate-600 dark:text-slate-300 shrink-0 transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>

        <!-- Pills dos 12 meses de 2027 -->
        <div id="month-pills" class="flex items-center gap-1 overflow-x-auto no-scrollbar py-0.5 flex-1"></div>

        <button
          type="button"
          onclick="changeMonth(1)"
          aria-label="Próximo mês"
          class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-navy-800 dark:hover:bg-navy-700 text-slate-600 dark:text-slate-300 shrink-0 transition"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>

      <!-- Resumo rápido do mês selecionado -->
      <div id="month-quick-status" class="flex items-center justify-between sm:justify-end gap-3 px-2 lg:px-1 text-xs shrink-0"></div>
    </div>
  </section>

  <!-- Conteúdo Principal -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 pt-4 pb-28 md:pb-12">
    <!-- Aba 1: Visão Geral (Dashboard) -->
    <div id="tab-dashboard" class="tab-panel animate-fade-in space-y-5"></div>

    <!-- Aba 2: Despesas Fixas e Renda -->
    <div id="tab-despesas" class="tab-panel hidden animate-fade-in space-y-5"></div>

    <!-- Aba 3: Cofrinhos e Saldo Principal (Mercado Pago) -->
    <div id="tab-cofrinhos" class="tab-panel hidden animate-fade-in space-y-5"></div>

    <!-- Aba 4: 13º Salário 2027 -->
    <div id="tab-decimo" class="tab-panel hidden animate-fade-in space-y-5"></div>

    <!-- Aba 5: Projeções CDI Detalhadas -->
    <div id="tab-projecoes" class="tab-panel hidden animate-fade-in space-y-5"></div>
  </main>

  <!-- Navegação Inferior (Mobile) -->
  <nav
    class="md:hidden fixed bottom-0 left-0 right-0 z-40 backdrop-blur-xl bg-white/95 dark:bg-navy-900/95 border-t border-slate-200 dark:border-navy-700/80 px-1 pt-1.5 pb-[max(0.5rem,env(safe-area-inset-bottom))]"
    aria-label="Navegação inferior"
  >
    <div class="grid grid-cols-5 gap-0.5">
      <button data-tab="dashboard" onclick="switchTab('dashboard')" class="tab-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl transition"></button>
      <button data-tab="despesas" onclick="switchTab('despesas')" class="tab-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl transition"></button>
      <button data-tab="cofrinhos" onclick="switchTab('cofrinhos')" class="tab-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl transition"></button>
      <button data-tab="decimo" onclick="switchTab('decimo')" class="tab-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl transition"></button>
      <button data-tab="projecoes" onclick="switchTab('projecoes')" class="tab-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl transition"></button>
    </div>
  </nav>

  <!-- Input oculto para importação de JSON -->
  <input id="import-file-input" type="file" accept=".json,application/json" class="hidden" />

  <!-- Tooltip Flutuante para Gráficos D3 -->
  <div
    id="chart-tooltip"
    class="fixed opacity-0 bg-slate-900/95 dark:bg-navy-950/95 text-white text-xs rounded-xl px-3 py-2 shadow-xl border border-slate-700/80 backdrop-blur-md max-w-[240px]"
  ></div>

  <!-- Container de Modais Customizados (Sem alert/confirm nativos) -->
  <div
    id="modal-backdrop"
    class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-3 sm:p-4"
    onclick="handleBackdropClick(event)"
  >
    <div
      id="modal-dialog"
      class="animate-pop-in w-full max-w-lg max-h-[90vh] overflow-y-auto custom-scroll rounded-2xl bg-white dark:bg-navy-900 border border-slate-200 dark:border-navy-700 shadow-2xl"
    >
      <div class="flex items-center justify-between px-5 py-4 border-b border-slate-200 dark:border-navy-700 sticky top-0 bg-white dark:bg-navy-900 z-10">
        <h3 id="modal-title" class="text-base font-bold text-slate-900 dark:text-white"></h3>
        <button
          type="button"
          onclick="closeModal()"
          aria-label="Fechar janela"
          class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 dark:hover:bg-navy-800 dark:text-slate-400 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="modal-body" class="p-5"></div>
    </div>
  </div>

  <!-- Container de Notificações Toast -->
  <div
    id="toast-container"
    class="fixed top-20 right-3 sm:right-6 z-50 flex flex-col gap-2 max-w-xs w-[calc(100%-1.5rem)] sm:w-auto pointer-events-none"
  ></div>

  <script>
    /* ==========================================================================
     *  MEU FINANCEIRO 2027 — ARQUITETURA E LÓGICA DA APLICAÇÃO
     *  - Persistência automática em localStorage com tratamento de erro
     *  - Estado reativo centralizado (re-renderiza abas e gráficos D3)
     *  - Cálculos em centavos/arredondamento seguro para evitar erros de float
     *  - Modais e Toasts próprios (zero alert() ou confirm())
     * ========================================================================== */

    const STORAGE_KEY = 'meu_financeiro_2027_v1';
    const MONTHS_2027 = [
      { key: '2027-01', short: 'Jan', full: 'Janeiro' },
      { key: '2027-02', short: 'Fev', full: 'Fevereiro' },
      { key: '2027-03', short: 'Mar', full: 'Março' },
      { key: '2027-04', short: 'Abr', full: 'Abril' },
      { key: '2027-05', short: 'Mai', full: 'Maio' },
      { key: '2027-06', short: 'Jun', full: 'Junho' },
      { key: '2027-07', short: 'Jul', full: 'Julho' },
      { key: '2027-08', short: 'Ago', full: 'Agosto' },
      { key: '2027-09', short: 'Set', full: 'Setembro' },
      { key: '2027-10', short: 'Out', full: 'Outubro' },
      { key: '2027-11', short: 'Nov', full: 'Novembro' },
      { key: '2027-12', short: 'Dez', full: 'Dezembro' },
    ];

    const CATEGORY_META = {
      casa: {
        id: 'casa',
        title: 'Categoria A — Casa',
        shortTitle: 'Casa',
        subtitle: 'Divisão por 3 adultos (minha parte de 1/3)',
        color: '#38bdf8',
        badgeClass: 'bg-sky-500/15 text-sky-600 dark:text-sky-300 border-sky-500/25',
        barClass: 'bg-sky-500',
      },
      saude: {
        id: 'saude',
        title: 'Categoria B — Saúde & Tratamento',
        shortTitle: 'Saúde',
        subtitle: 'Cuidados contínuos e terapia mensal',
        color: '#a78bfa',
        badgeClass: 'bg-violet-500/15 text-violet-600 dark:text-violet-300 border-violet-500/25',
        barClass: 'bg-violet-500',
      },
      faculdade: {
        id: 'faculdade',
        title: 'Categoria C — Faculdade & Pessoal',
        shortTitle: 'Faculdade/Pessoal',
        subtitle: 'Sem mensalidade e com meia-passagem estudantil',
        color: '#f59e0b',
        badgeClass: 'bg-amber-500/15 text-amber-700 dark:text-amber-300 border-amber-500/25',
        barClass: 'bg-amber-500',
      },
    };

    const TAB_META = [
      {
        id: 'dashboard',
        label: 'Visão Geral',
        short: 'Início',
        icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zm10 0a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zm10 0a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z" />',
      },
      {
        id: 'despesas',
        label: 'Despesas Fixas',
        short: 'Contas',
        icon: '<path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />',
      },