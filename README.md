# autoGest

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>autoGest - Gestão de Oficina</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', system-ui, sans-serif;
        }
        
        .pistons-bg {
            background-image: 
                linear-gradient(rgba(0, 0, 0, 0.85), rgba(0, 0, 0, 0.85)),
                url('https://images.unsplash.com/photo-1612872087720-bb876e2e67d1?ixlib=rb-4.0.3&auto=format&fit=crop&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
        }
        
        .nav-link {
            transition: all 0.3s;
        }
        .nav-link:hover {
            transform: translateX(8px);
            background-color: #1f2937;
        }
        
        .card {
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
        }
        
        .piston-icon {
            animation: piston-move 4s infinite alternate ease-in-out;
        }
        
        @keyframes piston-move {
            from { transform: translateY(0); }
            to { transform: translateY(15px); }
        }
    </style>
</head>
<body class="bg-zinc-950 text-white pistons-bg min-h-screen">
    <div class="flex h-screen">
        <!-- Sidebar -->
        <div class="w-72 bg-black/90 border-r border-zinc-800 flex flex-col">
            <div class="p-6 border-b border-zinc-800 flex items-center gap-3">
                <div class="w-10 h-10 bg-orange-600 rounded-xl flex items-center justify-center text-2xl">
                    ⚙️
                </div>
                <div>
                    <h1 class="text-3xl font-bold tracking-tight text-white">autoGest</h1>
                    <p class="text-xs text-zinc-500 -mt-1">Gestão Automotiva</p>
                </div>
            </div>
            
            <div class="p-4">
                <div class="text-xs uppercase tracking-widest text-zinc-500 px-4 mb-2 mt-6">Menu Principal</div>
                
                <nav class="space-y-1">
                    <a href="#" onclick="showSection('dashboard')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-xl text-zinc-300 hover:text-white active">
                        <i class="fas fa-home w-5"></i>
                        <span>Dashboard</span>
                    </a>
                    <a href="#" onclick="showSection('veiculos')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-xl text-zinc-300 hover:text-white">
                        <i class="fas fa-car w-5"></i>
                        <span>Veículos</span>
                    </a>
                    <a href="#" onclick="showSection('ordens')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-xl text-zinc-300 hover:text-white">
                        <i class="fas fa-clipboard-list w-5"></i>
                        <span>Ordens de Serviço</span>
                    </a>
                    <a href="#" onclick="showSection('orcamentos')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-xl text-zinc-300 hover:text-white">
                        <i class="fas fa-file-invoice-dollar w-5"></i>
                        <span>Orçamentos</span>
                    </a>
                    <a href="#" onclick="showSection('financeiro')" class="nav-link flex items-center gap-3 px-4 py-3 rounded-xl text-zinc-300 hover:text-white">
                        <i class="fas fa-money-bill-wave w-5"></i>
                        <span>Financeiro</span>
                    </a>
                </nav>
            </div>
            
            <div class="mt-auto p-6 border-t border-zinc-800">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 bg-zinc-700 rounded-full flex items-center justify-center">
                        👨‍🔧
                    </div>
                    <div>
                        <p class="font-medium">Oficina Central</p>
                        <p class="text-xs text-emerald-400">Online</p>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- Main Content -->
        <div class="flex-1 overflow-auto">
            <!-- Topbar -->
            <div class="bg-black/80 border-b border-zinc-800 px-8 py-5 flex items-center justify-between sticky top-0 z-50">
                <div class="flex items-center gap-4">
                    <h2 id="page-title" class="text-2xl font-semibold">Dashboard</h2>
                </div>
                
                <div class="flex items-center gap-6">
                    <div class="relative">
                        <input type="text" id="search" 
                               class="bg-zinc-900 border border-zinc-700 rounded-full py-2 px-5 pl-10 w-80 focus:outline-none focus:border-orange-500 transition"
                               placeholder="Buscar veículo, OS...">
                        <i class="fas fa-search absolute left-4 top-3 text-zinc-500"></i>
                    </div>
                    
                    <button onclick="novaOS()" 
                            class="bg-orange-600 hover:bg-orange-700 px-6 py-2.5 rounded-2xl flex items-center gap-2 font-medium transition">
                        <i class="fas fa-plus"></i>
                        <span>Nova OS</span>
                    </button>
                    
                    <div class="flex items-center gap-2 bg-zinc-900 px-4 py-2 rounded-2xl">
                        <div class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse"></div>
                        <span class="text-sm">Aberto</span>
                    </div>
                </div>
            </div>
            
            <!-- Dashboard Section -->
            <div id="dashboard" class="section p-8">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6 card">
                        <div class="flex justify-between">
                            <div>
                                <p class="text-zinc-400 text-sm">Ordens Abertas</p>
                                <p class="text-5xl font-bold mt-2" id="os-abertas">12</p>
                            </div>
                            <i class="fas fa-clipboard-list text-5xl text-orange-500/30"></i>
                        </div>
                        <p class="text-emerald-400 text-sm mt-4 flex items-center gap-1">
                            <i class="fas fa-arrow-up"></i> 3 hoje
                        </p>
                    </div>
                    
                    <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6 card">
                        <div class="flex justify-between">
                            <div>
                                <p class="text-zinc-400 text-sm">Faturamento Hoje</p>
                                <p class="text-5xl font-bold mt-2" id="faturamento">R$ 2.840</p>
                            </div>
                            <i class="fas fa-money-bill-wave text-5xl text-emerald-500/30"></i>
                        </div>
                        <p class="text-emerald-400 text-sm mt-4">+18% esta semana</p>
                    </div>
                    
                    <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6 card">
                        <div class="flex justify-between">
                            <div>
                                <p class="text-zinc-400 text-sm">Veículos em Oficina</p>
                                <p class="text-5xl font-bold mt-2">8</p>
                            </div>
                            <i class="fas fa-car text-5xl text-sky-500/30"></i>
                        </div>
                    </div>
                    
                    <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6 card">
                        <div class="flex justify-between">
                            <div>
                                <p class="text-zinc-400 text-sm">Orçamentos Pendentes</p>
                                <p class="text-5xl font-bold mt-2">5</p>
                            </div>
                            <i class="fas fa-file-invoice-dollar text-5xl text-amber-500/30"></i>
                        </div>
                    </div>
                </div>
                
                <div class="mt-10 grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <!-- Últimas OS -->
                    <div class="lg:col-span-2 bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6">
                        <h3 class="text-lg font-semibold mb-4 flex items-center justify-between">
                            Últimas Ordens de Serviço
                            <a href="#" onclick="showSection('ordens')" class="text-orange-500 text-sm hover:underline">Ver todas →</a>
                        </h3>
                        <table class="w-full">
                            <thead>
                                <tr class="border-b border-zinc-700 text-zinc-400 text-sm">
                                    <th class="text-left py-3">OS</th>
                                    <th class="text-left py-3">Veículo</th>
                                    <th class="text-left py-3">Cliente</th>
                                    <th class="text-left py-3">Status</th>
                                    <th class="text-right py-3">Valor</th>
                                </tr>
                            </thead>
                            <tbody id="ultimas-os" class="text-sm"></tbody>
                        </table>
                    </div>
                    
                    <!-- Pistons Decoration -->
                    <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl p-8 flex flex-col items-center justify-center text-center">
                        <div class="flex gap-8">
                            <div class="piston-icon">
                                <i class="fas fa-cog text-[120px] text-orange-600/20"></i>
                            </div>
                            <div class="piston-icon" style="animation-delay: 1.2s;">
                                <i class="fas fa-cog text-[120px] text-orange-600/20"></i>
                            </div>
                        </div>
                        <p class="text-zinc-400 mt-8 text-sm">autoGest</p>
                        <p class="text-2xl font-bold text-orange-500">Controle Total da Sua Oficina</p>
                    </div>
                </div>
            </div>
            
            <!-- Veículos Section -->
            <div id="veiculos" class="section hidden p-8">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-semibold">Cadastro de Veículos</h2>
                    <button onclick="novoVeiculo()" 
                            class="bg-white text-black px-6 py-3 rounded-2xl font-medium flex items-center gap-2 hover:bg-zinc-200">
                        <i class="fas fa-plus"></i> Novo Veículo
                    </button>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="lista-veiculos">
                    <!-- Populando via JS -->
                </div>
            </div>
            
            <!-- Ordens de Serviço -->
            <div id="ordens" class="section hidden p-8">
                <h2 class="text-2xl font-semibold mb-6">Ordens de Serviço</h2>
                <div class="bg-zinc-900/70 border border-zinc-700 rounded-3xl overflow-hidden">
                    <table class="w-full">
                        <thead class="bg-black">
                            <tr>
                                <th class="text-left p-6">OS #</th>
                                <th class="text-left p-6">Data</th>
                                <th class="text-left p-6">Veículo</th>
                                <th class="text-left p-6">Serviço</th>
                                <th class="text-left p-6">Status</th>
                                <th class="text-right p-6">Valor</th>
                                <th class="w-24"></th>
                            </tr>
                        </thead>
                        <tbody id="tabela-os" class="divide-y divide-zinc-800"></tbody>
                    </table>
                </div>
            </div>
            
            <!-- Orçamentos -->
            <div id="orcamentos" class="section hidden p-8">
                <h2 class="text-2xl font-semibold mb-6">Orçamentos</h2>
                <p class="text-zinc-400">Módulo de Orçamentos em desenvolvimento. <span class="text-orange-500 cursor-pointer hover:underline" onclick="alert('Funcionalidade em breve!')">Clique aqui para simular</span>.</p>
            </div>
            
            <!-- Financeiro -->
            <div id="financeiro" class="section hidden p-8">
                <h2 class="text-2xl font-semibold mb-6">Entrada e Saída de Dinheiro</h2>
                
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="bg-emerald-900/30 border border-emerald-700 rounded-3xl p-8">
                        <h3 class="text-emerald-400 font-medium flex items-center gap-2"><i class="fas fa-arrow-down"></i> Entradas</h3>
                        <p class="text-6xl font-bold mt-4">R$ 8.450</p>
                        <p class="text-sm text-zinc-400">Este mês</p>
                    </div>
                    <div class="bg-red-900/30 border border-red-700 rounded-3xl p-8">
                        <h3 class="text-red-400 font-medium flex items-center gap-2"><i class="fas fa-arrow-up"></i> Saídas</h3>
                        <p class="text-6xl font-bold mt-4">R$ 3.210</p>
                        <p class="text-sm text-zinc-400">Este mês</p>
                    </div>
                </div>
                
                <button onclick="registrarMovimento()" 
                        class="mt-8 bg-white text-black px-8 py-4 rounded-2xl font-semibold">
                    Registrar Nova Movimentação
                </button>
            </div>
        </div>
    </div>

    <!-- Modal Nova OS -->
    <div id="modal-os" class="hidden fixed inset-0 bg-black/80 flex items-center justify-center z-50">
        <div class="bg-zinc-900 w-full max-w-lg rounded-3xl p-8">
            <h3 class="text-xl font-semibold mb-6">Nova Ordem de Serviço</h3>
            <div class="space-y-4">
                <div>
                    <label class="block text-sm text-zinc-400 mb-1">Placa / Veículo</label>
                    <input id="os-placa" type="text" class="w-full bg-zinc-800 border border-zinc-700 rounded-2xl px-4 py-3" placeholder="ABC-1234">
                </div>
                <div>
                    <label class="block text-sm text-zinc-400 mb-1">Serviço Principal</label>
                    <input id="os-servico" type="text" class="w-full bg-zinc-800 border border-zinc-700 rounded-2xl px-4 py-3" placeholder="Troca de óleo e filtros">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm text-zinc-400 mb-1">Valor Estimado</label>
                        <input id="os-valor" type="text" class="w-full bg-zinc-800 border border-zinc-700 rounded-2xl px-4 py-3" placeholder="R$ 450,00">
                    </div>
                    <div>
                        <label class="block text-sm text-zinc-400 mb-1">Data</label>
                        <input type="date" class="w-full bg-zinc-800 border border-zinc-700 rounded-2xl px-4 py-3">
                    </div>
                </div>
            </div>
            <div class="flex gap-3 mt-8">
                <button onclick="fecharModal()" 
                        class="flex-1 py-4 border border-zinc-700 rounded-2xl">Cancelar</button>
                <button onclick="salvarOS()" 
                        class="flex-1 py-4 bg-orange-600 rounded-2xl">Criar OS</button>
            </div>
        </div>
    </div>

    <script>
        // Dados mock
        let veiculos = [
            { placa: "ABC-1234", modelo: "Honda Civic 2022", cliente: "João Silva", ano: 2022 },
            { placa: "XYZ-9876", modelo: "Toyota Corolla 2023", cliente: "Maria Oliveira", ano: 2023 },
        ];
        
        let ordens = [
            { id: "OS-001", data: "10/05/2026", placa: "ABC-1234", servico: "Troca de óleo", status: "Em andamento", valor: "R$ 280" },
            { id: "OS-002", data: "09/05/2026", placa: "XYZ-9876", servico: "Revisão completa", status: "Finalizada", valor: "R$ 890" },
        ];
        
        function showSection(section) {
            document.querySelectorAll('.section').forEach(s => s.classList.add('hidden'));
            document.getElementById(section).classList.remove('hidden');
            document.getElementById('page-title').textContent = section === 'dashboard' ? 'Dashboard' : 
                                                                section === 'veiculos' ? 'Veículos' :
                                                                section === 'ordens' ? 'Ordens de Serviço' :
                                                                section === 'orcamentos' ? 'Orçamentos' : 'Financeiro';
        }
        
        function populateVeiculos() {
            const container = document.getElementById('lista-veiculos');
            container.innerHTML = '';
            
            veiculos.forEach(v => {
                const div = document.createElement('div');
                div.className = "bg-zinc-900/70 border border-zinc-700 rounded-3xl p-6 card";
                div.innerHTML = `
                    <div class="flex justify-between">
                        <div>
                            <span class="text-2xl font-mono font-bold">${v.placa}</span>
                            <p class="text-lg mt-1">${v.modelo}</p>
                            <p class="text-zinc-400 text-sm">${v.cliente}</p>
                        </div>
                        <i class="fas fa-car text-5xl text-orange-600/30"></i>
                    </div>
                    <div class="mt-6 text-xs uppercase tracking-widest text-zinc-500">Ano ${v.ano}</div>
                `;
                container.appendChild(div);
            });
        }
        
        function populateOrdens() {
            const tbody = document.getElementById('tabela-os');
            tbody.innerHTML = '';
            
            ordens.forEach(os => {
                const tr = document.createElement('tr');
                tr.className = "hover:bg-zinc-800/50";
                tr.innerHTML = `
                    <td class="p-6 font-medium">${os.id}</td>
                    <td class="p-6 text-zinc-400">${os.data}</td>
                    <td class="p-6">${os.placa}</td>
                    <td class="p-6">${os.servico}</td>
                    <td class="p-6">
                        <span class="px-4 py-1 rounded-full text-xs ${os.status === 'Finalizada' ? 'bg-emerald-900 text-emerald-400' : 'bg-amber-900 text-amber-400'}">
                            ${os.status}
                        </span>
                    </td>
                    <td class="p-6 text-right font-medium">${os.valor}</td>
                    <td class="p-6 text-center">
                        <button onclick="verOS('${os.id}')" class="text-orange-500 hover:text-orange-400">
                            <i class="fas fa-eye"></i>
                        </button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }
        
        function populateUltimasOS() {
            const tbody = document.getElementById('ultimas-os');
            tbody.innerHTML = '';
            
            ordens.forEach(os => {
                const tr = document.createElement('tr');
                tr.className = "border-b border-zinc-700 last:border-none";
                tr.innerHTML = `
                    <td class="py-4">${os.id}</td>
                    <td class="py-4">${os.placa}</td>
                    <td class="py-4 text-zinc-400">João Silva</td>
                    <td class="py-4">
                        <span class="px-3 py-1 text-xs rounded-full ${os.status === 'Finalizada' ? 'bg-emerald-900 text-emerald-400' : 'bg-amber-900 text-amber-400'}">
                            ${os.status}
                        </span>
                    </td>
                    <td class="py-4 text-right font-medium">${os.valor}</td>
                `;
                tbody.appendChild(tr);
            });
        }
        
        function novaOS() {
            document.getElementById('modal-os').classList.remove('hidden');
        }
        
        function fecharModal() {
            document.getElementById('modal-os').classList.add('hidden');
        }
        
        function salvarOS() {
            const placa = document.getElementById('os-placa').value || "DEF-5678";
            const servico = document.getElementById('os-servico').value || "Serviço Geral";
            
            ordens.unshift({
                id: "OS-" + String(100 + ordens.length).padStart(3, '0'),
                data: "11/05/2026",
                placa: placa,
                servico: servico,
                status: "Em andamento",
                valor: "R$ 450"
            });
            
            fecharModal();
            populateOrdens();
            populateUltimasOS();
            
            alert("✅ Ordem de Serviço criada com sucesso!");
        }
        
        function novoVeiculo() {
            const placa = prompt("Digite a placa do veículo:");
            if (!placa) return;
            
            const modelo = prompt("Modelo do veículo:");
            veiculos.push({
                placa: placa.toUpperCase(),
                modelo: modelo || "Veículo Novo",
                cliente: "Novo Cliente",
                ano: 2024
            });
            populateVeiculos();
        }
        
        function verOS(id) {
            alert(Visualizando detalhes da ${id} (simulação));
        }
        
        function registrarMovimento() {
            alert("📋 Formulário de Entrada/Saída aberto (simulação)");
        }
        
        // Inicialização
        window.onload = function() {
            populateVeiculos();
            populateOrdens();
            populateUltimasOS();
            showSection('dashboard');
            
            // Tailwind script já carregado
            console.log("%c✅ autoGest carregado com sucesso!", "color: #f97316; font-size: 14px;");
        };
    </script>
</body>
</html>
