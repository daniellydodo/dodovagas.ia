# dodovagas.ia
Site criado para estudo em conjunto com IA, objetivo do projeto é capitar vagas compatíveis com o currículo analisado a partir de descrição por extenso ou pdf 

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DodóVagas.ia - Danielly</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <style>
    :root {
      --bg-cream: #e8ddcb;
      --sand-gold: #cdb380;
      --teal-primary: #036564;
      --petrol-dark: #033649;
      --navy-deep: #031634;
    }

    body {
      background-color: var(--bg-cream);
      color: var(--navy-deep);
      background-image:
        radial-gradient(circle at 8% 12%, rgba(205, 179, 128, 0.28) 0%, transparent 38%),
        radial-gradient(circle at 92% 6%, rgba(3, 101, 100, 0.14) 0%, transparent 42%);
    }

    .surface-card {
      background: rgba(255, 252, 247, 0.94);
      border: 1px solid rgba(3, 54, 73, 0.14);
      box-shadow: 0 12px 30px -18px rgba(3, 22, 52, 0.35);
    }

    .btn-primary {
      background-color: var(--teal-primary);
      color: #fdfaf4;
      transition: transform 0.16s ease, background-color 0.16s ease, box-shadow 0.16s ease;
    }

    .btn-primary:hover {
      background-color: var(--petrol-dark);
      transform: translateY(-1px);
      box-shadow: 0 8px 18px -10px rgba(3, 22, 52, 0.65);
    }

    .tab-active {
      border-bottom: 3px solid var(--teal-primary);
      color: var(--teal-primary);
      font-weight: 700;
    }

    .vaga-card {
      background: #fffdf9;
      border: 1px solid rgba(3, 54, 73, 0.14);
      transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
    }

    .vaga-card:hover {
      transform: translateY(-2px);
      border-color: var(--teal-primary);
      box-shadow: 0 14px 26px -18px rgba(3, 22, 52, 0.45);
    }
  </style>
