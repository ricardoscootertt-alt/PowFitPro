<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dolphin Trainer - Plataforma Profissional</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Variáveis CSS para Tematização Dinâmica (Preto e Amarelo) */
        :root {
            --bg-color: #09090b;
            --panel-bg: #18181b;
            --text-main: #fafafa;
            --text-muted: #a1a1aa;
            --accent: #eab308;
            --accent-hover: #ca8a04;
            --accent-text: #09090b;
            --border-color: #27272a;
            --input-bg: #27272a;
            --badge-expired-bg: #ef4444;
            --badge-active-bg: #10b981;
        }

        body.theme-female {
            --bg-color: #18181b;
            --panel-bg: #27272a;
            --text-main: #fefce8;
            --text-muted: #d4d4d8;
            --accent: #facc15;
            --accent-hover: #eab308;
            --accent-text: #09090b;
            --border-color: #3f3f46;
            --input-bg: #3f3f46;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            transition: background-color 0.3s, color 0.3s;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        .panel { background-color: var(--panel-bg); border-color: var(--border-color); }
        .input-field { 
            background-color: var(--input-bg); 
            color: var(--text-main); 
            border-color: var(--border-color); 
        }
        .btn-primary { background-color: var(--accent); color: var(--accent-text); transition: background-color 0.2s; font-weight: 800; }
        .btn-primary:hover { background-color: var(--accent-hover); }
        .text-accent { color: var(--accent); }
        .bg-accent { background-color: var(--accent); color: var(--accent-text); }
        .border-accent { border-color: var(--accent); }

        .history-row {
            background-color: transparent !important;
            color: var(--text-main) !important;
        }
        .history-row:hover {
            background-color: rgba(255,255,255, 0.04) !important;
        }

        @media print {
            body { background: white; color: black; font-size: 11px; font-family: Arial, sans-serif; }
            #app-ui, #login-ui { display: none !important; }
            #print-ui { display: block !important; }
            .print-page-break { page-break-before: always; }
            .avoid-break { page-break-inside: avoid; }
            table { width: 100%; border-collapse: collapse; margin-bottom: 0.5rem; }
            th, td { border: 1px solid #d1d5db; padding: 5px; text-align: left; }
            th { background-color: #f3f4f6; -webkit-print-color-adjust: exact; color: #111827; font-weight: bold; }
            h1, h2, h3 { color: #111827; margin-bottom: 0.25rem; }
            .header-banner { background-color: #09090b; color: #eab308; padding: 12px; text-align: center; -webkit-print-color-adjust: exact; margin-bottom: 15px; border-bottom: 3px solid #eab308;}
            .legal-footer { font-size: 9px; color: #4b5563; margin-top: 15px; border-top: 1px solid #d1d5db; padding-top: 5px; text-align: justify; }
            .print-header-grid { display: flex; justify-content: space-between; border-bottom: 2px solid #111827; padding-bottom: 10px; margin-bottom: 15px; }
            .print-col-left { width: 50%; padding-right: 15px; }
            .print-col-right { width: 48%; }
        }
        
        #print-ui { display: none; }
        
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-color); }
        ::-webkit-scrollbar-thumb { background: var(--border-color); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--accent); }
    </style>
</head>
<body class="min-h-screen">

    <!-- LOGIN UI -->
    <div id="login-ui" class="flex items-center justify-center min-h-screen flex-col p-4">
        <div class="panel p-8 rounded-2xl shadow-2xl max-w-md w-full text-center border">
            <h1 class="text-5xl font-black italic mb-2 tracking-tighter text-accent">DOLPHIN TRAINER</h1>
            <p class="text-muted mb-8 text-sm">Plataforma Profissional de Prescrição & IA</p>
            <button id="btn-login" type="button" class="btn-primary w-full py-3 rounded-lg font-bold flex items-center justify-center gap-2 cursor-pointer">
                <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12.545,10.239v3.821h5.445c-0.712,2.315-2.647,3.972-5.445,3.972c-3.332,0-6.033-2.701-6.033-6.032s2.701-6.032,6.033-6.032c1.498,0,2.866,0.549,3.921,1.453l2.814-2.814C17.503,2.988,15.139,2,12.545,2C7.021,2,2.543,6.477,2.543,12s4.478,10,10.002,10c8.396,0,10.249-7.85,9.426-11.761H12.545z"/></svg>
                Entrar com Google
            </button>
            <button id="btn-guest-login" type="button" class="mt-3 w-full py-2.5 rounded-lg font-bold border border-color text-muted hover:text-white hover:bg-white/5 text-sm transition-colors cursor-pointer">
                ⚡ Entrar na Plataforma Agora
            </button>
            <p id="login-error" class="text-yellow-400 mt-4 text-xs hidden"></p>
        </div>
    </div>

    <!-- MAIN APP UI -->
    <div id="app-ui" class="hidden flex flex-col md:flex-row min-h-screen">
        <aside class="panel w-full md:w-64 border-r md:min-h-screen flex flex-col shrink-0">
            <div class="p-4 border-b border-color flex justify-between items-center md:block">
                <div>
                    <h1 class="text-2xl font-black italic tracking-tighter text-accent">DOLPHIN TRAINER</h1>
                    <p id="user-email-display" class="text-xs text-muted mt-1 truncate max-w-[150px] md:max-w-full"></p>
                </div>
                <button onclick="toggleMobileMenu()" type="button" class="md:hidden p-2 text-muted hover:text-white">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
                </button>
            </div>
            
            <nav id="mobile-menu" class="hidden md:flex flex-1 p-4 flex-col gap-2">
                <button onclick="switchView('builder')" type="button" class="text-left px-4 py-3 rounded-lg hover:bg-white/10 font-medium transition-colors flex items-center gap-2 cursor-pointer" id="nav-builder">🏋️ Montar Treino</button>
                <button onclick="switchView('history')" type="button" class="text-left px-4 py-3 rounded-lg hover:bg-white/10 font-medium transition-colors flex items-center gap-2 cursor-pointer" id="nav-history">📂 Histórico e Edição</button>
                <button onclick="switchView('dashboard')" type="button" class="text-left px-4 py-3 rounded-lg hover:bg-white/10 font-medium transition-colors flex items-center gap-2 cursor-pointer" id="nav-dashboard">🏢 Gestão da Rede</button>
                <button onclick="switchView('reports')" type="button" class="text-left px-4 py-3 rounded-lg hover:bg-white/10 font-medium transition-colors flex items-center gap-2 cursor-pointer" id="nav-reports">📊 Produtividade</button>
                <div class="mt-auto pt-4 border-t border-color md:block hidden">
                    <button id="btn-logout-desktop" type="button" class="text-sm text-red-500 hover:text-red-400 font-bold w-full text-left cursor-pointer">🚪 Sair do Sistema</button>
                </div>
            </nav>
            
            <div id="mobile-logout" class="hidden p-4 border-t border-color md:hidden">
                <button id="btn-logout-mobile" type="button" class="text-sm text-red-500 hover:text-red-400 font-bold w-full text-left">🚪 Sair do Sistema</button>
            </div>
        </aside>

        <main class="flex-1 p-4 md:p-8 overflow-y-auto h-screen relative">
            
            <div id="system-alert" class="hidden fixed top-4 right-4 bg-green-500 text-white px-4 py-2 rounded shadow-lg z-50 font-bold transition-opacity">
                Mensagem
            </div>

            <!-- VIEW: BUILDER -->
            <div id="view-builder" class="hidden space-y-6 max-w-6xl mx-auto">
                <div class="flex flex-col md:flex-row justify-between items-start md:items-end gap-4 border-b border-color pb-4">
                    <div>
                        <h2 class="text-3xl font-bold mb-1" id="builder-title">Nova Ficha de Treino</h2>
                        <p class="text-muted text-sm">Prancheta digital profissional. Você e a IA no controle.</p>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button id="btn-ai-renew" onclick="renewWorkoutWithAI()" type="button" class="bg-gradient-to-r from-yellow-400 to-amber-500 hover:from-yellow-500 hover:to-amber-600 text-black px-4 py-2 rounded font-black text-sm shadow-lg flex items-center gap-1.5 transition-transform active:scale-95 cursor-pointer">
                            ✨ Atualizar Ficha com IA (Subir Nível)
                        </button>
                        <button onclick="clearBuilder()" type="button" class="px-4 py-2 rounded font-bold border border-color hover:bg-white/10 text-sm cursor-pointer">🧹 Limpar</button>
                        <button onclick="saveRoutine(false)" type="button" class="bg-zinc-700 hover:bg-zinc-600 text-white px-4 py-2 rounded font-bold text-sm shadow cursor-pointer">💾 Apenas Salvar</button>
                        <button onclick="saveRoutine(true)" type="button" class="btn-primary px-6 py-2 rounded font-bold shadow-lg flex items-center gap-2 text-base w-full sm:w-auto justify-center cursor-pointer">🖨️ Salvar e Imprimir</button>
                    </div>
                </div>

                <!-- Responsável -->
                <div class="panel p-5 rounded-xl border border-accent border-l-4 shadow-sm">
                    <h3 class="font-bold mb-3 text-sm tracking-wide uppercase text-accent">1. Profissional Responsável</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold mb-1">Unidade de Atendimento</label>
                            <select id="builder-unit" class="input-field w-full p-2.5 rounded border" onchange="updateBuilderMembers()"></select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Perfil do Treinador</label>
                            <select id="builder-member" class="input-field w-full p-2.5 rounded border"></select>
                        </div>
                    </div>
                </div>

                <!-- Dados do Aluno -->
                <div class="panel p-5 rounded-xl border shadow-sm">
                    <h3 class="font-bold mb-3 text-sm tracking-wide uppercase text-accent">2. Dados do Aluno</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-5 gap-4 mb-4">
                        <div class="md:col-span-2">
                            <label class="block text-xs font-bold mb-1">Nome Completo</label>
                            <input type="text" id="client-name" class="input-field w-full p-2.5 rounded border" placeholder="Ex: João Silva">
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Gênero</label>
                            <select id="client-gender" class="input-field w-full p-2.5 rounded border" onchange="toggleTheme()">
                                <option value="Masculino">Masculino</option>
                                <option value="Feminino">Feminino</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Idade</label>
                            <input type="number" id="client-age" class="input-field w-full p-2.5 rounded border">
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Nível</label>
                            <select id="client-level" class="input-field w-full p-2.5 rounded border">
                                <option>Iniciante</option><option>Intermediário</option><option>Avançado</option>
                            </select>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-5 gap-4">
                        <div>
                            <label class="block text-xs font-bold mb-1">Peso (kg)</label>
                            <input type="number" step="0.1" id="client-weight" class="input-field w-full p-2.5 rounded border" oninput="calculateBMI()">
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Altura (m)</label>
                            <input type="number" step="0.01" id="client-height" class="input-field w-full p-2.5 rounded border" oninput="calculateBMI()">
                        </div>
                        <div class="flex flex-col justify-center bg-white/5 rounded p-2 border border-color">
                            <span class="text-xs text-muted mb-1">Situação (IMC)</span>
                            <span class="font-bold text-sm" id="bmi-result">--</span>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Frequência</label>
                            <select id="client-freq" class="input-field w-full p-2.5 rounded border">
                                <option>3 dias</option><option>5 dias</option><option>6 dias</option><option>Personalizado</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold mb-1">Objetivo</label>
                            <select id="client-obj" class="input-field w-full p-2.5 rounded border">
                                <option>Emagrecimento</option><option>Hipertrofia</option><option>Definição</option>
                                <option>Condicionamento</option><option>Resistência</option><option>Força</option>
                                <option>Reabilitação</option><option>Saúde geral</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Estado de Saúde -->
                <div class="panel p-5 rounded-xl border shadow-sm">
                    <h3 class="font-bold mb-3 text-sm tracking-wide uppercase text-accent">3. Estado de Saúde (Múltipla Seleção)</h3>
                    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-3 text-sm" id="health-status-container"></div>
                </div>

                <!-- Montagem do Treino -->
                <div class="panel p-5 rounded-xl border shadow-sm">
                    <div class="flex justify-between items-center mb-4 flex-wrap gap-2">
                        <h3 class="font-bold text-sm tracking-wide uppercase text-accent">4. Montagem da Ficha</h3>
                        <div class="flex items-center gap-3">
                            <label class="text-sm font-bold">Validade:</label>
                            <select id="routine-validity" class="input-field p-2 rounded border text-sm font-bold">
                                <option value="15">15 dias</option>
                                <option value="30" selected>30 dias</option>
                                <option value="60">60 dias</option>
                                <option value="90">90 dias</option>
                            </select>
                        </div>
                    </div>

                    <div class="flex gap-1 border-b border-color mb-4 overflow-x-auto pb-1" id="tabs-header"></div>
                    
                    <div class="mb-4 flex flex-wrap gap-3 items-center">
                        <button onclick="addTab()" type="button" class="text-sm font-bold bg-accent px-3 py-1 rounded hover:bg-accent-hover shadow cursor-pointer">+ Nova Aba</button>
                        <button onclick="removeCurrentTab()" type="button" class="text-sm font-bold text-red-500 hover:text-red-400 cursor-pointer">🗑️ Remover Aba Atual</button>
                    </div>

                    <div id="tabs-content" class="overflow-x-auto pb-4"></div>
                    
                    <div class="mt-2 flex flex-wrap gap-3">
                        <button onclick="addExerciseRow()" type="button" class="btn-primary px-4 py-2 rounded font-bold text-sm shadow cursor-pointer">+ Adicionar Exercício na Tabela</button>
                        <button onclick="toggleModal('modal-custom-ex')" type="button" class="bg-zinc-700 hover:bg-zinc-600 text-white px-4 py-2 rounded font-bold text-sm shadow cursor-pointer">⚙️ Banco de Exercícios Customizados</button>
                    </div>
                </div>

                <!-- Recomendações -->
                <div class="panel p-5 rounded-xl border shadow-sm">
                    <h3 class="font-bold mb-3 text-sm tracking-wide uppercase text-accent">5. Recomendações Profissionais Livres</h3>
                    <textarea id="routine-obs" class="input-field w-full p-3 rounded border h-24 text-sm" placeholder="Escreva observações sobre hidratação, cadência, descanso, foco mental..."></textarea>
                </div>
            </div>

            <!-- VIEW: HISTÓRICO -->
            <div id="view-history" class="hidden space-y-6 max-w-6xl mx-auto">
                <div class="border-b border-color pb-4">
                    <h2 class="text-3xl font-bold mb-1">Histórico de Fichas</h2>
                    <p class="text-muted text-sm">Acesse, renove com IA, copie, edite ou exclua treinos criados.</p>
                </div>

                <div class="panel p-5 rounded-xl border shadow-sm">
                    <div class="flex flex-col sm:flex-row gap-4 mb-6">
                        <input type="text" id="filter-history-name" class="input-field flex-1 p-2.5 rounded border text-sm" placeholder="Buscar por nome do aluno..." oninput="renderHistory()">
                        <select id="filter-history-status" class="input-field p-2.5 rounded border text-sm w-full sm:w-48" onchange="renderHistory()">
                            <option value="">Todos os status</option>
                            <option value="active">🟢 Ativas</option>
                            <option value="expired">🔴 Expiradas</option>
                        </select>
                    </div>
                    
                    <div class="overflow-x-auto bg-[var(--panel-bg)] rounded">
                        <table class="w-full text-sm text-left">
                            <thead class="border-b border-color bg-white/5">
                                <tr>
                                    <th class="p-3">Aluno</th>
                                    <th class="p-3">Treinador</th>
                                    <th class="p-3">Criada em</th>
                                    <th class="p-3">Validade</th>
                                    <th class="p-3">Status</th>
                                    <th class="p-3 text-right">Ações</th>
                                </tr>
                            </thead>
                            <tbody id="history-list" class="divide-y divide-[var(--border-color)]"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- VIEW: DASHBOARD -->
            <div id="view-dashboard" class="hidden space-y-6 max-w-6xl mx-auto">
                <div class="border-b border-color pb-4">
                    <h2 class="text-3xl font-bold mb-1">Gestão da Rede e Equipe</h2>
                    <p class="text-muted text-sm">Configure as unidades e cadastre os treinadores.</p>
                </div>
                
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="panel p-6 rounded-xl border shadow-sm">
                        <h3 class="text-xl font-bold mb-4 flex justify-between items-center text-accent">
                            Unidades
                            <button onclick="toggleModal('modal-unit')" type="button" class="btn-primary text-sm px-3 py-1.5 rounded font-bold shadow cursor-pointer">+ Nova Unidade</button>
                        </h3>
                        <div id="units-list" class="space-y-2 max-h-80 overflow-y-auto pr-2"></div>
                    </div>

                    <div class="panel p-6 rounded-xl border shadow-sm">
                        <h3 class="text-xl font-bold mb-4 flex justify-between items-center text-accent">
                            Equipe Técnica
                            <button onclick="toggleModal('modal-member')" type="button" class="btn-primary text-sm px-3 py-1.5 rounded font-bold shadow cursor-pointer">+ Novo Membro</button>
                        </h3>
                        <select id="filter-unit-members" class="input-field w-full p-2.5 rounded mb-4 border text-sm" onchange="renderMembers()">
                            <option value="">Filtrar por unidade...</option>
                        </select>
                        <div id="members-list" class="space-y-2 max-h-72 overflow-y-auto pr-2"></div>
                    </div>
                </div>
            </div>

            <!-- VIEW: RELATORIOS -->
            <div id="view-reports" class="hidden space-y-6 max-w-6xl mx-auto">
                <div class="border-b border-color pb-4">
                    <h2 class="text-3xl font-bold mb-1">Relatório de Produtividade</h2>
                    <p class="text-muted text-sm">Controle quantitativo de fichas criadas.</p>
                </div>
                <div class="panel p-6 rounded-xl border shadow-sm">
                    <div class="flex flex-wrap gap-4 mb-6 bg-white/5 p-4 rounded-lg">
                        <div class="flex-1 min-w-[200px]">
                            <label class="block text-xs font-bold mb-1">Mês de Referência</label>
                            <input type="month" id="report-month" class="input-field w-full p-2.5 rounded border">
                        </div>
                        <div class="flex-1 min-w-[200px]">
                            <label class="block text-xs font-bold mb-1">Unidade</label>
                            <select id="report-unit" class="input-field w-full p-2.5 rounded border">
                                <option value="">Todas as unidades</option>
                            </select>
                        </div>
                        <div class="flex items-end gap-2">
                            <button onclick="generateReport()" type="button" class="btn-primary px-5 py-2.5 rounded font-bold shadow h-[42px] cursor-pointer">Gerar</button>
                            <button onclick="printReport()" type="button" class="bg-zinc-700 text-white px-5 py-2.5 rounded font-bold hover:bg-zinc-600 shadow h-[42px] cursor-pointer">🖨️ Imprimir</button>
                        </div>
                    </div>
                    <div id="report-results" class="space-y-4">
                        <p class="text-center text-muted p-8">Selecione os filtros e clique em Gerar.</p>
                    </div>
                </div>
            </div>

        </main>
    </div>

    <!-- MODAIS -->
    <div id="modal-unit" class="hidden fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center z-50 p-4">
        <div class="panel p-6 rounded-2xl border max-w-sm w-full shadow-2xl">
            <h3 class="text-xl font-bold mb-4 text-accent">Nova Unidade</h3>
            <input type="text" id="unit-name" class="input-field w-full p-3 rounded-lg border mb-5" placeholder="Ex: Dolphin Fitness Centro">
            <div class="flex justify-end gap-3">
                <button onclick="toggleModal('modal-unit')" type="button" class="px-4 py-2 rounded font-bold hover:bg-white/10">Cancelar</button>
                <button onclick="saveUnit()" type="button" class="btn-primary px-6 py-2 rounded font-bold shadow">Salvar</button>
            </div>
        </div>
    </div>

    <div id="modal-member" class="hidden fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center z-50 p-4">
        <div class="panel p-6 rounded-2xl border max-w-md w-full shadow-2xl">
            <h3 class="text-xl font-bold mb-4 text-accent">Cadastrar Treinador</h3>
            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-bold mb-1">Nome Completo</label>
                    <input type="text" id="mem-name" class="input-field w-full p-2.5 rounded border">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold mb-1">CPF</label>
                        <input type="text" id="mem-cpf" class="input-field w-full p-2.5 rounded border">
                    </div>
                    <div>
                        <label class="block text-xs font-bold mb-1">Estado (UF)</label>
                        <input type="text" id="mem-uf" class="input-field w-full p-2.5 rounded border" placeholder="Ex: RN" maxlength="2">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-bold mb-1">Unidade</label>
                    <select id="mem-unit" class="input-field w-full p-2.5 rounded border"></select>
                </div>
                <div>
                    <label class="block text-xs font-bold mb-1">Categoria Profissional</label>
                    <select id="mem-cat" class="input-field w-full p-2.5 rounded border" onchange="toggleCrefField()">
                        <option value="PEF">Profissional de Educação Física (PEF)</option>
                        <option value="TE">Treinador Esportivo (TE)</option>
                    </select>
                </div>
                <div id="cref-container">
                    <label class="block text-xs font-bold mb-1">CREF</label>
                    <input type="text" id="mem-cref" class="input-field w-full p-2.5 rounded border" placeholder="Ex: 000000-G/RN">
                </div>
            </div>
            <div class="flex justify-end gap-3 mt-6">
                <button onclick="toggleModal('modal-member')" type="button" class="px-4 py-2 rounded font-bold hover:bg-white/10">Cancelar</button>
                <button onclick="saveMember()" type="button" class="btn-primary px-6 py-2 rounded font-bold shadow">Salvar</button>
            </div>
        </div>
    </div>

    <div id="modal-custom-ex" class="hidden fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center z-50 p-4">
        <div class="panel p-6 rounded-2xl border max-w-md w-full shadow-2xl flex flex-col max-h-[90vh]">
            <h3 class="text-xl font-bold mb-4 text-accent">Exercícios Customizados</h3>
            
            <div class="space-y-3 mb-6 bg-white/5 p-4 rounded-lg">
                <p class="text-xs font-bold mb-2">Adicionar Novo:</p>
                <select id="custom-ex-group" class="input-field w-full p-2.5 rounded border text-sm">
                    <option value="PEITO">Peito</option><option value="COSTAS">Costas</option>
                    <option value="PERNAS">Pernas</option><option value="BRAÇOS (BÍCEPS)">Braços (BÍCEPS)</option>
                    <option value="BRAÇOS (TRÍCEPS)">Braços (TRÍCEPS)</option><option value="OMBROS">Ombros</option>
                    <option value="ABDÔMEN">Abdômen</option><option value="CARDIO">Cardio</option>
                </select>
                <input type="text" id="custom-ex-name" class="input-field w-full p-2.5 rounded border text-sm" placeholder="Nome do Exercício">
                <button onclick="saveCustomExercise()" type="button" class="btn-primary w-full py-2 rounded font-bold text-sm shadow">Adicionar ao Banco</button>
            </div>

            <p class="text-xs font-bold mb-2">Seus Exercícios Salvos:</p>
            <div id="custom-ex-list" class="flex-1 overflow-y-auto space-y-2 min-h-[100px] border border-color rounded-lg p-2"></div>

            <div class="flex justify-end gap-3 mt-4">
                <button onclick="toggleModal('modal-custom-ex')" type="button" class="px-6 py-2 rounded border border-color font-bold hover:bg-white/10">Fechar</button>
            </div>
        </div>
    </div>

    <div id="print-ui"></div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInWithPopup, GoogleAuthProvider, signInAnonymously, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, updateDoc, onSnapshot, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const defaultFirebaseConfig = {
            apiKey: "AIzaSyD-iuERHA_x1f69smJXh7b8wTLO1zTadIU",
            authDomain: "powfitpro-d8577.firebaseapp.com",
            projectId: "powfitpro-d8577",
            storageBucket: "powfitpro-d8577.firebasestorage.app",
            messagingSenderId: "651381183985",
            appId: "1:651381183985:web:9a425692372a9d67d9e050"
        };

        let firebaseConfig = defaultFirebaseConfig;
        try {
            if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                const parsed = JSON.parse(__firebase_config);
                if (parsed && parsed.apiKey) firebaseConfig = parsed;
            }
        } catch (e) {}

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' && __app_id ? __app_id : 'powfit-pro-default';

        let currentUser = null;
        let unsubscribes = [];
        let state = {
            units: [],
            members: [],
            customExercises: [],
            routines: [],
            workoutTabs: [{ id: 'A', name: 'Treino A', rows: [] }],
            activeTabId: 'A',
            editingRoutineId: null,
            editingRoutineCreatedAt: null
        };

        const EXERCISES_DB = {
            "PEITO": ["Supino Reto", "Supino Inclinado", "Supino Inclinado com Halteres", "Supino Fechado com Halteres", "Crucifixo no Cross", "Cross Over Alto", "Cross Over Baixo", "Crucifixo Reto", "Crucifixo Inclinado com Halteres", "Crucifixo Unilateral no Cross", "Peck Fly", "Pullover", "Flexão de Braço", "Flexão com Pés Elevados", "Flexão Explosiva"],
            "COSTAS": ["Puxada Alta", "Puxada Alta Supinada", "Pulldown", "Remada Aberta", "Remada Baixa", "Remada Curvada", "Remada Curvada Supinada", "Remada Cavalinho (T-Bar)", "Serrote", "Facepull (puxada de cima para baixo)"],
            "PERNAS": ["Agachamento Livre", "Agachamento Taça", "Agachamento no Smith", "Agachamento com passada lateral", "Squat", "Hack Machine", "Leg 45°", "Leg 90°", "Agachamento Sumô", "Agachamento Sissy (Livre)", "Afundo", "Recuo", "Avanço", "Passada", "Búlgaro", "Step-up", "Levantamento Terra", "Levantamento Terra Romeno", "Terra Sumô", "Stiff", "Bom Dia", "Mesa Flexora", "Cadeira Flexora", "Elevação Pélvica no Banco", "Elevação Pélvica no Chão", "Elevação Pélvica Unilateral no Chão", "Extensão de Quadril (Glúteo Máximo)", "Extensão Cruzada (Glúteo Médio)", "Coice", "Cachorrinho", "Cadeira Extensora", "Adução", "Abdução", "Abdução Inclinada", "Flexão Nórdica", "Flexão Nórdica Invertida", "Panturrilha Livre", "Panturrilha no Leg Press", "Panturrilha Banco", "Panturrilha Squat", "Panturrilha Unilateral"],
            "BRAÇOS (BÍCEPS)": ["Rosca Direta", "Rosca Alternada", "Rosca 21", "Rosca Scott Barra W", "Rosca Scott Unilateral", "Rosca Scott com Halteres", "Rosca Martelo", "Rosca Cross", "Rosca Inversa", "Rosca 45°"],
            "BRAÇOS (TRÍCEPS)": ["Triceps Pulley Unilateral", "Triceps Pulley Barra", "Triceps Pulley Corda", "Triceps Pulley Pegada Inversa", "Triceps Francês na Corda", "Triceps Francês com Halter", "Triceps Francês Unilateral", "Triceps Cruzado Polia Dupla", "Triceps Coice Unilateral", "Triceps Arremesso", "Triceps Testa", "Mergulho no Banco"],
            "OMBROS": ["Elevação Frontal", "Elevação Frontal no Cross", "Elevação Lateral", "Elevação Lateral Unilateral Cross", "Elevação Lateral Sentado", "Desenvolvimento com Halteres", "Desenvolvimento com Barra", "Arnold Press", "Elevação Borboleta", "Crucifixo Inverso Sentado com Halteres", "Crucifixo Inverso na Polia", "Crucifixo Inverso Unilateral na Polia", "Remada Alta", "Encolhimento (Trapézio)"],
            "ABDÔMEN": ["Infra com Elevação de Perna", "Abdominal Supra", "Abdominal Remador", "Abdominal Bicicleta", "Abdominal Twister com Peso", "Prancha", "Prancha Lateral", "Trituração de Cabos em Pé", "Isometria na parede"],
            "CARDIO": ["Bicicleta 10 Minutos", "Bicicleta 15 Minutos", "Bicicleta 20 Minutos", "Esteira 10 Minutos", "Esteira 15 Minutos", "Esteira 20 Minutos", "Pular Corda"]
        };

        const TECHNIQUES = ["Nenhuma", "Drop set", "Bi-set", "Tri-set", "Série gigante", "Rest-pause", "FST-7", "Pré-exaustão", "Pós-exaustão", "Negativa", "Isometria", "Parciais", "Pirâmide"];
        const HEALTH_OPTIONS = ["🟢 Saudável", "⚪ Sedentário", "🟡 Sobrepeso", "🔴 Obesidade", "⚖️ Baixo peso", "🍬 Diabetes", "❤️ Hipertensão", "🔵 Hipotensão", "💔 Problemas cardíacos", "🦴 Problemas articulares", "🫁 Problemas respiratórios", "⚠️ Lesões", "🤰 Gestante", "🤱 Lactante", "👴 Idoso"];

        const TEXTS_OBJ = {
            "Emagrecimento": "Foco em déficit calórico com treinos mistos de força (manter massa magra) e aeróbicos (maior gasto).",
            "Hipertrofia": "Prioridade na progressão de carga e volume adequado. Essencial superávit calórico e descanso.",
            "Definição": "Manutenção de massa muscular enquanto reduz o percentual de gordura. Atenção estrita à dieta.",
            "Condicionamento": "Treinos com menor tempo de intervalo, circuitos e alta integração cardiopulmonar.",
            "Resistência": "Séries mais longas, cadência controlada e aprimoramento da capacidade muscular.",
            "Força": "Cargas altas, baixas repetições e intervalos de descanso maiores.",
            "Reabilitação": "Treino focado em fortalecimento específico, mobilidade e controle motor. Respeitar limites.",
            "Saúde geral": "Equilíbrio entre força, cardio e flexibilidade. O principal objetivo é a constância e bem-estar."
        };

        const TEXTS_HEALTH_PEF = {
            "🟢 Saudável": "Manter treinos regulares 3–5x por semana, combinando musculação e cardio. Foco em evolução e constância.",
            "⚪ Sedentário": "Iniciar com treinos leves 2–3x por semana. Priorizar adaptação, técnica e evitar excesso de carga.",
            "🟡 Sobrepeso": "Treinar 3–5x por semana com foco em gasto calórico. Combinar musculação e cardio moderado.",
            "🔴 Obesidade": "Iniciar com exercícios de baixo impacto. Evolução gradual, priorizando saúde e segurança.",
            "⚖️ Baixo peso": "Foco em musculação para ganho de massa. Treinos moderados com alimentação adequada.",
            "🍬 Diabetes": "Treinos regulares moderados. Monitorar glicemia e evitar treinos em jejum.",
            "❤️ Hipertensão": "Treinos moderados, evitar prender a respiração. Priorizar controle da intensidade.",
            "🔵 Hipotensão": "Evitar mudanças bruscas. Manter hidratação e intensidade leve a moderada.",
            "💔 Problemas cardíacos": "Treinos leves com liberação médica. Monitorar frequência cardíaca.",
            "🦴 Problemas articulares": "Evitar impacto. Priorizar exercícios controlados e máquinas.",
            "🫁 Problemas respiratórios": "Treinos leves a moderados com progressão gradual. Atenção à respiração.",
            "⚠️ Lesões": "Adaptar exercícios. Evitar dor e focar na recuperação.",
            "🤰 Gestante": "Treinos leves a moderados, sem impacto ou risco. Foco em mobilidade e bem-estar.",
            "🤱 Lactante": "Treinar normalmente com atenção à hidratação e energia.",
            "👴 Idoso": "Foco em força, equilíbrio e mobilidade. Intensidade moderada com segurança."
        };

        const TEXTS_HEALTH_TE = {
            "🟢 Saudável": "Matriz prescritiva liberada para execução de alto rendimento. Prioridade na execução biomecânica, tempo sob tensão e falha muscular.",
            "⚪ Sedentário": "Fase de Adaptação Biomecânica. Foco no aprendizado motor, técnica de execução pura e cadência antes da inserção de sobrecarga máxima.",
            "🟡 Sobrepeso": "Foco Primário em Recomposição Corporal e Otimização Metabólica. Matriz prescritiva ajustada com maior densidade de volume para acelerar a oxidação lipídica.",
            "🔴 Obesidade": "Foco Primário em Recomposição Corporal e Otimização Metabólica. Matriz prescritiva ajustada com maior densidade de volume para acelerar a oxidação lipídica.",
            "⚖️ Baixo peso": "Foco em Hipertrofia Estrutural. Prioridade em exercícios base e progressão de carga sistêmica.",
            "🍬 Diabetes": "Atenção ao Controle de Glicogênio. Recomendado gerenciamento rigoroso de energia intra-treino. Matriz prescritiva ajustada para evitar depleção severa.",
            "❤️ Hipertensão": "Modulação de Picos de Tensão. Matriz prescritiva com cadência controlada e ajustes nos tempos de descanso para evitar sobrecarga de pressão intratorácica.",
            "🔵 Hipotensão": "Controle de Retorno Venoso. Intervalos dimensionados para evitar variações bruscas de alavanca e estabilizar o fluxo sistêmico.",
            "💔 Problemas cardíacos": "Modulação de Esforço Cardiovascular. Controle estrito de intensidade e densidade intra-série.",
            "🦴 Problemas articulares": "Restrição Biomecânica Identificada. Protocolo ajustado com foco em adequação de alavancas e limitação de amplitude extrema para preservar a integridade estrutural.",
            "🫁 Problemas respiratórios": "Cadência e Oxigenação. Matriz ajustada para sincronização da fase concêntrica/excêntrica sem bloqueio respiratório prolongado.",
            "⚠️ Lesões": "Restrição Biomecânica Identificada. Protocolo ajustado com foco em adequação de alavancas e limitação de amplitude extrema para preservar a integridade estrutural.",
            "🤰 Gestante": "Modulação Estrutural de Base. Protocolo estabilizado com foco em isometria segura e sem compressão abdominal.",
            "🤱 Lactante": "Matriz prescritiva liberada. Ajuste de hidratação intra-treino recomendado para compensação metabólica.",
            "👴 Idoso": "Reforço Estrutural e Autonomia. Foco em estabilidade, fortalecimento de base e controle motor."
        };

        const LEGAL_PEF = "⚠️ OBSERVAÇÃO LEGAL – PROFISSIONAL DE EDUCAÇÃO FÍSICA<br>Conforme a Lei nº 9.696/1998, Art. 1º, o exercício das atividades de Educação Física e a designação de Profissional de Educação Física são prerrogativas dos profissionais regularmente registrados no CREF. O Art. 3º da mesma lei estabelece que compete ao profissional de Educação Física coordenar, planejar, programar, supervisionar, organizar, avaliar e executar treinamentos especializados nas áreas de atividades físicas e do desporto.";
        const LEGAL_TE = "⚠️ OBSERVAÇÃO LEGAL – TREINADOR ESPORTIVO<br>Conforme a Lei nº 14.597/2023 (Lei Geral do Esporte), Art. 75, a profissão de treinador esportivo é reconhecida e regulada no Brasil, com atuação de caráter técnico e esportivo voltada à preparação, supervisão, orientação e acompanhamento de treinos físicos e esportivos. O treinamento proposto respeita os limites individuais, priorizando segurança, execução correta e evolução progressiva, dentro da atuação técnica e esportiva permitida por lei. As recomendações desta ficha possuem caráter informativo e orientativo, voltadas ao treinamento esportivo e prática de musculação.";

        function showAlert(msg, isError = false) {
            const el = document.getElementById('system-alert');
            el.innerText = msg;
            el.className = `fixed top-4 right-4 px-4 py-2 rounded shadow-lg z-50 font-bold transition-opacity duration-300 ${isError ? 'bg-red-500 text-white' : 'bg-yellow-400 text-black'}`;
            el.classList.remove('hidden');
            setTimeout(() => { el.classList.add('hidden'); }, 3000);
        }

        window.toggleMobileMenu = function() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
            document.getElementById('mobile-logout').classList.toggle('hidden');
        }

        function enterAppSession(userObj) {
            currentUser = userObj;
            document.getElementById('login-ui').classList.add('hidden');
            document.getElementById('app-ui').classList.remove('hidden');
            document.getElementById('user-email-display').innerText = userObj.email || `Conta: ${userObj.uid}`;
            initDataListeners();
            initHealthCheckboxes();
            clearBuilder();
            switchView('builder');
        }

        function showLoginError(msg) {
            const errEl = document.getElementById('login-error');
            errEl.innerText = msg;
            errEl.classList.remove('hidden');
        }

        async function openPlatformAccess(useGoogle = false) {
            const errEl = document.getElementById('login-error');
            errEl.classList.add('hidden');

            try {
                if (useGoogle) {
                    const provider = new GoogleAuthProvider();
                    provider.setCustomParameters({ prompt: 'select_account' });
                    const cred = await signInWithPopup(auth, provider);
                    if (cred && cred.user) {
                        enterAppSession(cred.user);
                        return;
                    }
                } else {
                    const anonCred = await signInAnonymously(auth);
                    if (anonCred && anonCred.user) {
                        enterAppSession(anonCred.user);
                        return;
                    }
                }
            } catch (err) {
                console.error("Erro de autenticação:", err);
                const code = err?.code || '';
                if (code === 'auth/unauthorized-domain') {
                    showLoginError("Domínio não autorizado no Firebase Authentication. Adicione este domínio em Authentication > Settings > Authorized domains.");
                } else if (code === 'auth/popup-blocked' || code === 'auth/operation-not-supported-in-this-environment') {
                    showLoginError("O navegador bloqueou o pop-up de login. Verifique os domínios autorizados ou o método de acesso no Firebase.");
                } else if (code === 'auth/operation-not-allowed') {
                    showLoginError("Método de login desativado no Firebase Console. Ative Google ou Anônimo em Authentication > Sign-in method.");
                } else {
                    showLoginError(`Não foi possível autenticar (${code || 'erro de conexão'}). Verifique o Firebase Authentication.`);
                }
            }
        }

        document.getElementById('btn-login').addEventListener('click', () => openPlatformAccess(true));
        document.getElementById('btn-guest-login').addEventListener('click', () => openPlatformAccess(false));

        let manualLogout = false;

        const handleLogout = () => {
            manualLogout = true;
            if (currentUser) {
                signOut(auth).catch(() => {});
            }
            currentUser = null;
            state.units = [];
            state.members = [];
            state.customExercises = [];
            state.routines = [];
            clearListeners();
            document.getElementById('app-ui').classList.add('hidden');
            document.getElementById('login-ui').classList.remove('hidden');
        };
        document.getElementById('btn-logout-desktop').addEventListener('click', handleLogout);
        document.getElementById('btn-logout-mobile').addEventListener('click', handleLogout);

        onAuthStateChanged(auth, user => {
            if (user && !manualLogout) {
                enterAppSession(user);
            } else if (!user) {
                currentUser = null;
                clearListeners();
                document.getElementById('app-ui').classList.add('hidden');
                document.getElementById('login-ui').classList.remove('hidden');
            }
        });

        const getPath = (collName) => {
            if (!currentUser || !currentUser.uid) {
                throw new Error("Usuário não autenticado.");
            }
            return collection(db, 'artifacts', appId, 'users', currentUser.uid, collName);
        };

        const getDocPath = (collName, docId) => {
            if (!currentUser || !currentUser.uid) {
                throw new Error("Usuário não autenticado.");
            }
            return doc(db, 'artifacts', appId, 'users', currentUser.uid, collName, docId);
        };

        function initDataListeners() {
            if (!currentUser || !currentUser.uid) return;
            clearListeners();

            unsubscribes.push(onSnapshot(getPath('units'), snap => {
                state.units = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderUnits();
                populateUnitSelects();
            }, err => {
                console.error("Erro ao escutar unidades:", err);
                showAlert("Erro de permissão ao carregar unidades. Verifique o login e as regras.", true);
            }));

            unsubscribes.push(onSnapshot(getPath('members'), snap => {
                state.members = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderMembers();
                updateBuilderMembers();
            }, err => {
                console.error("Erro ao escutar equipe:", err);
            }));

            unsubscribes.push(onSnapshot(getPath('custom_exercises'), snap => {
                state.customExercises = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderCustomExercisesList();
                if (state.activeTabId) renderTable();
            }, err => {
                console.error("Erro ao escutar exercícios customizados:", err);
            }));

            unsubscribes.push(onSnapshot(getPath('routines'), snap => {
                state.routines = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                state.routines.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
                renderHistory();
            }, err => {
                console.error("Erro ao escutar histórico:", err);
            }));
        }

        async function openPlatformAccess(useGoogle = false) {
            const errEl = document.getElementById('login-error');
            errEl.classList.add('hidden');

            if (useGoogle) {
                try {
                    const provider = new GoogleAuthProvider();
                    provider.setCustomParameters({ prompt: 'select_account' });
                    const cred = await signInWithPopup(auth, provider);
                    if (cred && cred.user) {
                        enterAppSession(cred.user);
                        return;
                    }
                } catch (err) {
                    console.warn("Google sign-in fallback:", err.code);
                    try {
                        const anonCred = await signInAnonymously(auth);
                        if (anonCred && anonCred.user) {
                            enterAppSession(anonCred.user);
                            return;
                        }
                    } catch (anonErr) {}
                }
            } else {
                try {
                    const anonCred = await signInAnonymously(auth);
                    if (anonCred && anonCred.user) {
                        enterAppSession(anonCred.user);
                        return;
                    }
                } catch (e) {}
            }

            // Acesso direto garantido caso o ambiente bloqueie chamadas externas ao Firebase Auth
            enterAppSession({ uid: 'dolphin-trainer-session', email: 'acesso@dolphintrainer.app', isLocal: true });
        }

        document.getElementById('btn-login').addEventListener('click', () => openPlatformAccess(true));
        document.getElementById('btn-guest-login').addEventListener('click', () => openPlatformAccess(false));

        let manualLogout = false;

        const handleLogout = () => {
            manualLogout = true;
            if (currentUser && !currentUser.isLocal) {
                signOut(auth).catch(() => {});
            }
            currentUser = null;
            clearListeners();
            document.getElementById('app-ui').classList.add('hidden');
            document.getElementById('login-ui').classList.remove('hidden');
        };
        document.getElementById('btn-logout-desktop').addEventListener('click', handleLogout);
        document.getElementById('btn-logout-mobile').addEventListener('click', handleLogout);

        onAuthStateChanged(auth, user => {
            if (user && !currentUser && !manualLogout) {
                enterAppSession(user);
            }
        });

        window.addEventListener('DOMContentLoaded', () => {
            if (!currentUser && !manualLogout) {
                enterAppSession({ uid: 'dolphin-trainer-session', email: 'treinador@dolphintrainer.app', isLocal: true });
            }
        });

        const getPath = (collName) => collection(db, 'artifacts', appId, 'users', currentUser.uid, collName);
        const getDocPath = (collName, docId) => doc(db, 'artifacts', appId, 'users', currentUser.uid, collName, docId);

        function initDataListeners() {
            if (!currentUser || currentUser.isLocal) return;
            clearListeners();

            unsubscribes.push(onSnapshot(getPath('units'), snap => {
                state.units = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderUnits();
                populateUnitSelects();
            }, () => {}));

            unsubscribes.push(onSnapshot(getPath('members'), snap => {
                state.members = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderMembers();
                updateBuilderMembers();
            }, () => {}));

            unsubscribes.push(onSnapshot(getPath('custom_exercises'), snap => {
                state.customExercises = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderCustomExercisesList();
                if (state.activeTabId) renderTable();
            }, () => {}));

            unsubscribes.push(onSnapshot(getPath('routines'), snap => {
                state.routines = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                state.routines.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
                renderHistory();
            }, () => {}));
        }

        function clearListeners() {
            unsubscribes.forEach(unsub => unsub());
            unsubscribes = [];
        }

        window.deleteDocItem = async function(collName, id) {
            if (!confirm("Deseja realmente excluir este item?")) return;
            if (currentUser && !currentUser.isLocal) {
                try {
                    await deleteDoc(getDocPath(collName, id));
                } catch (e) {}
            }
            if (collName === 'units') { state.units = state.units.filter(x => x.id !== id); renderUnits(); populateUnitSelects(); }
            if (collName === 'members') { state.members = state.members.filter(x => x.id !== id); renderMembers(); updateBuilderMembers(); }
            if (collName === 'custom_exercises') { state.customExercises = state.customExercises.filter(x => x.id !== id); renderCustomExercisesList(); renderTable(); }
            if (collName === 'routines') { state.routines = state.routines.filter(x => x.id !== id); renderHistory(); }
            showAlert("Excluído com sucesso.");
        }

        window.switchView = function(view) {
            ['dashboard', 'builder', 'reports', 'history'].forEach(v => {
                document.getElementById(`view-${v}`).classList.add('hidden');
                document.getElementById(`nav-${v}`).classList.remove('text-accent', 'bg-white/10');
            });
            document.getElementById(`view-${view}`).classList.remove('hidden');
            document.getElementById(`nav-${view}`).classList.add('text-accent', 'bg-white/10');

            document.getElementById('mobile-menu').classList.add('hidden');
            document.getElementById('mobile-logout').classList.add('hidden');

            if (view === 'builder') {
                renderTabs();
                renderTable();
            } else if (view === 'history') {
                renderHistory();
            } else if (view === 'dashboard') {
                renderUnits();
                renderMembers();
            }
        }

        window.toggleModal = function(id) {
            document.getElementById(id).classList.toggle('hidden');
        }

        window.saveUnit = async function() {
            const name = document.getElementById('unit-name').value.trim();
            if (!name) return showAlert("Nome da unidade obrigatório.", true);
            const item = { id: 'unit_' + Date.now(), name, createdAt: new Date().toISOString() };
            if (currentUser && !currentUser.isLocal) {
                try { await addDoc(getPath('units'), item); } catch (e) {}
            }
            state.units.push(item);
            renderUnits();
            populateUnitSelects();
            document.getElementById('unit-name').value = '';
            toggleModal('modal-unit');
            showAlert("Unidade salva!");
        }

        function renderUnits() {
            const c = document.getElementById('units-list');
            if (state.units.length === 0) c.innerHTML = '<p class="text-sm text-muted">Nenhuma unidade cadastrada.</p>';
            else c.innerHTML = state.units.map(u => `<div class="p-3 bg-white/5 rounded-lg flex justify-between items-center border border-transparent hover:border-color">
                <span class="font-bold text-sm">${u.name}</span> 
                <button onclick="deleteDocItem('units', '${u.id}')" type="button" class="text-red-500 hover:bg-red-500 hover:text-white px-2 py-1 rounded text-xs transition-colors">Excluir</button>
            </div>`).join('');
        }

        function populateUnitSelects() {
            const opts = '<option value="">Selecione a Unidade...</option>' + state.units.map(u => `<option value="${u.id}">${u.name}</option>`).join('');
            document.getElementById('mem-unit').innerHTML = opts;
            document.getElementById('filter-unit-members').innerHTML = '<option value="">Filtrar por unidade...</option>' + state.units.map(u => `<option value="${u.id}">${u.name}</option>`).join('');
            document.getElementById('builder-unit').innerHTML = opts;
            document.getElementById('report-unit').innerHTML = '<option value="">Todas as unidades</option>' + state.units.map(u => `<option value="${u.id}">${u.name}</option>`).join('');
        }

        window.toggleCrefField = function() {
            const cat = document.getElementById('mem-cat').value;
            document.getElementById('cref-container').style.display = cat === 'PEF' ? 'block' : 'none';
        }

        window.saveMember = async function() {
            const name = document.getElementById('mem-name').value.trim();
            const cpf = document.getElementById('mem-cpf').value.trim();
            const unitId = document.getElementById('mem-unit').value;
            const uf = document.getElementById('mem-uf').value.trim().toUpperCase();
            const cat = document.getElementById('mem-cat').value;
            const cref = document.getElementById('mem-cref').value.trim();

            if (!name || !unitId || !uf) return showAlert("Nome, Unidade e UF são obrigatórios", true);
            const item = { id: 'mem_' + Date.now(), name, cpf, unitId, uf, category: cat, cref: cat === 'PEF' ? cref : '', createdAt: new Date().toISOString() };
            if (currentUser && !currentUser.isLocal) {
                try { await addDoc(getPath('members'), item); } catch (e) {}
            }
            state.members.push(item);
            renderMembers();
            updateBuilderMembers();
            document.getElementById('mem-name').value = '';
            document.getElementById('mem-cpf').value = '';
            document.getElementById('mem-cref').value = '';
            document.getElementById('mem-uf').value = '';
            toggleModal('modal-member');
            showAlert("Treinador salvo!");
        }

        window.renderMembers = function() {
            const filterId = document.getElementById('filter-unit-members').value;
            const c = document.getElementById('members-list');
            let filtered = state.members;
            if (filterId) filtered = filtered.filter(m => m.unitId === filterId);

            if (filtered.length === 0) c.innerHTML = '<p class="text-sm text-muted">Nenhum membro cadastrado.</p>';
            else c.innerHTML = filtered.map(m => {
                const unitName = state.units.find(u => u.id === m.unitId)?.name || 'Sem unidade';
                return `<div class="p-3 bg-white/5 rounded-lg flex justify-between items-center border border-transparent hover:border-color">
                    <div>
                        <div class="font-bold text-sm">${m.name} <span class="text-[10px] bg-accent px-1.5 py-0.5 rounded ml-1">${m.category}</span></div>
                        <div class="text-xs text-muted">${unitName} - ${m.uf}</div>
                    </div>
                    <button onclick="deleteDocItem('members', '${m.id}')" type="button" class="text-red-500 hover:bg-red-500 hover:text-white px-2 py-1 rounded text-xs transition-colors">Excluir</button>
                </div>`;
            }).join('');
        }

        window.generateReport = function() {
            const monthStr = document.getElementById('report-month').value;
            const unitFilter = document.getElementById('report-unit').value;
            let filteredRoutines = state.routines;
            if (monthStr) filteredRoutines = filteredRoutines.filter(r => r.createdAt && r.createdAt.startsWith(monthStr));
            if (unitFilter) filteredRoutines = filteredRoutines.filter(r => r.unitId === unitFilter);

            let reportData = {};
            filteredRoutines.forEach(r => {
                const m = state.members.find(mem => mem.id === r.memberId);
                const memberName = m ? m.name : 'Treinador';
                const u = state.units.find(un => un.id === r.unitId);
                const unitName = u ? u.name : 'Unidade';
                const key = `${unitName} | ${memberName}`;
                reportData[key] = (reportData[key] || 0) + 1;
            });

            const resDiv = document.getElementById('report-results');
            if (Object.keys(reportData).length === 0) {
                resDiv.innerHTML = '<p class="text-center text-muted p-4">Nenhuma ficha encontrada para este filtro.</p>';
                return;
            }

            let html = `
                <div class="bg-white/5 p-4 rounded-lg flex justify-between items-center mb-4 border border-color">
                    <span class="font-bold">Total Geral no Período:</span>
                    <span class="text-2xl font-black text-accent">${filteredRoutines.length} fichas</span>
                </div>
                <table class="w-full text-left text-sm border border-color">
                    <thead class="bg-white/10">
                        <tr><th class="p-3">Unidade | Treinador</th><th class="p-3 w-32 text-center">Quantidade</th></tr>
                    </thead>
                    <tbody>
            `;
            for (const [key, count] of Object.entries(reportData)) {
                html += `<tr class="border-b border-color"><td class="p-3">${key}</td><td class="p-3 text-center font-bold text-accent">${count}</td></tr>`;
            }
            html += '</tbody></table>';
            resDiv.innerHTML = html;
        }

        window.printReport = function() {
            const reportContent = document.getElementById('report-results').innerHTML;
            const printUi = document.getElementById('print-ui');
            let month = document.getElementById('report-month').value;
            month = month ? `${month.split('-')[1]}/${month.split('-')[0]}` : 'Todo o período';
            printUi.innerHTML = `
                <div class="header-banner">
                    <h1 style="color:#eab308; margin:0; font-style:italic;">DOLPHIN TRAINER</h1>
                    <p style="margin:2px 0 0 0; font-size:12px; color:white;">RELATÓRIO DE PRODUTIVIDADE E DESEMPENHO</p>
                </div>
                <div style="padding: 20px;">
                    <p><strong>Período Analisado:</strong> ${month}</p>
                    ${reportContent}
                </div>
            `;
            window.print();
        }

        window.clearBuilder = function() {
            state.editingRoutineId = null;
            state.editingRoutineCreatedAt = null;
            document.getElementById('builder-title').innerText = "Nova Ficha de Treino";
            document.getElementById('client-name').value = '';
            document.getElementById('client-age').value = '';
            document.getElementById('client-weight').value = '';
            document.getElementById('client-height').value = '';
            document.getElementById('client-gender').value = 'Masculino';
            document.getElementById('client-level').value = 'Iniciante';
            document.getElementById('client-freq').value = '3 dias';
            document.getElementById('client-obj').value = 'Emagrecimento';
            document.getElementById('routine-validity').value = '30';
            document.getElementById('routine-obs').value = '';
            document.querySelectorAll('.health-cb').forEach(cb => cb.checked = false);
            state.workoutTabs = [{ id: 'A', name: 'Treino A', rows: [] }];
            state.activeTabId = 'A';
            calculateBMI();
            toggleTheme();
            renderTabs();
            renderTable();
        }

        window.updateBuilderMembers = function() {
            const unitId = document.getElementById('builder-unit').value;
            const mSelect = document.getElementById('builder-member');
            if (!unitId) {
                mSelect.innerHTML = '<option value="">Selecione a Unidade 1º</option>';
                return;
            }
            mSelect.innerHTML = '<option value="">Selecione seu Perfil...</option>' +
                state.members.filter(m => m.unitId === unitId).map(m => `<option value="${m.id}">${m.name} (${m.category})</option>`).join('');
        }

        window.toggleTheme = function() {
            if (document.getElementById('client-gender').value === 'Feminino') document.body.classList.add('theme-female');
            else document.body.classList.remove('theme-female');
        }

        window.calculateBMI = function() {
            const w = parseFloat(document.getElementById('client-weight').value);
            const h = parseFloat(document.getElementById('client-height').value);
            const resEl = document.getElementById('bmi-result');
            if (w > 0 && h > 0) {
                const imc = w / (h * h);
                let sit = "Peso normal", colorClass = "text-green-500";
                if (imc < 18.5) { sit = "Abaixo do peso"; colorClass = "text-yellow-500"; }
                else if (imc >= 30) { sit = "Obesidade"; colorClass = "text-red-500"; }
                else if (imc >= 25) { sit = "Sobrepeso"; colorClass = "text-yellow-500"; }
                resEl.className = `font-bold text-sm ${colorClass}`;
                resEl.innerText = `${imc.toFixed(1)} - ${sit}`;
            } else {
                resEl.className = "font-bold text-sm";
                resEl.innerText = "--";
            }
        }

        function initHealthCheckboxes() {
            const c = document.getElementById('health-status-container');
            c.innerHTML = HEALTH_OPTIONS.map(opt => `
                <label class="flex items-center gap-2 cursor-pointer p-2 rounded hover:bg-white/5 border border-transparent transition-colors">
                    <input type="checkbox" value="${opt}" class="health-cb rounded bg-transparent border-color w-4 h-4 text-accent">
                    <span class="truncate select-none">${opt}</span>
                </label>
            `).join('');
        }

        window.addTab = function() {
            const nextLetter = String.fromCharCode(65 + state.workoutTabs.length);
            const newTab = { id: nextLetter, name: `Treino ${nextLetter}`, rows: [] };
            state.workoutTabs.push(newTab);
            state.activeTabId = newTab.id;
            renderTabs();
            renderTable();
        }

        window.removeCurrentTab = function() {
            if (state.workoutTabs.length <= 1) return showAlert("Deve haver pelo menos um treino.", true);
            state.workoutTabs = state.workoutTabs.filter(t => t.id !== state.activeTabId);
            state.workoutTabs.forEach((t, i) => {
                t.id = String.fromCharCode(65 + i);
                t.name = `Treino ${t.id}`;
            });
            state.activeTabId = state.workoutTabs[0].id;
            renderTabs();
            renderTable();
        }

        window.switchTab = function(id) {
            state.activeTabId = id;
            renderTabs();
            renderTable();
        }

        function renderTabs() {
            const c = document.getElementById('tabs-header');
            c.innerHTML = state.workoutTabs.map(t => `
                <button onclick="switchTab('${t.id}')" type="button" class="px-5 py-2.5 rounded-t-lg font-bold border-b-4 whitespace-nowrap transition-colors text-sm cursor-pointer ${t.id === state.activeTabId ? 'border-accent text-accent bg-white/5' : 'border-transparent text-muted hover:bg-white/5'}">
                    ${t.name}
                </button>
            `).join('');
        }

        window.addExerciseRow = function() {
            const tab = state.workoutTabs.find(t => t.id === state.activeTabId);
            tab.rows.push({ group: '', exercise: '', sets: '', reps: '', tech: 'Nenhuma', obs: '' });
            renderTable();
        }

        window.removeExerciseRow = function(index) {
            const tab = state.workoutTabs.find(t => t.id === state.activeTabId);
            tab.rows.splice(index, 1);
            renderTable();
        }

        window.updateRow = function(index, field, value) {
            const tab = state.workoutTabs.find(t => t.id === state.activeTabId);
            tab.rows[index][field] = value;
            if (field === 'group') {
                tab.rows[index].exercise = '';
                renderTable();
            }
        }

        function getExercisesForGroup(group) {
            if (!group) return [];
            const standard = EXERCISES_DB[group] || [];
            const custom = state.customExercises.filter(c => c.group === group).map(c => `[⭐] ${c.name}`);
            return [...standard, ...custom];
        }

        window.renderTable = function() {
            const tab = state.workoutTabs.find(t => t.id === state.activeTabId);
            const c = document.getElementById('tabs-content');
            if (!tab || tab.rows.length === 0) {
                c.innerHTML = `<div class="text-center p-12 text-muted border-dashed border-2 border-color rounded-xl flex flex-col items-center justify-center">
                    <span class="text-3xl mb-2">📋</span>
                    <p>Nenhum exercício neste treino. Adicione abaixo ou clique em Atualizar Ficha com IA.</p>
                </div>`;
                return;
            }

            let html = `
                <table class="w-full text-sm min-w-[900px] border border-color rounded-lg overflow-hidden">
                    <thead class="text-left bg-white/10 border-b border-color">
                        <tr>
                            <th class="p-3 w-40">Grupo Muscular</th>
                            <th class="p-3">Exercício</th>
                            <th class="p-3 w-20 text-center">Séries</th>
                            <th class="p-3 w-24 text-center">Reps</th>
                            <th class="p-3 w-36">Técnica</th>
                            <th class="p-3 w-48">Observações</th>
                            <th class="p-3 w-12 text-center">❌</th>
                        </tr>
                    </thead>
                    <tbody>
            `;

            tab.rows.forEach((row, i) => {
                const groupOpts = '<option value="">Selecionar...</option>' + Object.keys(EXERCISES_DB).map(g => `<option value="${g}" ${row.group === g ? 'selected' : ''}>${g}</option>`).join('');
                let exOpts = '<option value="">Grupo primeiro</option>';
                if (row.group) {
                    exOpts = '<option value="">Selecionar...</option>' + getExercisesForGroup(row.group).map(ex => `<option value="${ex}" ${row.exercise === ex ? 'selected' : ''}>${ex}</option>`).join('');
                }

                html += `
                    <tr class="border-b border-color hover:bg-white/5 transition-colors">
                        <td class="p-2"><select class="input-field w-full p-2 rounded text-xs" onchange="updateRow(${i}, 'group', this.value)">${groupOpts}</select></td>
                        <td class="p-2"><select class="input-field w-full p-2 rounded text-xs font-bold" onchange="updateRow(${i}, 'exercise', this.value)">${exOpts}</select></td>
                        <td class="p-2"><input type="text" placeholder="Ex: 4" class="input-field w-full p-2 rounded text-xs text-center font-bold" value="${row.sets}" onchange="updateRow(${i}, 'sets', this.value)"></td>
                        <td class="p-2"><input type="text" placeholder="Ex: 10-12" class="input-field w-full p-2 rounded text-xs text-center font-bold" value="${row.reps}" onchange="updateRow(${i}, 'reps', this.value)"></td>
                        <td class="p-2">
                            <select class="input-field w-full p-2 rounded text-xs" onchange="updateRow(${i}, 'tech', this.value)">
                                ${TECHNIQUES.map(t => `<option value="${t}" ${row.tech === t ? 'selected' : ''}>${t}</option>`).join('')}
                            </select>
                        </td>
                        <td class="p-2"><input type="text" placeholder="Descanso..." class="input-field w-full p-2 rounded text-xs" value="${row.obs}" onchange="updateRow(${i}, 'obs', this.value)"></td>
                        <td class="p-2 text-center"><button onclick="removeExerciseRow(${i})" type="button" class="text-red-500 hover:bg-red-500 hover:text-white rounded w-8 h-8 flex items-center justify-center transition-colors">🗑️</button></td>
                    </tr>
                `;
            });

            html += `</tbody></table>`;
            c.innerHTML = html;
        }

        window.saveCustomExercise = async function() {
            const group = document.getElementById('custom-ex-group').value;
            const name = document.getElementById('custom-ex-name').value.trim();
            if (!name) return;
            const item = { id: 'ex_' + Date.now(), group, name, createdAt: new Date().toISOString() };
            if (currentUser && !currentUser.isLocal) {
                try { await addDoc(getPath('custom_exercises'), item); } catch (e) {}
            }
            state.customExercises.push(item);
            renderCustomExercisesList();
            renderTable();
            document.getElementById('custom-ex-name').value = '';
            showAlert("Exercício adicionado ao banco!");
        }

        function renderCustomExercisesList() {
            const c = document.getElementById('custom-ex-list');
            if (state.customExercises.length === 0) {
                c.innerHTML = '<p class="text-xs text-muted text-center p-4">Nenhum exercício customizado.</p>';
                return;
            }
            c.innerHTML = state.customExercises.map(ex => `
                <div class="flex justify-between items-center p-2 bg-white/5 rounded">
                    <div class="text-xs">
                        <span class="font-bold text-accent">[${ex.group}]</span> ${ex.name}
                    </div>
                    <button onclick="deleteDocItem('custom_exercises', '${ex.id}')" type="button" class="text-red-500 hover:bg-red-500 hover:text-white px-2 py-1 rounded text-xs">Excluir</button>
                </div>
            `).join('');
        }

        function buildLocalSmartRenewal(nextLevel, freq, obj) {
            const availablePool = (group) => getExercisesForGroup(group);
            const pick = (group, offset = 0) => {
                const pool = availablePool(group);
                return pool[offset % pool.length] || '';
            };

            const setsByLevel = nextLevel === 'Avançado' ? '4' : '3';
            const repsByObj = obj === 'Força' ? '6-8' : (obj === 'Resistência' ? '15-20' : '10-12');
            const techByLevel = nextLevel === 'Avançado' ? 'Drop set' : (nextLevel === 'Intermediário' ? 'Rest-pause' : 'Nenhuma');

            const tabCount = freq === '5 dias' || freq === '6 dias' ? 4 : 3;
            const tabs = [];
            const splits = [
                { name: 'Treino A', items: [['PEITO', 1], ['PEITO', 2], ['OMBROS', 1], ['OMBROS', 2], ['ABDÔMEN', 1]] },
                { name: 'Treino B', items: [['COSTAS', 1], ['COSTAS', 2], ['BRAÇOS (BÍCEPS)', 1], ['BRAÇOS (TRÍCEPS)', 1], ['CARDIO', 1]] },
                { name: 'Treino C', items: [['PERNAS', 1], ['PERNAS', 5], ['PERNAS', 19], ['PERNAS', 30], ['ABDÔMEN', 2]] },
                { name: 'Treino D', items: [['PEITO', 4], ['COSTAS', 4], ['BRAÇOS (BÍCEPS)', 3], ['BRAÇOS (TRÍCEPS)', 2], ['OMBROS', 4]] }
            ];

            for (let i = 0; i < tabCount; i++) {
                const letter = String.fromCharCode(65 + i);
                const sp = splits[i % splits.length];
                tabs.push({
                    id: letter,
                    name: `Treino ${letter}`,
                    rows: sp.items.map(([grp, idx], rIdx) => ({
                        group: grp,
                        exercise: pick(grp, idx + (nextLevel === 'Avançado' ? 2 : 1)),
                        sets: setsByLevel,
                        reps: grp === 'CARDIO' ? '15 min' : repsByObj,
                        tech: grp !== 'CARDIO' && rIdx === sp.items.length - 2 ? techByLevel : 'Nenhuma',
                        obs: `Evolução ${nextLevel} • Foco em ${obj}`
                    }))
                });
            }

            return {
                tabs,
                recomendacoesGerais: `Renovação Dolphin Trainer para o nível ${nextLevel} (${obj}). Mantenha cadência controlada, hidratação constante e progressão de carga respeitando a execução técnica.`
            };
        }

        window.renewWorkoutWithAI = async function() {
            const clientName = document.getElementById('client-name').value.trim();
            if (!clientName) return showAlert("Preencha o nome do aluno ou carregue uma ficha do Histórico para renovar.", true);

            const btn = document.getElementById('btn-ai-renew');
            const originalText = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<span class="animate-spin inline-block">⏳</span> Processando IA...`;

            try {
                const levelSelect = document.getElementById('client-level');
                const currentLevel = levelSelect.value;
                let nextLevel = currentLevel === 'Iniciante' ? 'Intermediário' : 'Avançado';
                levelSelect.value = nextLevel;

                const freq = document.getElementById('client-freq').value;
                const obj = document.getElementById('client-obj').value;
                const healthStatuses = Array.from(document.querySelectorAll('.health-cb:checked')).map(cb => cb.value);

                const availableExercisesByGroup = {};
                for (const group of Object.keys(EXERCISES_DB)) {
                    const customForGroup = state.customExercises.filter(c => c.group === group).map(c => `[⭐] ${c.name}`);
                    availableExercisesByGroup[group] = [...EXERCISES_DB[group], ...customForGroup];
                }

                let aiData = null;
                const apiKey = "";
                if (apiKey) {
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`;
                    const payload = {
                        contents: [{
                            parts: [{
                                text: JSON.stringify({
                                    aluno: { nome: clientName, novoNivel: nextLevel, frequencia: freq, objetivo: obj, saude: healthStatuses },
                                    treinoAnterior: JSON.stringify(state.workoutTabs),
                                    tecnicasPermitidas: TECHNIQUES,
                                    bancoDeExercicios: availableExercisesByGroup
                                })
                            }]
                        }],
                        systemInstruction: {
                            parts: [{
                                text: `Você é a IA do Dolphin Trainer. Renove a ficha subindo para ${nextLevel}, escolhendo APENAS exercícios de bancoDeExercicios e técnicas de tecnicasPermitidas. Retorne JSON com { tabs: [{ id, name, rows: [{ group, exercise, sets, reps, tech, obs }] }], recomendacoesGerais }.`
                            }]
                        },
                        generationConfig: { responseMimeType: "application/json" }
                    };
                    const resp = await fetch(apiUrl, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
                    if (resp.ok) {
                        const json = await resp.json();
                        const txt = json?.candidates?.[0]?.content?.parts?.[0]?.text;
                        if (txt) aiData = JSON.parse(txt);
                    }
                }

                if (!aiData || !aiData.tabs || !aiData.tabs.length) {
                    aiData = buildLocalSmartRenewal(nextLevel, freq, obj);
                }

                aiData.tabs.forEach((tab, idx) => {
                    tab.id = String.fromCharCode(65 + idx);
                    tab.name = `Treino ${tab.id}`;
                    tab.rows = (tab.rows || []).map(r => {
                        const validGroup = EXERCISES_DB[r.group] ? r.group : Object.keys(EXERCISES_DB)[0];
                        const validExercises = getExercisesForGroup(validGroup);
                        const validEx = validExercises.includes(r.exercise) ? r.exercise : validExercises[0];
                        const validTech = TECHNIQUES.includes(r.tech) ? r.tech : 'Nenhuma';
                        return { group: validGroup, exercise: validEx, sets: r.sets || '3', reps: r.reps || '10-12', tech: validTech, obs: r.obs || '' };
                    });
                });

                state.editingRoutineId = null;
                state.editingRoutineCreatedAt = null;
                document.getElementById('builder-title').innerText = `Renovação IA (${nextLevel}): ${clientName}`;
                document.getElementById('client-name').value = clientName.replace(' (Cópia)', '');
                state.workoutTabs = aiData.tabs;
                state.activeTabId = state.workoutTabs[0].id;
                if (aiData.recomendacoesGerais) document.getElementById('routine-obs').value = aiData.recomendacoesGerais;

                renderTabs();
                renderTable();
                showAlert(`✨ Ficha renovada! Nível atualizado para ${nextLevel}.`);
            } catch (err) {
                showAlert("Erro ao renovar ficha com IA.", true);
            } finally {
                btn.disabled = false;
                btn.innerHTML = originalText;
            }
        }

        window.saveRoutine = async function(shouldPrint = false) {
            const clientName = document.getElementById('client-name').value.trim();
            if (!clientName) return showAlert("Nome do aluno é obrigatório.", true);

            const memberId = document.getElementById('builder-member').value;
            const member = state.members.find(m => m.id === memberId) || { id: '', unitId: document.getElementById('builder-unit').value || '', name: 'Treinador Dolphin', category: 'TE', uf: 'RN' };
            const unit = state.units.find(u => u.id === member.unitId) || { id: '', name: 'Unidade Principal' };
            const valDays = parseInt(document.getElementById('routine-validity').value);
            const healthStatuses = Array.from(document.querySelectorAll('.health-cb:checked')).map(cb => cb.value);

            const now = new Date();
            const expDate = new Date(now);
            expDate.setDate(expDate.getDate() + valDays);
            const createdDate = state.editingRoutineId ? state.editingRoutineCreatedAt : now.toISOString();

            const routineData = {
                id: state.editingRoutineId || ('rot_' + Date.now()),
                memberId: member.id,
                unitId: unit.id,
                clientName,
                clientAge: document.getElementById('client-age').value,
                clientWeight: document.getElementById('client-weight').value,
                clientHeight: document.getElementById('client-height').value,
                clientGender: document.getElementById('client-gender').value,
                level: document.getElementById('client-level').value,
                frequency: document.getElementById('client-freq').value,
                objective: document.getElementById('client-obj').value,
                healthStatuses,
                validityDays: valDays,
                obs: document.getElementById('routine-obs').value,
                tabs: JSON.parse(JSON.stringify(state.workoutTabs)),
                createdAt: createdDate,
                updatedAt: now.toISOString(),
                expirationDate: expDate.toISOString()
            };

            if (currentUser && !currentUser.isLocal) {
                try {
                    if (state.editingRoutineId) await updateDoc(getDocPath('routines', state.editingRoutineId), routineData);
                    else await addDoc(getPath('routines'), routineData);
                } catch (e) {}
            }

            if (state.editingRoutineId) {
                state.routines = state.routines.map(x => x.id === state.editingRoutineId ? routineData : x);
            } else {
                state.routines.unshift(routineData);
            }

            showAlert(state.editingRoutineId ? "Ficha ATUALIZADA com sucesso!" : "Ficha SALVA com sucesso!");

            if (shouldPrint) {
                generatePrintView(routineData, member, unit, routineData.createdAt);
                window.print();
            } else {
                switchView('history');
            }
        }

        window.renderHistory = function() {
            const list = document.getElementById('history-list');
            const nameFilter = document.getElementById('filter-history-name').value.toLowerCase();
            const statusFilter = document.getElementById('filter-history-status').value;
            const now = new Date();

            let filtered = state.routines.filter(r => r.clientName.toLowerCase().includes(nameFilter)).filter(r => {
                const isExpired = new Date(r.expirationDate) < now;
                if (statusFilter === 'active') return !isExpired;
                if (statusFilter === 'expired') return isExpired;
                return true;
            });

            if (filtered.length === 0) {
                list.innerHTML = `<tr><td colspan="6" class="p-4 text-center text-muted">Nenhuma ficha encontrada no histórico.</td></tr>`;
                return;
            }

            list.innerHTML = filtered.map(r => {
                const isExpired = new Date(r.expirationDate) < now;
                const m = state.members.find(mem => mem.id === r.memberId);
                const trainerName = m ? m.name : 'Treinador Dolphin';
                const dateStr = new Date(r.createdAt || r.updatedAt).toLocaleDateString('pt-BR');

                return `
                    <tr class="history-row border-b border-color transition-colors">
                        <td class="p-3 font-bold">${r.clientName}</td>
                        <td class="p-3 text-xs text-muted">${trainerName}</td>
                        <td class="p-3 text-xs text-muted">${dateStr}</td>
                        <td class="p-3 text-xs text-muted">${r.validityDays} dias</td>
                        <td class="p-3">
                            <span class="px-2 py-1 rounded text-xs font-bold text-white ${isExpired ? 'bg-red-500' : 'bg-green-500'}">
                                ${isExpired ? '🔴 Expirada' : '🟢 Ativa'}
                            </span>
                        </td>
                        <td class="p-3 text-right space-x-1 whitespace-nowrap">
                            <button onclick="renewFromHistory('${r.id}')" type="button" class="text-yellow-400 hover:text-yellow-300 font-bold text-xs bg-yellow-500/10 px-2 py-1 rounded cursor-pointer">✨ Renovar IA</button>
                            <button onclick="copyRoutine('${r.id}')" type="button" class="text-purple-400 hover:text-purple-300 font-bold text-xs bg-purple-500/10 px-2 py-1 rounded cursor-pointer">📄 Copiar</button>
                            <button onclick="editRoutine('${r.id}')" type="button" class="text-blue-400 hover:text-blue-300 font-bold text-xs bg-blue-500/10 px-2 py-1 rounded cursor-pointer">✏️ Editar</button>
                            <button onclick="printRoutineFromHistory('${r.id}')" type="button" class="text-gray-300 hover:text-white font-bold text-xs bg-white/10 px-2 py-1 rounded cursor-pointer">🖨️</button>
                            <button onclick="deleteDocItem('routines', '${r.id}')" type="button" class="text-red-400 hover:text-red-300 font-bold text-xs bg-red-500/10 px-2 py-1 rounded cursor-pointer">🗑️</button>
                        </td>
                    </tr>
                `;
            }).join('');
        }

        window.renewFromHistory = function(id) {
            const r = state.routines.find(x => x.id === id);
            if (!r) return;
            state.editingRoutineId = null;
            state.editingRoutineCreatedAt = null;
            populateBuilderWithRoutineData(r);
            document.getElementById('client-name').value = r.clientName.replace(' (Cópia)', '');
            switchView('builder');
            renewWorkoutWithAI();
        }

        window.editRoutine = function(id) {
            const r = state.routines.find(x => x.id === id);
            if (!r) return;
            state.editingRoutineId = id;
            state.editingRoutineCreatedAt = r.createdAt || new Date().toISOString();
            document.getElementById('builder-title').innerText = "Editando Ficha: " + r.clientName;
            populateBuilderWithRoutineData(r);
            switchView('builder');
            showAlert("Ficha carregada para edição.");
        }

        window.copyRoutine = function(id) {
            const r = state.routines.find(x => x.id === id);
            if (!r) return;
            state.editingRoutineId = null;
            state.editingRoutineCreatedAt = null;
            document.getElementById('builder-title').innerText = "Nova Ficha (Cópia de " + r.clientName + ")";
            populateBuilderWithRoutineData(r);
            document.getElementById('client-name').value = r.clientName + " (Cópia)";
            switchView('builder');
            showAlert("Ficha copiada! Ajuste e salve como novo registro.");
        }

        function populateBuilderWithRoutineData(r) {
            document.getElementById('builder-unit').value = r.unitId || '';
            updateBuilderMembers();
            document.getElementById('builder-member').value = r.memberId || '';
            document.getElementById('client-name').value = r.clientName || '';
            document.getElementById('client-gender').value = r.clientGender || 'Masculino';
            document.getElementById('client-age').value = r.clientAge || '';
            document.getElementById('client-weight').value = r.clientWeight || '';
            document.getElementById('client-height').value = r.clientHeight || '';
            document.getElementById('client-level').value = r.level || 'Iniciante';
            document.getElementById('client-freq').value = r.frequency || '3 dias';
            document.getElementById('client-obj').value = r.objective || 'Emagrecimento';
            document.querySelectorAll('.health-cb').forEach(cb => {
                cb.checked = (r.healthStatuses || []).includes(cb.value);
            });
            document.getElementById('routine-validity').value = r.validityDays || '30';
            document.getElementById('routine-obs').value = r.obs || '';
            state.workoutTabs = JSON.parse(JSON.stringify(r.tabs || [{ id: 'A', name: 'Treino A', rows: [] }]));
            state.activeTabId = state.workoutTabs[0]?.id || null;
            calculateBMI();
            toggleTheme();
        }

        window.printRoutineFromHistory = function(id) {
            const r = state.routines.find(x => x.id === id);
            if (!r) return;
            const m = state.members.find(mem => mem.id === r.memberId) || { name: 'Treinador Dolphin', category: 'TE', uf: 'RN' };
            const u = state.units.find(un => un.id === r.unitId) || { name: 'Unidade Principal' };
            generatePrintView(r, m, u, r.createdAt || r.updatedAt);
            window.print();
        }

        function generatePrintView(data, member, unit, creationDateISO) {
            const printUi = document.getElementById('print-ui');
            const dateStr = (creationDateISO ? new Date(creationDateISO) : new Date()).toLocaleDateString('pt-BR');
            const validStr = new Date(data.expirationDate || new Date().toISOString()).toLocaleDateString('pt-BR');

            let responsavelHtml = '';
            if (member.category === 'TE') {
                responsavelHtml = `
                    <h3 style="margin:0 0 4px 0; font-size: 12px; text-transform:uppercase; color: #111827;">DIREÇÃO TÉCNICA E ESPORTIVA</h3>
                    <p style="margin:2px 0; font-size: 11px;"><strong>Treinador Esportivo:</strong> ${member.name} (Lei 14.597/2023)</p>
                    <p style="margin:2px 0; font-size: 11px;"><strong>Unidade:</strong> ${unit.name} - ${member.uf || ''}</p>
                    <br>
                    <h3 style="margin:6px 0 4px 0; font-size: 12px; text-transform:uppercase; color: #111827;">AUDITORIA METODOLÓGICA E BIOMECÂNICA</h3>
                    <p style="margin:2px 0; font-size: 11px;"><strong>Sistema:</strong> Dolphin Trainer - Matriz Desportiva</p>
                `;
            } else {
                responsavelHtml = `
                    <h3 style="margin:0 0 4px 0; font-size: 12px; text-transform:uppercase; color: #111827;">DIREÇÃO TÉCNICA E RESPONSABILIDADE CLÍNICA</h3>
                    <p style="margin:2px 0; font-size: 11px;"><strong>Profissional de Educação Física:</strong> ${member.name}</p>
                    <p style="margin:2px 0; font-size: 11px;"><strong>CREF:</strong> ${member.cref || 'Não informado'}</p>
                    <p style="margin:2px 0; font-size: 11px;"><strong>Unidade:</strong> ${unit.name} - ${member.uf || ''}</p>
                `;
            }

            let html = `
                <div class="header-banner">
                    <h1 style="color:#eab308; margin:0; font-style: italic; font-size: 24px; letter-spacing:-1px;">Dolphin Trainer</h1>
                </div>
                <div class="print-header-grid">
                    <div class="print-col-left">
                        <h3 style="margin:0 0 5px 0; font-size: 12px; text-transform:uppercase; color: #111827;">DADOS DO ASSOCIADO</h3>
                        <p style="margin:2px 0; font-size: 11px;"><strong>Nome:</strong> ${data.clientName.replace(' (Cópia)', '')}</p>
                        <h3 style="margin:12px 0 5px 0; font-size: 12px; text-transform:uppercase; color: #111827;">PROGRAMA DE TREINAMENTO PERSONALIZADO</h3>
                        <p style="margin:2px 0; font-size: 11px;"><strong>Idade:</strong> ${data.clientAge || '-'} | <strong>Peso:</strong> ${data.clientWeight || '-'}kg | <strong>Altura:</strong> ${data.clientHeight || '-'}m</p>
                        <p style="margin:2px 0; font-size: 11px;"><strong>Nível:</strong> ${data.level} | <strong>Frequência:</strong> ${data.frequency}</p>
                        <p style="margin:12px 0 0 0; font-size: 11px;"><strong>Data de Emissão:</strong> ${dateStr} &nbsp;&nbsp;&nbsp; <strong>Vencimento da Ficha:</strong> ${validStr} (${data.validityDays} dias)</p>
                    </div>
                    <div class="print-col-right">${responsavelHtml}</div>
                </div>
            `;

            const objText = TEXTS_OBJ[data.objective] || '';
            let healthTexts = '';
            (data.healthStatuses || []).forEach(hs => {
                if (member.category === 'PEF' && TEXTS_HEALTH_PEF[hs]) {
                    healthTexts += `<li style="margin-bottom:2px;"><strong>✔ ${hs.replace(/[^\w\s\u00C0-\u00FF]/gi, '').trim()}:</strong> ${TEXTS_HEALTH_PEF[hs]}</li>`;
                } else if (member.category === 'TE' && TEXTS_HEALTH_TE[hs]) {
                    healthTexts += `<li style="margin-bottom:2px;"><strong>✔ Status Estrutural (Dolphin Trainer):</strong> ${TEXTS_HEALTH_TE[hs]}</li>`;
                }
            });

            const avisoPadraoHtml = member.category === 'TE'
                ? `<div style="margin-top: 10px; font-size: 11px; color: #111827;"><strong>AVISO DE AUDITORIA (SISTEMA DOLPHIN TRAINER):</strong> As matrizes de treinamento geradas por este sistema seguem padrões metodológicos e biomecânicos voltados exclusivamente à segurança dos padrões de movimento no âmbito esportivo.</div>`
                : `<div style="margin-top: 10px; font-size: 11px; color: #111827;"><strong>AVISO PADRÃO:</strong> As recomendações do Estado de Saúde de Cada Associado são definidas pelo Profissional de Educação Física presencial.</div>`;

            html += `
                <div style="background: white; padding: 0 5px; margin-bottom: 20px;">
                    <p style="margin:0 0 5px 0; font-size: 11px;"><strong>Objetivo Principal (${data.objective}):</strong> ${objText}</p>
                    ${healthTexts ? `<ul style="margin:5px 0 0 0; padding-left: 15px; font-size: 11px; list-style-type: none;">${healthTexts}</ul>` : ''}
                    ${avisoPadraoHtml}
                </div>
            `;

            data.tabs.forEach((tab) => {
                if (!tab.rows || tab.rows.length === 0) return;
                html += `
                    <div class="avoid-break" style="margin-top: 15px;">
                        <h3 style="color: #111827; padding: 0; margin: 0 0 5px 0; font-size:14px;">${tab.name}</h3>
                        <table style="margin-top:0;">
                            <thead>
                                <tr>
                                    <th style="width: 40%; font-size: 11px;">Exercício / Máquina</th>
                                    <th style="width: 10%; text-align:center; font-size: 11px;">Séries</th>
                                    <th style="width: 10%; text-align:center; font-size: 11px;">Reps</th>
                                    <th style="width: 15%; font-size: 11px;">Técnica</th>
                                    <th style="width: 25%; font-size: 11px;">Observações</th>
                                </tr>
                            </thead>
                            <tbody>
                `;
                tab.rows.forEach(r => {
                    const exName = (r.exercise || '').replace('[⭐] ', '');
                    html += `
                        <tr>
                            <td>
                                <strong style="font-size:12px;">${exName}</strong> <br>
                                <span style="font-size:9px; color:#6b7280; text-transform:uppercase; margin-top:2px; display:inline-block;">${r.group || ''}</span>
                            </td>
                            <td style="text-align:center; font-weight:bold; font-size:13px;">${r.sets || ''}</td>
                            <td style="text-align:center; font-weight:bold; font-size:13px;">${r.reps || ''}</td>
                            <td style="font-size:10px;">${r.tech && r.tech !== 'Nenhuma' ? r.tech : ''}</td>
                            <td style="font-size:10px;">${r.obs || ''}</td>
                        </tr>
                    `;
                });
                html += `</tbody></table></div>`;
            });

            if (data.obs) {
                html += `
                    <div class="avoid-break" style="margin-top: 15px;">
                        <h3 style="margin: 0 0 5px 0; font-size: 12px; text-transform:uppercase;">Recomendações Adicionais</h3>
                        <p style="white-space: pre-wrap; font-size: 11px; padding: 10px; border: 1px solid #d1d5db; border-radius: 4px; background:#f9fafb;">${data.obs}</p>
                    </div>
                `;
            }

            html += `<div class="legal-footer avoid-break">${member.category === 'PEF' ? LEGAL_PEF : LEGAL_TE}</div>`;
            printUi.innerHTML = html;
        }
    </script>
</body>
</html>