</head>
<body class="min-h-screen">

  <!-- Cabeçalho -->
  <header class="sticky top-0 z-20 backdrop-blur-md border-b border-[#033649]/15 bg-[#e8ddcb]/92">
    <div class="max-w-5xl mx-auto px-4 py-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-[#031634] flex items-center justify-center shrink-0 shadow-sm">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <circle cx="12" cy="12" r="8" stroke="#cdb380" stroke-width="1.8" stroke-dasharray="3 2.5"/>
            <circle cx="12" cy="12" r="3.2" fill="#036564" stroke="#e8ddcb" stroke-width="1.2"/>
            <path d="M12 4V7M17.5 6.5L15.4 8.6" stroke="#e8ddcb" stroke-width="1.6" stroke-linecap="round"/>
          </svg>
        </div>
        <div>
          <h1 class="text-xl font-bold tracking-tight text-[#031634]">DodóVagas.ia</h1>
          <p class="text-xs text-[#033649]/80">Radar editorial de vagas, match com currículo e candidaturas</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <input
          id="apiKeyInput"
          type="password"
          placeholder="Gemini API Key (opcional)"
          class="text-xs px-3 py-2 border border-[#033649]/25 bg-[#fffdf9] rounded-lg w-52 focus:outline-none focus:ring-2 focus:ring-[#036564]"
        />
        <button
          type="button"
          onclick="salvarChave()"
          class="text-xs btn-primary px-3.5 py-2 rounded-lg font-medium cursor-pointer"
        >
          Salvar
        </button>
      </div>
    </div>

    <!-- Navegação por Abas -->
    <nav class="max-w-5xl mx-auto px-4 flex gap-6 text-sm overflow-x-auto" aria-label="Seções do aplicativo">
      <button type="button" onclick="mudarAba('radar')" id="tab-radar" class="py-3 tab-active whitespace-nowrap cursor-pointer">Radar de Vagas (Auto)</button>
      <button type="button" onclick="mudarAba('perfil')" id="tab-perfil" class="py-3 text-[#033649]/70 hover:text-[#036564] whitespace-nowrap cursor-pointer">Meu Perfil & PDF</button>
      <button type="button" onclick="mudarAba('analisar')" id="tab-analisar" class="py-3 text-[#033649]/70 hover:text-[#036564] whitespace-nowrap cursor-pointer">Analisar Vaga Manual</button>
      <button type="button" onclick="mudarAba('candidaturas')" id="tab-candidaturas" class="py-3 text-[#033649]/70 hover:text-[#036564] whitespace-nowrap cursor-pointer">Minhas Candidaturas</button>
    </nav>
  </header>

  <main class="max-w-5xl mx-auto px-4 py-6 space-y-6">

    <!-- Banner Editorial -->
    <section class="rounded-2xl overflow-hidden bg-[#031634] text-[#e8ddcb] relative border border-[#cdb380]/30 shadow-md">
      <svg class="absolute inset-0 w-full h-full pointer-events-none" viewBox="0 0 900 220" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
        <circle cx="770" cy="45" r="130" fill="#036564" opacity="0.45"/>
        <circle cx="840" cy="185" r="110" fill="#cdb380" opacity="0.18"/>
        <path d="M-20 190 Q220 120 460 175 T920 140" fill="none" stroke="#cdb380" stroke-width="1.5" opacity="0.35"/>
        <path d="M620 110 C680 55, 760 65, 795 125 C825 175, 745 215, 685 185" fill="none" stroke="#e8ddcb" stroke-width="1.2" opacity="0.22"/>
      </svg>

      <div class="relative p-6 sm:p-7 flex flex-col md:flex-row md:items-center justify-between gap-5">
        <div class="max-w-xl">
          <span class="inline-flex items-center gap-1.5 text-[11px] uppercase tracking-wider px-2.5 py-1 rounded-full bg-[#036564] text-[#e8ddcb] border border-[#cdb380]/40 mb-2">
            Edição UX & Carreira • Home Office
          </span>
          <h2 class="text-2xl font-bold leading-snug text-[#fffdf9]">
            Curadoria inteligente para o seu próximo passo
          </h2>
          <p class="text-sm text-[#e8ddcb]/85 mt-1.5">
            Foco em <strong>Auxiliar Administrativo</strong>, <strong>Estágio</strong> e <strong>Trainee</strong>, cruzando suas rotinas, Digisat, Excel e Sistemas de Informação sem duplicatas.
          </p>
        </div>

        <div class="hidden sm:flex items-center justify-center shrink-0">
          <svg width="148" height="96" viewBox="0 0 148 96" fill="none" aria-hidden="true">
            <rect x="12" y="14" width="96" height="68" rx="10" fill="#033649" stroke="#cdb380" stroke-width="1.5"/>
            <rect x="24" y="28" width="46" height="6" rx="3" fill="#cdb380"/>
            <rect x="24" y="42" width="68" height="5" rx="2.5" fill="#e8ddcb" opacity="0.5"/>
            <rect x="24" y="54" width="54" height="5" rx="2.5" fill="#e8ddcb" opacity="0.35"/>
            <circle cx="112" cy="64" r="20" fill="#036564" stroke="#e8ddcb" stroke-width="1.8"/>
            <path d="M105 64L110 69L120 58" stroke="#fffdf9" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
      </div>
    </section>

    <!-- ABA 1: RADAR AUTOMÁTICO DE VAGAS -->
    <section id="aba-radar" class="space-y-6">
      <div class="surface-card p-6 rounded-2xl">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-5">
          <div>
            <h2 class="text-lg font-bold text-[#031634]">Radar Automático — Home Office</h2>
            <p class="text-sm text-[#033649]/75">Lista sem repetição com nome da vaga, função, especificação e link.</p>
          </div>
          <button
            type="button"
            onclick="buscarVagasAutomatico()"
            id="btnBuscarAuto"
            class="btn-primary text-sm px-5 py-2.5 rounded-xl font-semibold shrink-0 cursor-pointer"
          >
            Atualizar Radar
          </button>
        </div>

        <div class="flex flex-wrap gap-2 mb-5">
          <button type="button" onclick="filtrarRadar('todas')" class="filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#036564] text-[#fffdf9] font-medium cursor-pointer" data-filtro="todas">Todas</button>
          <button type="button" onclick="filtrarRadar('administrativo')" class="filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#e8ddcb] text-[#031634] hover:bg-[#cdb380]/50 cursor-pointer" data-filtro="administrativo">Auxiliar Administrativo</button>
          <button type="button" onclick="filtrarRadar('estagio')" class="filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#e8ddcb] text-[#031634] hover:bg-[#cdb380]/50 cursor-pointer" data-filtro="estagio">Estágio</button>
          <button type="button" onclick="filtrarRadar('trainee')" class="filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#e8ddcb] text-[#031634] hover:bg-[#cdb380]/50 cursor-pointer" data-filtro="trainee">Trainee</button>
        </div>

        <div class="bg-[#e8ddcb]/55 border border-[#cdb380]/60 rounded-xl p-3.5 mb-5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
          <span class="text-[#033649] font-medium">Complementar busca direta (Home Office):</span>
          <div class="flex flex-wrap gap-2">
            <a href="https://www.linkedin.com/jobs/search/?keywords=Auxiliar%20Administrativo%20OR%20Estagio%20OR%20Trainee&f_WT=2" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 bg-[#fffdf9] border border-[#033649]/20 rounded-lg hover:border-[#036564] text-[#031634]">LinkedIn Remoto</a>
            <a href="https://portal.gupy.io/job-search/term=auxiliar%20administrativo%20remoto" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 bg-[#fffdf9] border border-[#033649]/20 rounded-lg hover:border-[#036564] text-[#031634]">Gupy Admin</a>
            <a href="https://portal.gupy.io/job-search/term=estagio%20sistemas%20de%20informacao%20remoto" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 bg-[#fffdf9] border border-[#033649]/20 rounded-lg hover:border-[#036564] text-[#031634]">Gupy Estágio TI</a>
            <a href="https://br.indeed.com/jobs?q=auxiliar+administrativo+ou+estagio+ou+trainee&l=Remoto" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 bg-[#fffdf9] border border-[#033649]/20 rounded-lg hover:border-[#036564] text-[#031634]">Indeed Remoto</a>
          </div>
        </div>

        <div id="statusRadar" class="text-xs text-[#033649]/75 mb-3"></div>
        <div id="listaRadar" class="space-y-3.5"></div>
      </div>
    </section>

    <!-- ABA 2: PERFIL E PDF -->
    <section id="aba-perfil" class="hidden space-y-6">
      <div class="surface-card p-6 rounded-2xl">
        <h2 class="text-lg font-bold text-[#031634] mb-1">Seu Currículo</h2>
        <p class="text-sm text-[#033649]/75 mb-4">Envie um PDF para extração automática no navegador ou ajuste o texto base do seu perfil.</p>

        <div class="flex flex-col sm:flex-row gap-3 items-start sm:items-center mb-4">
          <input
            type="file"
            id="pdfInput"
            accept="application/pdf"
            class="text-sm text-[#033649] file:mr-3 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-sm file:font-medium file:bg-[#e8ddcb] file:text-[#031634] hover:file:bg-[#cdb380]/50 cursor-pointer"
          />
          <span id="pdfStatus" class="text-xs text-[#033649]/75"></span>
        </div>

        <textarea
          id="curriculoTexto"
          rows="10"
          class="w-full p-3 border border-[#033649]/25 bg-[#fffdf9] rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-[#036564]"
        ></textarea>

        <div class="mt-4 flex flex-wrap gap-3">
          <button type="button" onclick="salvarPerfil()" class="bg-[#031634] text-[#fffdf9] text-sm px-4 py-2.5 rounded-xl hover:bg-[#033649] transition cursor-pointer">
            Salvar Perfil
          </button>
          <button type="button" onclick="analisarPerfilIA()" class="btn-primary text-sm px-4 py-2.5 rounded-xl font-medium cursor-pointer">
            Analisar Perfil com IA
          </button>
        </div>

        <div id="resultadoPerfil" class="mt-5 hidden bg-[#e8ddcb]/50 border border-[#036564]/25 rounded-xl p-4 text-sm text-[#031634]"></div>
      </div>
    </section>

    <!-- ABA 3: ANALISAR VAGA MANUAL -->
    <section id="aba-analisar" class="hidden space-y-6">
      <div class="surface-card p-6 rounded-2xl">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
          <div>
            <h2 class="text-lg font-bold text-[#031634]">Analisar Compatibilidade com uma Vaga</h2>
            <p class="text-sm text-[#033649]/75">Cole a descrição da vaga ou teste com um exemplo.</p>
          </div>
          <div class="flex gap-2">
            <button type="button" onclick="carregarExemplo(0)" class="text-xs bg-[#e8ddcb] hover:bg-[#cdb380]/60 text-[#031634] px-3 py-1.5 rounded-lg cursor-pointer">Exemplo Admin</button>
            <button type="button" onclick="carregarExemplo(1)" class="text-xs bg-[#e8ddcb] hover:bg-[#cdb380]/60 text-[#031634] px-3 py-1.5 rounded-lg cursor-pointer">Exemplo Estágio TI</button>
          </div>
        </div>

        <div class="grid sm:grid-cols-2 gap-3 mb-3">
          <input id="vagaTitulo" type="text" placeholder="Cargo (ex: Auxiliar Administrativo)" class="p-2.5 border border-[#033649]/25 bg-[#fffdf9] rounded-xl text-sm" />
          <input id="vagaEmpresa" type="text" placeholder="Empresa" class="p-2.5 border border-[#033649]/25 bg-[#fffdf9] rounded-xl text-sm" />
        </div>

        <textarea
          id="vagaDescricao"
          rows="7"
          placeholder="Cole aqui a descrição completa da vaga..."
          class="w-full p-3 border border-[#033649]/25 bg-[#fffdf9] rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-[#036564]"
        ></textarea>

        <div class="mt-4 flex flex-wrap gap-3 items-center">
          <button type="button" onclick="analisarVaga()" class="btn-primary text-sm px-5 py-2.5 rounded-xl font-semibold cursor-pointer">
            Calcular Match com IA
          </button>
          <span id="vagaLoading" class="text-sm text-[#033649]/75 hidden">Analisando...</span>
        </div>

        <div id="resultadoVaga" class="mt-6 hidden space-y-4"></div>
      </div>
    </section>

    <!-- ABA 4: MINHAS CANDIDATURAS -->
    <section id="aba-candidaturas" class="hidden space-y-6">
      <div class="surface-card p-6 rounded-2xl">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
          <h2 class="text-lg font-bold text-[#031634]">Minhas Candidaturas</h2>
          <select id="filtroStatus" onchange="renderizarCandidaturas()" class="text-xs p-2 border border-[#033649]/25 rounded-lg bg-[#fffdf9]">
            <option value="Todas">Todas</option>
            <option value="Salva">Salva</option>
            <option value="Enviada">Enviada</option>
            <option value="Entrevista">Entrevista</option>
            <option value="Recusada">Recusada</option>
          </select>
        </div>
        <div id="listaCandidaturas" class="space-y-3 text-sm text-[#033649]"></div>
      </div>
    </section>

  </main>

  <script>
    if (window.pdfjsLib) {
      pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    }

    const curriculoPadrao = `Danielly Dodó de Sousa
Auxiliar Administrativo | Sistemas de Informação em formação | Interesse em Design Gráfico e UX/UI
Carangola - MG | (32) 99925-3178 | daniellydodo@gmail.com

RESUMO:
Experiência em rotinas administrativas, atendimento ao público, recepção, caixa e suporte operacional. Cursa Sistemas de Informação (UEMG Carangola) e possui curso de Design Gráfico (Fundação Bradesco).

EXPERIÊNCIAS:
- Construtora Alterosa (fev. 2025 - jul. 2025): Auxiliar de Escritório / Secretária. Rotinas administrativas, fiscais e RH, organização de documentos, Excel, Word, sistema Digisat e compras.
- Alô Açaí Delivery - Divino/MG (dez. 2023 - abr. 2025): Atendente / Recepção / Caixa. Atendimento presencial e WhatsApp, pedidos, caixa e estoque.
- O Boticário: Consultora de Vendas. Atendimento ao cliente e apoio a vendas.

CONHECIMENTOS:
Rotinas administrativas, Excel, Word, Digisat, atendimento, compras, estoque, Design Gráfico, UX/UI e tecnologia.`;

    const radarBase = [
      {
        titulo: "Auxiliar Administrativo Home Office",
        empresa: "Grupo Operacional BR",
        categoria: "administrativo",
        funcao: "Apoio administrativo, conferência documental e atendimento interno",
        especificacao: "Excel intermediário, organização de planilhas, emissão de relatórios e comunicação por e-mail/WhatsApp.",
        url: "https://www.linkedin.com/jobs/search/?keywords=Auxiliar%20Administrativo&f_WT=2"
      },
      {
        titulo: "Assistente de Cadastro e Backoffice (Remoto)",
        empresa: "Rede Varejo & Logística",
        categoria: "administrativo",
        funcao: "Cadastro de produtos, revisão fiscal básica e suporte a sistemas",
        especificacao: "Atenção a detalhes, familiaridade com ERPs (ex.: Digisat) e rotina de estoque.",
        url: "https://portal.gupy.io/job-search/term=assistente%20administrativo%20remoto"
      },
      {
        titulo: "Estágio em Sistemas de Informação / Operações (Remoto)",
        empresa: "Plataforma Digital Sul",
        categoria: "estagio",
        funcao: "Suporte a fluxos internos, documentação de processos e melhoria de telas",
        especificacao: "Cursando Sistemas de Informação, noções de UX/UI e colaboração com times de produto.",
        url: "https://portal.gupy.io/job-search/term=estagio%20sistemas%20de%20informacao%20remoto"
      },
      {
        titulo: "Estágio em UX/UI e Conteúdo Digital (Home Office)",
        empresa: "Estúdio Criativo MG",
        categoria: "estagio",
        funcao: "Apoio em prototipagem básica, peças visuais e organização de componentes",
        especificacao: "Sensibilidade estética, base em Design Gráfico e organização de arquivos.",
        url: "https://br.indeed.com/jobs?q=estagio+ux+ui&l=Remoto"
      },
      {
        titulo: "Programa Trainee Operações & Clientes (Remoto)",
        empresa: "Serviços Corporativos SA",
        categoria: "trainee",
        funcao: "Rotação entre atendimento consultivo, indicadores e melhoria operacional",
        especificacao: "Perfil analítico, comunicação clara e facilidade para aprender ferramentas digitais.",
        url: "https://www.linkedin.com/jobs/search/?keywords=Trainee%20Operacoes&f_WT=2"
      }
    ];

    const exemplosVagas = [
      {
        titulo: "Auxiliar Administrativo",
        empresa: "Construtora Modelo",
        descricao: "Buscamos Auxiliar Administrativo para apoio em rotinas de escritório, organização de documentos, controle de planilhas em Excel, atendimento via WhatsApp, apoio ao RH/fiscal e lançamento de dados em sistema. Diferencial: conhecimento em Digisat ou compras."
      },
      {
        titulo: "Estágio em Sistemas de Informação / UX",
        empresa: "Tech Solutions",
        descricao: "Oportunidade remota para estudantes de Sistemas de Informação ou áreas correlatas. Apoio em organização de informações, suporte ao usuário, melhoria de interfaces (UX/UI) e criação de materiais básicos de design gráfico."
      }
    ];

    let filtroAtualRadar = 'todas';
    let vagasRadarAtuais = [];

    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('curriculoTexto').value = localStorage.getItem('dodovagas_curriculo') || curriculoPadrao;
      document.getElementById('apiKeyInput').value = localStorage.getItem('dodovagas_apikey') || '';
      buscarVagasAutomatico();
      renderizarCandidaturas();
    });

    function mudarAba(aba) {
      ['radar', 'perfil', 'analisar', 'candidaturas'].forEach(nome => {
        document.getElementById(`aba-${nome}`).classList.add('hidden');
        const btn = document.getElementById(`tab-${nome}`);
        btn.classList.remove('tab-active');
        btn.classList.add('text-[#033649]/70');
      });
      document.getElementById(`aba-${aba}`).classList.remove('hidden');
      const ativo = document.getElementById(`tab-${aba}`);
      ativo.classList.add('tab-active');
      ativo.classList.remove('text-[#033649]/70');
    }

    function salvarChave() {
      const chave = document.getElementById('apiKeyInput').value.trim();
      localStorage.setItem('dodovagas_apikey', chave);
      alert(chave ? 'Chave API salva no navegador!' : 'Chave removida (usando modo local).');
    }

    function salvarPerfil() {
      const texto = document.getElementById('curriculoTexto').value;
      localStorage.setItem('dodovagas_curriculo', texto);
      alert('Perfil salvo com sucesso!');
      renderizarRadar();
    }

    function calcularMatchSimples(textoVaga) {
      const curriculo = (document.getElementById('curriculoTexto').value || curriculoPadrao).toLowerCase();
      const termos = ['administrativo', 'excel', 'word', 'digisat', 'whatsapp', 'atendimento', 'rh', 'fiscal', 'compras', 'estoque', 'sistemas de informação', 'ux', 'ui', 'design gráfico', 'remoto', 'operações'];
      const alvo = textoVaga.toLowerCase();
      const avaliados = termos.filter(t => alvo.includes(t));
      if (!avaliados.length) return 75;
      const acertos = avaliados.filter(t => curriculo.includes(t)).length;
      return Math.min(96, Math.max(52, Math.round((acertos / avaliados.length) * 100)));
    }

    function deduplicarVagas(lista) {
      const vistos = new Set();
      return lista.filter(v => {
        const chave = `${v.titulo.toLowerCase().trim()}|${v.empresa.toLowerCase().trim()}`;
        if (vistos.has(chave)) return false;
        vistos.add(chave);
        return true;
      });
    }

    function buscarVagasAutomatico() {
      vagasRadarAtuais = deduplicarVagas([...radarBase]);
      document.getElementById('statusRadar').textContent =
        `Curadoria atualizada (${vagasRadarAtuais.length} vagas sem duplicatas). Para captura em tempo real de portais fechados, use os atalhos diretos ao lado.`;
      renderizarRadar();
    }

    function filtrarRadar(categoria) {
      filtroAtualRadar = categoria;
      document.querySelectorAll('.filtro-radar-btn').forEach(btn => {
        const ativa = btn.dataset.filtro === categoria;
        btn.className = ativa
          ? 'filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#036564] text-[#fffdf9] font-medium cursor-pointer'
          : 'filtro-radar-btn text-xs px-3.5 py-1.5 rounded-full bg-[#e8ddcb] text-[#031634] hover:bg-[#cdb380]/50 cursor-pointer';
      });
      renderizarRadar();
    }

    function renderizarRadar() {
      const container = document.getElementById('listaRadar');
      const filtradas = filtroAtualRadar === 'todas'
        ? vagasRadarAtuais
        : vagasRadarAtuais.filter(v => v.categoria === filtroAtualRadar);

      if (!filtradas.length) {
        container.innerHTML = `<p class="text-sm text-[#033649]/70 py-4">Nenhuma vaga encontrada nesse filtro.</p>`;
        return;
      }

      container.innerHTML = filtradas.map((v, idx) => {
        const match = calcularMatchSimples(`${v.titulo} ${v.funcao} ${v.especificacao}`);
        return `
          <article class="vaga-card p-4 rounded-xl flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-2">
                <h3 class="font-bold text-[#031634]">${v.titulo}</h3>
                <span class="text-[11px] px-2.5 py-0.5 rounded-full bg-[#e8ddcb] text-[#033649] font-medium">${v.empresa}</span>
                <span class="text-[11px] px-2.5 py-0.5 rounded-full bg-[#036564]/12 text-[#036564] font-semibold">Match ${match}%</span>
              </div>
              <p class="text-xs text-[#033649]/90"><strong>Função:</strong> ${v.funcao}</p>
              <p class="text-xs text-[#033649]/75"><strong>Especificação:</strong> ${v.especificacao}</p>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <a href="${v.url}" target="_blank" rel="noopener noreferrer" class="text-xs px-3 py-2 rounded-lg border border-[#033649]/25 text-[#031634] hover:border-[#036564]">Abrir vaga</a>
              <button type="button" onclick="salvarRadarEmCandidaturas(${idx}, ${match})" class="text-xs btn-primary px-3 py-2 rounded-lg font-medium cursor-pointer">Salvar</button>
            </div>
          </article>
        `;
      }).join('');
    }

    function salvarRadarEmCandidaturas(idx, nota) {
      const vaga = vagasRadarAtuais[idx];
      if (!vaga) return;
      salvarCandidatura(vaga.titulo, vaga.empresa, nota);
    }

    document.getElementById('pdfInput').addEventListener('change', async (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const status = document.getElementById('pdfStatus');
      status.textContent = 'Lendo PDF...';

      try {
        const buffer = await file.arrayBuffer();
        const pdf = await pdfjsLib.getDocument({ data: buffer }).promise;
        let textoCompleto = '';
        for (let i = 1; i <= pdf.numPages; i++) {
          const page = await pdf.getPage(i);
          const content = await page.getTextContent();
          textoCompleto += content.items.map(item => item.str).join(' ') + '\n';
        }
        const limpo = textoCompleto.trim();
        document.getElementById('curriculoTexto').value = limpo;
        localStorage.setItem('dodovagas_curriculo', limpo);
        status.textContent = `PDF carregado (${pdf.numPages} página(s))!`;
        renderizarRadar();
      } catch (err) {
        status.textContent = 'Erro ao ler o PDF.';
        console.error(err);
      }
    });

    async function chamarGemini(prompt) {
      const apiKey = localStorage.getItem('dodovagas_apikey');
      if (!apiKey) return null;

      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
      const res = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }],
          generationConfig: { responseMimeType: 'application/json' }
        })
      });
      if (!res.ok) throw new Error('Erro na API Gemini');
      const data = await res.json();
      return JSON.parse(data.candidates[0].content.parts[0].text);
    }

    async function analisarPerfilIA() {
      const box = document.getElementById('resultadoPerfil');
      box.classList.remove('hidden');
      box.innerHTML = 'Analisando seu perfil...';

      const curriculo = document.getElementById('curriculoTexto').value;
      try {
        const ia = await chamarGemini(
          `Analise este currículo e retorne um JSON com os campos: "pontos_fortes" (array de strings), "cargos_sugeridos" (array de strings) e "dica_melhoria" (string).\n\nCurrículo:\n${curriculo}`
        );
        if (ia) {
          box.innerHTML = `
            <p class="font-semibold text-[#036564] mb-2">Diagnóstico com IA:</p>
            <p><strong>Cargos ideais:</strong> ${(ia.cargos_sugeridos || []).join(', ')}</p>
            <p class="mt-2"><strong>Pontos fortes:</strong> ${(ia.pontos_fortes || []).join(', ')}</p>
            <p class="mt-2"><strong>Dica rápida:</strong> ${ia.dica_melhoria || ''}</p>
          `;
          return;
        }
      } catch (e) {
        console.warn('Fallback para análise local:', e);
      }

      box.innerHTML = `
        <p class="font-semibold text-[#036564] mb-2">Análise local (adicione sua Gemini API Key no topo para análise avançada):</p>
        <p><strong>Cargos com maior aderência:</strong> Auxiliar Administrativo, Assistente de Escritório, Estágio em Sistemas de Informação, Atendimento/Suporte.</p>
        <p class="mt-2"><strong>Destaque do currículo:</strong> Combinação de rotina administrativa (Digisat, Excel, RH/fiscal) com tecnologia (Sistemas de Informação - UEMG) e Design Gráfico.</p>
      `;
    }

    function carregarExemplo(i) {
      const ex = exemplosVagas[i];
      document.getElementById('vagaTitulo').value = ex.titulo;
      document.getElementById('vagaEmpresa').value = ex.empresa;
      document.getElementById('vagaDescricao').value = ex.descricao;
    }

    async function analisarVaga() {
      const titulo = document.getElementById('vagaTitulo').value.trim() || 'Vaga sem título';
      const empresa = document.getElementById('vagaEmpresa').value.trim() || 'Empresa não informada';
      const descricao = document.getElementById('vagaDescricao').value.trim();
      const curriculo = document.getElementById('curriculoTexto').value;

      if (!descricao) return alert('Cole a descrição da vaga primeiro!');

      const loading = document.getElementById('vagaLoading');
      const resultBox = document.getElementById('resultadoVaga');
      loading.classList.remove('hidden');
      resultBox.classList.add('hidden');

      let analise = null;
      try {
        analise = await chamarGemini(
          `Compare o currículo com a vaga e retorne JSON com: "nota" (número 0 a 100), "pontos_fortes" (array), "lacunas" (array), "mensagem_candidatura" (string curta e natural).\n\nCurrículo:\n${curriculo}\n\nVaga (${titulo} - ${empresa}):\n${descricao}`
        );
      } catch (e) {
        console.warn('Usando cálculo local:', e);
      }

      if (!analise) {
        const palavras = ['administrativo', 'excel', 'word', 'digisat', 'whatsapp', 'atendimento', 'rh', 'fiscal', 'compras', 'estoque', 'sistemas de informação', 'ux', 'ui', 'design gráfico', 'organização', 'remoto'];
        const descLow = descricao.toLowerCase();
        const currLow = curriculo.toLowerCase();
        const presentes = [];
        const faltam = [];
        palavras.forEach(p => {
          if (descLow.includes(p)) {
            if (currLow.includes(p)) presentes.push(p);
            else faltam.push(p);
          }
        });
        const total = presentes.length + faltam.length || 1;
        const nota = Math.min(98, Math.max(45, Math.round((presentes.length / total) * 100)));
        analise = {
          nota,
          pontos_fortes: presentes.length ? presentes : ['Perfil administrativo e de atendimento'],
          lacunas: faltam.length ? faltam : ['Nenhuma lacuna óbvia detectada'],
          mensagem_candidatura: `Olá! Tenho interesse na vaga de ${titulo} na ${empresa}. Tenho experiência em rotinas administrativas, atendimento ao cliente e curso Sistemas de Informação na UEMG. Fico à disposição para conversarmos!`
        };
      }

      loading.classList.add('hidden');
      resultBox.classList.remove('hidden');
      const tituloEscapado = JSON.stringify(titulo);
      const empresaEscapada = JSON.stringify(empresa);

      resultBox.innerHTML = `
        <div class="p-4 rounded-xl bg-[#fffdf9] border border-[#033649]/20">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h3 class="font-bold text-[#031634]">${titulo} — ${empresa}</h3>
              <p class="text-xs text-[#033649]/70">Compatibilidade estimada</p>
            </div>
            <div class="text-2xl font-bold ${analise.nota >= 75 ? 'text-[#036564]' : 'text-[#033649]'}">${analise.nota}%</div>
          </div>
          <div class="grid sm:grid-cols-2 gap-3 text-sm mb-4">
            <div class="bg-[#036564]/10 border border-[#036564]/25 p-3 rounded-lg">
              <strong class="text-[#031634]">Pontos fortes:</strong>
              <p class="text-[#033649] mt-1">${(analise.pontos_fortes || []).join(', ')}</p>
            </div>
            <div class="bg-[#e8ddcb]/70 border border-[#cdb380] p-3 rounded-lg">
              <strong class="text-[#031634]">O que destacar / melhorar:</strong>
              <p class="text-[#033649] mt-1">${(analise.lacunas || []).join(', ')}</p>
            </div>
          </div>
          <div class="bg-white border border-[#033649]/15 p-3 rounded-lg text-sm mb-3">
            <strong class="block mb-1 text-[#031634]">Mensagem sugerida de candidatura:</strong>
            <p id="msgSugerida" class="text-[#033649]/85">${analise.mensagem_candidatura}</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="navigator.clipboard.writeText(document.getElementById('msgSugerida').innerText); alert('Mensagem copiada!')" class="text-xs bg-[#031634] text-white px-3 py-2 rounded-lg hover:bg-[#033649] cursor-pointer">Copiar Mensagem</button>
            <button type="button" onclick='salvarCandidatura(${tituloEscapado}, ${empresaEscapada}, ${Number(analise.nota) || 0})' class="text-xs btn-primary px-3 py-2 rounded-lg cursor-pointer">Salvar em Candidaturas</button>
          </div>
        </div>
      `;
    }

    function salvarCandidatura(titulo, empresa, nota) {
      const lista = JSON.parse(localStorage.getItem('dodovagas_candidaturas') || '[]');
      lista.unshift({
        id: Date.now(),
        titulo,
        empresa,
        nota,
        status: 'Salva',
        data: new Date().toLocaleDateString('pt-BR')
      });
      localStorage.setItem('dodovagas_candidaturas', JSON.stringify(lista));
      renderizarCandidaturas();
      alert('Vaga salva em Minhas Candidaturas!');
    }

    function atualizarStatus(id, novoStatus) {
      const lista = JSON.parse(localStorage.getItem('dodovagas_candidaturas') || '[]');
      const item = lista.find(v => v.id === id);
      if (item) item.status = novoStatus;
      localStorage.setItem('dodovagas_candidaturas', JSON.stringify(lista));
      renderizarCandidaturas();
    }

    function excluirCandidatura(id) {
      let lista = JSON.parse(localStorage.getItem('dodovagas_candidaturas') || '[]');
      lista = lista.filter(v => v.id !== id);
      localStorage.setItem('dodovagas_candidaturas', JSON.stringify(lista));
      renderizarCandidaturas();
    }

    function renderizarCandidaturas() {
      const container = document.getElementById('listaCandidaturas');
      const filtro = document.getElementById('filtroStatus').value;
      const lista = JSON.parse(localStorage.getItem('dodovagas_candidaturas') || '[]');

      const filtrada = filtro === 'Todas' ? lista : lista.filter(v => v.status === filtro);

      if (!filtrada.length) {
        container.innerHTML = `<p class="text-[#033649]/60 text-center py-6">Nenhuma candidatura encontrada.</p>`;
        return;
      }

      container.innerHTML = filtrada.map(v => `
        <div class="p-4 border border-[#033649]/15 rounded-xl bg-[#fffdf9] flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="font-semibold text-[#031634]">${v.titulo} <span class="font-normal text-[#033649]/70">— ${v.empresa}</span></div>
            <div class="text-xs text-[#033649]/70 mt-1">Match: <strong class="text-[#036564]">${v.nota}%</strong> • Salva em ${v.data}</div>
          </div>
          <div class="flex items-center gap-2">
            <select onchange="atualizarStatus(${v.id}, this.value)" class="text-xs p-1.5 border border-[#033649]/25 rounded-lg bg-white">
              ${['Salva', 'Enviada', 'Entrevista', 'Recusada'].map(st => `<option value="${st}" ${v.status === st ? 'selected' : ''}>${st}</option>`).join('')}
            </select>
            <button type="button" onclick="excluirCandidatura(${v.id})" class="text-xs text-red-700 hover:bg-red-50 px-2.5 py-1.5 rounded-lg transition cursor-pointer">Excluir</button>
          </div>
        </div>
      `).join('');
    }
  </script>
</body>
</html>
