<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DigitalSênior - Guia Prático de Segurança Digital para Pessoas Idosas</title>
  
  <style>
    /* ==========================================================================
       1. VARIÁVEIS CSS E CONFIGURAÇÕES GERAIS (Paleta Azul Marinho & Turquesa)
       ========================================================================== */
    :root {
      --cor-primaria: #0b2545;          /* Azul marinho escuro legível */
      --cor-secundaria: #134074;        /* Azul marinho médio */
      --cor-fundo: #f8f9fa;             /* Fundo suave para os olhos */
      --cor-card: #ffffff;              /* Fundo de cartões */
      --cor-texto: #1a1a1a;             /* Texto escuro de alto contraste */
      --cor-destaque: #d84315;          /* Laranja de destaque */
      --cor-sucesso: #2e7d32;           /* Verde de confirmação */
      --cor-alerta: #00838f;            /* Azul turquesa */
      --cor-borda: #cccccc;            /* Borda clara */
      --fonte-principal: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      --tamanho-base-fonte: 21px;       /* Fonte base expandida para idosos */
      --linha-altura: 1.65;
    }

    /* MODO ALTO CONTRASTE (Ativado via JS) */
    body.alto-contraste {
      --cor-primaria: #ffff00;          /* Amarelo vibrante */
      --cor-secundaria: #ffffff;        /* Branco */
      --cor-fundo: #000000;             /* Fundo Preto total */
      --cor-card: #121212;              /* Card quase preto */
      --cor-texto: #ffffff;             /* Texto branco */
      --cor-destaque: #ffea00;          /* Amarelo ouro */
      --cor-sucesso: #00ff00;           /* Verde néon */
      --cor-alerta: #00ffff;            /* Turquesa claro em alto contraste */
      --cor-borda: #ffffff;            /* Borda branca */
    }

    /* ==========================================================================
       2. RESET E ESTILOS BÁSICOS
       ========================================================================== */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      font-size: var(--tamanho-base-fonte);
    }

    body {
      font-family: var(--fonte-principal);
      background-color: var(--cor-fundo);
      color: var(--cor-texto);
      line-height: var(--linha-altura);
      transition: background-color 0.3s, color 0.3s;
    }

    /* Elementos de foco acessíveis */
    a:focus, button:focus, input:focus {
      outline: 4px solid var(--cor-destaque);
      outline-offset: 2px;
    }

    /* ==========================================================================
       3. BARRA DE ACESSIBILIDADE FIXA
       ========================================================================== */
    .barra-acessibilidade {
      background-color: #111e2e;
      color: #ffffff;
      padding: 14px 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      font-size: 1.2rem;
    }

    .botoes-acessibilidade {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .btn-acessibilidade {
      background-color: #1f3552;
      color: #ffffff;
      border: 2px solid #ffffff;
      padding: 10px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      font-size: 1.25rem;
      min-height: 52px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .btn-acessibilidade:hover {
      background-color: #314e75;
    }

    /* ESTILO PARA BOTÃO QUANDO A LEITURA EM VOZ ALTA ESTIVER ATIVA */
    .btn-acessibilidade.lendo {
      background-color: var(--cor-destaque);
      border-color: #ffffff;
      animation: pulso-leitura 1.5s infinite;
    }

    @keyframes pulso-leitura {
      0% { opacity: 1; }
      50% { opacity: 0.75; }
      100% { opacity: 1; }
    }

    /* ==========================================================================
       4. CABEÇALHO E NAVEGAÇÃO
       ========================================================================== */
    header {
      background-color: var(--cor-primaria);
      color: #ffffff;
      padding: 18px 5%;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }

    body.alto-contraste header {
      border-bottom: 2px solid var(--cor-borda);
    }

    .container-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 1200px;
      margin: 0 auto;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 2rem;
      font-weight: bold;
      text-decoration: none;
      color: inherit;
    }

    .logo-icone {
      font-size: 3rem;
    }

    .menu-navegacao ul {
      display: flex;
      list-style: none;
      gap: 15px;
    }

    .menu-navegacao a {
      color: #ffffff;
      text-decoration: none;
      font-weight: 600;
      font-size: 1.25rem;
      padding: 10px 16px;
      border-radius: 8px;
      transition: background-color 0.2s;
    }

    body.alto-contraste .menu-navegacao a {
      color: var(--cor-primaria);
    }

    .menu-navegacao a:hover {
      background-color: rgba(255, 255, 255, 0.2);
      text-decoration: underline;
    }

    .botao-menu-mobile {
      display: none;
      background: none;
      border: 2px solid #ffffff;
      color: #ffffff;
      font-size: 1.6rem;
      padding: 10px 18px;
      border-radius: 8px;
      cursor: pointer;
    }

    body.alto-contraste .botao-menu-mobile {
      color: var(--cor-primaria);
      border-color: var(--cor-primaria);
    }

    /* ==========================================================================
       5. BANNER PRINCIPAL (HERO)
       ========================================================================== */
    .hero {
      background: linear-gradient(135deg, var(--cor-primaria), var(--cor-secundaria));
      color: #ffffff;
      padding: 60px 5%;
      text-align: center;
    }

    body.alto-contraste .hero {
      background: #000000;
      border-bottom: 2px solid var(--cor-borda);
    }

    .hero-conteudo {
      max-width: 900px;
      margin: 0 auto;
    }

    .hero h1 {
      font-size: 2.8rem;
      margin-bottom: 20px;
      line-height: 1.3;
    }

    body.alto-contraste .hero h1 {
      color: var(--cor-primaria);
    }

    .hero p {
      font-size: 1.5rem;
      margin-bottom: 35px;
    }

    .hero-ilustracao {
      font-size: 5.5rem;
      margin-bottom: 20px;
      display: block;
    }

    .btn-acao {
      display: inline-block;
      background-color: var(--cor-destaque);
      color: #ffffff;
      padding: 20px 40px;
      font-size: 1.5rem;
      font-weight: bold;
      text-decoration: none;
      border-radius: 50px;
      border: 3px solid #ffffff;
      box-shadow: 0 6px 14px rgba(0,0,0,0.35);
      transition: transform 0.2s, background-color 0.2s;
      cursor: pointer;
    }

    body.alto-contraste .btn-acao {
      background-color: var(--cor-primaria);
      color: #000000;
      border-color: #ffffff;
    }

    .btn-acao:hover {
      transform: scale(1.06);
      filter: brightness(1.1);
    }

    /* ==========================================================================
       6. SEÇÕES DE CONTEÚDO E CARDS
       ========================================================================== */
    section {
      padding: 50px 5%;
      max-width: 1200px;
      margin: 0 auto;
    }

    .titulo-secao {
      font-size: 2.3rem;
      color: var(--cor-primaria);
      margin-bottom: 25px;
      text-align: center;
      position: relative;
      padding-bottom: 10px;
    }

    .titulo-secao::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 80px;
      height: 4px;
      background-color: var(--cor-destaque);
      border-radius: 2px;
    }

    .grid-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 25px;
      margin-top: 30px;
    }

    .card {
      background-color: var(--cor-card);
      border: 2px solid var(--cor-borda);
      border-radius: 12px;
      padding: 28px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
      transition: transform 0.2s, box-shadow 0.2s;
      display: flex;
      flex-direction: column;
    }

    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 8px 15px rgba(0,0,0,0.1);
    }

    .card-icone {
      font-size: 3.8rem;
      margin-bottom: 15px;
      color: var(--cor-primaria);
    }

    .card h3 {
      font-size: 1.65rem;
      margin-bottom: 15px;
      color: var(--cor-primaria);
    }

    .card p {
      font-size: 1.15rem;
      margin-bottom: 15px;
      flex-grow: 1;
    }

    /* TAG DE ALERTA EM AZUL TURQUESA */
    .tag-alerta {
      background-color: rgba(0, 131, 143, 0.12);
      color: var(--cor-alerta);
      padding: 8px 14px;
      border-radius: 6px;
      font-weight: bold;
      font-size: 1.15rem;
      display: inline-block;
      margin-bottom: 12px;
      border: 1px solid var(--cor-alerta);
    }

    body.alto-contraste .tag-alerta {
      background-color: #000;
      color: var(--cor-alerta);
    }

    /* Caixa informativa especial */
    .caixa-destaque {
      background-color: #e8f1f5;
      border-left: 6px solid var(--cor-primaria);
      padding: 22px;
      border-radius: 8px;
      margin: 25px 0;
      font-size: 1.3rem;
    }

    body.alto-contraste .caixa-destaque {
      background-color: #121212;
      border-left-color: var(--cor-primaria);
      border: 1px solid var(--cor-borda);
    }

    /* ==========================================================================
       7. TESTADOR DE SENHAS INTERATIVO
       ========================================================================== */
    .simulador-senha {
      background-color: var(--cor-card);
      border: 2px solid var(--cor-borda);
      padding: 30px;
      border-radius: 12px;
      margin-top: 30px;
    }

    .campo-grupo {
      margin-bottom: 15px;
    }

    .campo-grupo label {
      display: block;
      font-weight: bold;
      margin-bottom: 8px;
      font-size: 1.25rem;
    }

    .campo-entrada {
      width: 100%;
      padding: 16px;
      font-size: 1.25rem;
      border: 2px solid var(--cor-borda);
      border-radius: 8px;
      background-color: var(--cor-fundo);
      color: var(--cor-texto);
    }

    .indicador-forca {
      height: 14px;
      width: 100%;
      background-color: #e0e0e0;
      border-radius: 7px;
      margin-top: 10px;
      overflow: hidden;
    }

    .barra-forca {
      height: 100%;
      width: 0%;
      transition: width 0.4s, background-color 0.4s;
    }

    .texto-feedback {
      font-weight: bold;
      margin-top: 12px;
      font-size: 1.15rem;
    }

    /* ==========================================================================
       8. ACORDEÃO (PERGUNTAS FREQUENTES - FAQ)
       ========================================================================== */
    .faq-item {
      background-color: var(--cor-card);
      border: 2px solid var(--cor-borda);
      border-radius: 8px;
      margin-bottom: 15px;
      overflow: hidden;
    }

    .faq-botao {
      width: 100%;
      background: none;
      border: none;
      padding: 24px;
      text-align: left;
      font-size: 1.45rem;
      font-weight: bold;
      color: var(--cor-texto);
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .faq-botao:hover {
      background-color: rgba(0,0,0,0.03);
    }

    .faq-icone-status {
      font-size: 2rem;
      font-weight: bold;
      transition: transform 0.3s;
    }

    .faq-resposta {
      padding: 0 22px;
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease-out, padding 0.3s ease;
      background-color: var(--cor-fundo);
    }

    .faq-item.ativo .faq-resposta {
      padding: 22px;
      max-height: 500px;
      border-top: 1px solid var(--cor-borda);
    }

    .faq-item.ativo .faq-icone-status {
      transform: rotate(45deg);
    }

    /* ==========================================================================
       9. RODAPÉ E RECURSOS FINAIS
       ========================================================================== */
    footer {
      background-color: var(--cor-primaria);
      color: #ffffff;
      padding: 40px 5% 20px 5%;
      margin-top: 50px;
    }

    body.alto-contraste footer {
      background-color: #000000;
      border-top: 2px solid var(--cor-borda);
      color: var(--cor-texto);
    }

    .container-rodape {
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
      margin-bottom: 30px;
    }

    .coluna-rodape {
      font-size: 1.15rem;
    }

    .coluna-rodape h4 {
      font-size: 1.45rem;
      margin-bottom: 15px;
      color: #ffffff;
    }

    body.alto-contraste .coluna-rodape h4 {
      color: var(--cor-primaria);
    }

    .coluna-rodape ul {
      list-style: none;
    }

    .coluna-rodape li {
      margin-bottom: 10px;
    }

    .coluna-rodape a {
      color: #e0e0e0;
      text-decoration: none;
    }

    body.alto-contraste .coluna-rodape a {
      color: var(--cor-texto);
    }

    .coluna-rodape a:hover {
      text-decoration: underline;
    }

    .direitos-autorais {
      text-align: center;
      padding-top: 20px;
      border-top: 1px solid rgba(255,255,255,0.2);
      font-size: 1.1rem;
    }

    /* Botão Voltar ao Topo Ampliado */
    .btn-topo {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background-color: var(--cor-destaque);
      color: #ffffff;
      border: 3px solid #ffffff;
      width: 62px;
      height: 62px;
      border-radius: 50%;
      font-size: 1.8rem;
      cursor: pointer;
      display: none;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0,0,0,0.35);
      z-index: 999;
    }

    body.alto-contraste .btn-topo {
      background-color: var(--cor-primaria);
      color: #000;
    }

    /* ==========================================================================
       10. RESPONSIVIDADE (TABLETS E SMARTPHONES)
       ========================================================================== */
    @media (max-width: 768px) {
      .botao-menu-mobile {
        display: block;
      }

      .menu-navegacao {
        display: none;
        width: 100%;
        margin-top: 15px;
      }

      .menu-navegacao.ativo {
        display: block;
      }

      .menu-navegacao ul {
        flex-direction: column;
        gap: 10px;
      }

      .container-header {
        flex-wrap: wrap;
      }

      .hero h1 {
        font-size: 1.8rem;
      }

      .hero p {
        font-size: 1.1rem;
      }

      .btn-acao {
        width: 100%;
        padding: 16px 10px;
      }
    }
  </style>
</head>
<body>

  <!-- BARRA DE FERRAMENTAS DE ACESSIBILIDADE FIXA NO TOPO -->
  <div class="barra-acessibilidade" aria-label="Ferramentas de Acessibilidade">
    <span>Acessibilidade do Site:</span>
    <div class="botoes-acessibilidade">
      <button id="btn-aumentar-fonte" class="btn-acessibilidade" title="Aumentar tamanho do texto">A+</button>
      <button id="btn-diminuir-fonte" class="btn-acessibilidade" title="Diminuir tamanho do texto">A-</button>
      <button id="btn-alto-contraste" class="btn-acessibilidade" title="Alternar para Alto Contraste">Alto Contraste 🌓</button>
      <button id="btn-ler-voz" class="btn-acessibilidade" title="Ouvir o conteúdo em voz alta">🔊 Ouvir Página</button>
    </div>
  </div>

  <!-- CABEÇALHO COM LOGO E MENU -->
  <header>
    <div class="container-header">
      <a href="#inicio" class="logo" aria-label="Página inicial do DigitalSênior">
        <span class="logo-icone" aria-hidden="true">🛡️</span>
        <span>DigitalSênior</span>
      </a>

      <button id="btn-menu-mobile" class="botao-menu-mobile" aria-label="Abrir menu de navegação" aria-expanded="false">
        ☰ Menu
      </button>

      <nav id="menu-principal" class="menu-navegacao" aria-label="Navegação Principal">
        <ul>
          <li><a href="#importancia">Inclusão</a></li>
          <li><a href="#dicas">Dicas Rápidas</a></li>
          <li><a href="#golpes">Golpes Comuns</a></li>
          <li><a href="#praticas">Boas Práticas</a></li>
          <li><a href="#direitos">Seus Direitos</a></li>
          <li><a href="#faq">Dúvidas (FAQ)</a></li>
          <li><a href="#contato">Ajuda</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="conteudo-principal">

    <!-- BANNER PRINCIPAL (HERO) -->
    <section id="inicio" class="hero" aria-labelledby="titulo-principal">
      <div class="hero-conteudo">
        <span class="hero-ilustracao" role="img" aria-label="Desenho de um computador com um escudo de proteção">💻🛡️</span>
        <h1 id="titulo-principal">Navegue na Internet com Segurança e Tranquilidade</h1>
        <p>Aprenda a proteger seus dados, identificar golpes virtuais e usar o celular ou computador sem medo no seu dia a dia.</p>
        <a href="#golpes" class="btn-acao">Aprender a se Proteger Agora</a>
      </div>
    </section>

    <!-- SEÇÃO 1: IMPORTÂNCIA DA INCLUSÃO DIGITAL -->
    <section id="importancia" aria-labelledby="titulo-importancia">
      <h2 id="titulo-importancia" class="titulo-secao">Por que a Inclusão Digital é Importante?</h2>
      
      <p style="text-align: center; max-width: 800px; margin: 0 auto 30px auto;">
        A tecnologia aproxima famílias, facilita pagamentos e traz entretenimento. Aprender a usá-la com segurança devolve a autonomia e a independência que você merece.
      </p>

      <div class="grid-cards">
        <article class="card">
          <div class="card-icone" aria-hidden="true">👨‍👩‍👧‍👦</div>
          <h3>Conexão Familiar</h3>
          <p>Faça chamadas de vídeo e converse com filhos, netos e amigos que moram longe a qualquer hora do dia.</p>
        </article>

        <article class="card">
          <div class="card-icone" aria-hidden="true">🏦</div>
          <h3>Facilidade no Dia a Dia</h3>
          <p>Pague contas, consulte extratos bancários e faça compras sem precisar pegar filas ou sair de casa.</p>
        </article>

        <article class="card">
          <div class="card-icone" aria-hidden="true">🧠</div>
          <h3>Autonomia e Aprendizado</h3>
          <p>Leia notícias, assista a vídeos, faça cursos online e descubra novos hobbies com total liberdade.</p>
        </article>
      </div>
    </section>

    <!-- SEÇÃO 2: DICAS PRÁTICAS RÁPIDAS -->
    <section id="dicas" aria-labelledby="titulo-dicas">
      <h2 id="titulo-dicas" class="titulo-secao">Regras de Ouro da Segurança Digital</h2>

      <div class="caixa-destaque">
        <strong>💡 Lembre-se sempre:</strong> Na internet, se uma proposta parecer vantajosa demais ou urgente demais, pare, respire e desconfie!
      </div>

      <div class="grid-cards">
        <article class="card">
          <div class="card-icone" aria-hidden="true">🤫</div>
          <h3>Nunca Compartilhe Senhas</h3>
          <p>Nem mesmo com conhecidos, funcionários de banco ou atendentes. Sua senha é pessoal e secreta.</p>
        </article>

        <article class="card">
          <div class="card-icone" aria-hidden="true">✋</div>
          <h3>Cuidado com Links Estranhos</h3>
          <p>Não clique em links enviados por mensagens de texto de números desconhecidos ou e-mails suspeitos.</p>
        </article>

        <article class="card">
          <div class="card-icone" aria-hidden="true">📞</div>
          <h3>Confirme por Outro Meio</h3>
          <p>Se algum parente pedir dinheiro pelo WhatsApp com um número novo, ligue no número antigo para confirmar.</p>
        </article>
      </div>
    </section>

    <!-- SEÇÃO 3: GOLPES VIRTUAIS MAIS COMUNS -->
    <section id="golpes" aria-labelledby="titulo-golpes">
      <h2 id="titulo-golpes" class="titulo-secao">Principais Golpes e Como Evitá-los</h2>

      <div class="grid-cards">
        
        <!-- Golpe WhatsApp -->
        <article class="card">
          <span class="tag-alerta">Muito Comum</span>
          <div class="card-icone" aria-hidden="true">💬</div>
          <h3>Golpe do Falso Parente</h3>
          <p><strong>Como funciona:</strong> Um criminoso usa uma foto do seu familiar com um número de telefone novo, dizendo que mudou de número e precisa de dinheiro urgente.</p>
          <p><strong>Como evitar:</strong> Nunca envie dinheiro imediatamente. Ligue para o número tradicional da pessoa para confirmar a história.</p>
        </article>

        <!-- Phishing -->
        <article class="card">
          <span class="tag-alerta">Fique Atento</span>
          <div class="card-icone" aria-hidden="true">🎣</div>
          <h3>Mensagens Falsas (Phishing)</h3>
          <p><strong>Como funciona:</strong> E-mails ou SMS fingindo ser da entrega dos Correios, do banco ou da Receita Federal com links para "regularizar seus dados".</p>
          <p><strong>Como evitar:</strong> Não clique nos links. Acesse o site oficial da empresa digitando o endereço diretamente no seu navegador.</p>
        </article>

        <!-- Ligação do Falso Gerente -->
        <article class="card">
          <span class="tag-alerta">Perigoso</span>
          <div class="card-icone" aria-hidden="true">📞</div>
          <h3>Falsa Central Telefônica</h3>
          <p><strong>Como funciona:</strong> Ligam dizendo ser do seu banco, informando uma compra suspeita e pedindo para você confirmar senhas ou fazer uma transferência.</p>
          <p><strong>Como evitar:</strong> Desligue o telefone na hora. O banco nunca liga solicitando senhas ou transferências para "cancelar" pagamentos.</p>
        </article>

        <!-- Golpe da Maquininha -->
        <article class="card">
          <span class="tag-alerta">Atenção Presencial</span>
          <div class="card-icone" aria-hidden="true">💳</div>
          <h3>Fraude na Maquininha de Cartão</h3>
          <p><strong>Como funciona:</strong> Visores quebrados que escondem o valor real da compra ou entregadores que trocam seu cartão por outro idêntico.</p>
          <p><strong>Como evitar:</strong> Verifique o valor no visor antes de digitar a senha e sempre confira se o cartão devolvido é realmente o seu.</p>
        </article>

      </div>
    </section>

    <!-- SEÇÃO 4: USO SEGURO E SIMULADOR DE SENHA -->
    <section id="praticas" aria-labelledby="titulo-praticas">
      <h2 id="titulo-praticas" class="titulo-secao">Práticas para o Dia a Dia</h2>

      <div class="grid-cards">
        <article class="card">
          <h3>🔐 Criando Senhas Fortes</h3>
          <p>Evite usar datas de aniversário, nomes de netos ou sequências como "123456". Misture letras maiúsculas, minúsculas, números e símbolos (como @, #, $).</p>
        </article>

        <article class="card">
          <h3>📲 Autenticação em Duas Etapas</h3>
          <p>É uma camada extra de segurança para o seu WhatsApp e e-mail. Além da senha, você digita um código enviado ao seu celular para autorizar o acesso.</p>
        </article>

        <article class="card">
          <h3>📶 Cuidados com Wi-Fi Público</h3>
          <p>Evite acessar o aplicativo do seu banco conectado em redes de Wi-Fi abertas de praças, restaurantes ou shoppings.</p>
        </article>
      </div>

      <!-- SIMULADOR INTERATIVO DE SENHAS -->
      <div class="simulador-senha" aria-labelledby="titulo-simulador">
        <h3 id="titulo-simulador" style="margin-bottom: 15px; color: var(--cor-primaria);">
          🧪 Teste de Força de Senha (Simulador Educativo)
        </h3>
        <p style="margin-bottom: 15px;">Digite uma senha abaixo para ver se ela é considerada fraca ou forte. <em>(Não utilize sua senha real neste teste)</em>.</p>

        <div class="campo-grupo">
          <label for="entrada-senha">Digite uma senha de teste:</label>
          <input type="text" id="entrada-senha" class="campo-entrada" placeholder="Ex: Batata123#..." autocomplete="off">
        </div>

        <div class="indicador-forca" aria-hidden="true">
          <div id="barra-forca" class="barra-forca"></div>
        </div>

        <div id="texto-feedback" class="texto-feedback" aria-live="polite">
          Digite uma senha para analisar.
        </div>
      </div>
    </section>

    <!-- SEÇÃO 5: DIREITOS DIGITAIS E PRIVACIDADE -->
    <section id="direitos" aria-labelledby="titulo-direitos">
      <h2 id="titulo-direitos" class="titulo-secao">Seus Direitos na Internet</h2>

      <div class="caixa-destaque">
        <p><strong>Você tem direito à privacidade!</strong> Leis brasileiras como o Estatuto da Pessoa Idosa e a LGPD (Lei Geral de Proteção de Dados) garantem a proteção das suas informações pessoais.</p>
      </div>

      <div class="grid-cards">
        <article class="card">
          <h3>📜 LGPD (Proteção de Dados)</h3>
          <p>Nenhuma empresa ou farmácia pode obrigar você a fornecer seu CPF sem explicar claramente para que ele será utilizado.</p>
        </article>

        <article class="card">
          <h3>⚖️ Estatuto do Idoso</h3>
          <p>Garante prioridade e atendimento facilitado no combate a fraudes financeiras e operações bancárias indesejadas impostas a idosos.</p>
        </article>

        <article class="card">
          <h3>🚫 Cancelamento de Serviços</h3>
          <p>Você tem o direito de cancelar contratantes de serviços efetuados por telefone ou internet sem sair de casa dentro dos prazos legais.</p>
        </article>
      </div>
    </section>

    <!-- SEÇÃO 6: PERGUNTAS FREQUENTES (FAQ) - FORMATO ACORDEÃO -->
    <section id="faq" aria-labelledby="titulo-faq">
      <h2 id="titulo-faq" class="titulo-secao">Perguntas Frequentes (FAQ)</h2>

      <div class="lista-faq">

        <!-- Item 1 -->
        <div class="faq-item">
          <button class="faq-botao" aria-expanded="false" aria-controls="faq-res-1">
            <span>O que fazer se eu cair em um golpe financeiro?</span>
            <span class="faq-icone-status" aria-hidden="true">+</span>
          </button>
          <div id="faq-res-1" class="faq-resposta">
            <p>1. Entre em contato imediatamente com seu banco pelo número do verso do seu cartão para bloquear a conta ou transação.</p>
            <p>2. Registre um Boletim de Ocorrência (BO) na delegacia mais próxima ou pela internet no site da Polícia Civil do seu Estado.</p>
          </div>
        </div>

        <!-- Item 2 -->
        <div class="faq-item">
          <button class="faq-botao" aria-expanded="false" aria-controls="faq-res-2">
            <span>Como sei se um e-mail é seguro de abrir?</span>
            <span class="faq-icone-status" aria-hidden="true">+</span>
          </button>
          <div id="faq-res-2" class="faq-resposta">
            <p>Verifique o endereço exato do remetente (quem enviou). Bancos e empresas sérias usam e-mails oficiais (exemplo: @banco.com.br) e nunca endereços genéricos (como @gmail.com ou combinações estranhas de letras).</p>
          </div>
        </div>

        <!-- Item 3 -->
        <div class="faq-item">
          <button class="faq-botao" aria-expanded="false" aria-controls="faq-res-3">
            <span>Anotar senhas num caderno em casa é seguro?</span>
            <span class="faq-icone-status" aria-hidden="true">+</span>
          </button>
          <div id="faq-res-3" class="faq-resposta">
            <p>Sim! Para o público idoso, guardar um caderno físico com senhas em um local seguro na sua casa é muito mais seguro do que salvar senhas no celular ou usar a mesma senha fraca em tudo.</p>
          </div>
        </div>

        <!-- Item 4 -->
        <div class="faq-item">
          <button class="faq-botao" aria-expanded="false" aria-controls="faq-res-4">
            <span>Posso usar o aplicativo do banco em redes de Wi-Fi de lugares públicos?</span>
            <span class="faq-icone-status" aria-hidden="true">+</span>
          </button>
          <div id="faq-res-4" class="faq-resposta">
            <p>Evite. Dê preferência para usar o aplicativo do seu banco quando estiver usando o seu 4G/5G do celular ou a rede Wi-Fi protegida da sua própria residência.</p>
          </div>
        </div>

      </div>
    </section>

    <!-- SEÇÃO 7: CONTATOS E CANAIS DE AJUDA -->
    <section id="contato" aria-labelledby="titulo-contato">
      <h2 id="titulo-contato" class="titulo-secao">Canais Oficiais de Ajuda</h2>

      <div class="grid-cards">
        <article class="card" style="text-align: center;">
          <div class="card-icone" aria-hidden="true">🚓</div>
          <h3>Polícia Militar</h3>
          <p>Para emergências imediatas ou situações de ameaça.</p>
          <strong style="font-size: 1.5rem; color: var(--cor-primaria);">Ligue 190</strong>
        </article>

        <article class="card" style="text-align: center;">
          <div class="card-icone" aria-hidden="true">📞</div>
          <h3>Disque Direitos Humanos</h3>
          <p>Para denúncias de violência financeira e violação de direitos do idoso.</p>
          <strong style="font-size: 1.5rem; color: var(--cor-primaria);">Ligue 100</strong>
        </article>

        <article class="card" style="text-align: center;">
          <div class="card-icone" aria-hidden="true">⚖️</div>
          <h3>Procon</h3>
          <p>Para reclamações sobre cobranças indevidas ou golpes de consumo.</p>
          <strong style="font-size: 1.5rem; color: var(--cor-primaria);">Ligue 151</strong>
        </article>
      </div>
    </section>

  </main>

  <!-- RODAPÉ -->
  <footer>
    <div class="container-rodape">
      <div class="coluna-rodape">
        <h4>DigitalSênior</h4>
        <p>Projeto educativo focado em promover a inclusão digital, a privacidade e a segurança cibernética para idosos.</p>
      </div>

      <div class="coluna-rodape">
        <h4>Navegação Rápida</h4>
        <ul>
          <li><a href="#inicio">Início</a></li>
          <li><a href="#golpes">Golpes Comuns</a></li>
          <li><a href="#praticas">Como se Proteger</a></li>
          <li><a href="#faq">Perguntas Frequentes</a></li>
        </ul>
      </div>

      <div class="coluna-rodape">
        <h4>Dica Importante</h4>
        <p>Sempre compartilhe o conhecimento deste site com seus amigos e familiares. A informação é a melhor proteção contra golpes!</p>
      </div>
    </div>

    <div class="direitos-autorais">
      <p>&copy; 2026 DigitalSênior - Desenvolvido para fins educacionais e de inclusão digital.</p>
    </div>
  </footer>

  <!-- BOTÃO VOLTAR AO TOPO DA PÁGINA -->
  <button id="btn-topo" class="btn-topo" aria-label="Voltar para o topo da página" title="Voltar ao Topo">
    ↑
  </button>

  <!-- ==========================================================================
     LÓGICA DE PROGRAMAÇÃO (JAVASCRIPT VANILLA)
     ========================================================================== -->
  <script>
    /* Espera o documento ser carregado para iniciar os scripts com segurança */
    document.addEventListener('DOMContentLoaded', function() {

      /* ----------------------------------------------------------------------
         1. CONTROLE DE TAMANHO DA FONTE (ACESSIBILIDADE)
         ---------------------------------------------------------------------- */
      const btnAumentarFonte = document.getElementById('btn-aumentar-fonte');
      const btnDiminuirFonte = document.getElementById('btn-diminuir-fonte');
      let tamanhoFonteAtual = 21; // Tamanho base inicial expandido em PX

      btnAumentarFonte.addEventListener('click', function() {
        if (tamanhoFonteAtual < 30) { // Permite ampliação ainda maior
          tamanhoFonteAtual += 2;
          document.documentElement.style.fontSize = tamanhoFonteAtual + 'px';
        }
      });

      btnDiminuirFonte.addEventListener('click', function() {
        if (tamanhoFonteAtual > 16) { // Limite mínimo
          tamanhoFonteAtual -= 2;
          document.documentElement.style.fontSize = tamanhoFonteAtual + 'px';
        }
      });

      /* ----------------------------------------------------------------------
         2. MODO ALTO CONTRASTE (ACESSIBILIDADE)
         ---------------------------------------------------------------------- */
      const btnAltoContraste = document.getElementById('btn-alto-contraste');

      btnAltoContraste.addEventListener('click', function() {
        document.body.classList.toggle('alto-contraste');
      });

      /* ----------------------------------------------------------------------
         3. MENU RESPONSIVO MOBILE
         ---------------------------------------------------------------------- */
      const btnMenuMobile = document.getElementById('btn-menu-mobile');
      const menuPrincipal = document.getElementById('menu-principal');

      btnMenuMobile.addEventListener('click', function() {
        const estaAberto = menuPrincipal.classList.contains('ativo');
        
        menuPrincipal.classList.toggle('ativo');
        btnMenuMobile.setAttribute('aria-expanded', !estaAberto);
        
        if (!estaAberto) {
          btnMenuMobile.innerHTML = '✕ Fechar';
        } else {
          btnMenuMobile.innerHTML = '☰ Menu';
        }
      });

      // Fechar menu mobile ao clicar em algum link
      const linksMenu = menuPrincipal.querySelectorAll('a');
      linksMenu.forEach(function(link) {
        link.addEventListener('click', function() {
          menuPrincipal.classList.remove('ativo');
          btnMenuMobile.innerHTML = '☰ Menu';
          btnMenuMobile.setAttribute('aria-expanded', 'false');
        });
      });

      /* ----------------------------------------------------------------------
         4. ACORDEÃO DE FAQ (ABRIR E FECHAR RESPOSTAS)
         ---------------------------------------------------------------------- */
      const botoesFaq = document.querySelectorAll('.faq-botao');

      botoesFaq.forEach(function(botao) {
        botao.addEventListener('click', function() {
          const faqItem = this.parentElement;
          const estaAtivo = faqItem.classList.contains('ativo');

          // Opcional: Fechar todos os outros itens para manter limpo
          document.querySelectorAll('.faq-item').forEach(function(item) {
            item.classList.remove('ativo');
            item.querySelector('.faq-botao').setAttribute('aria-expanded', 'false');
          });

          // Se não estava ativo, ativa o clicado
          if (!estaAtivo) {
            faqItem.classList.add('ativo');
            this.setAttribute('aria-expanded', 'true');
          }
        });
      });

      /* ----------------------------------------------------------------------
         5. TESTADOR DE FORÇA DE SENHA (EDUCATIVO)
         ---------------------------------------------------------------------- */
      const entradaSenha = document.getElementById('entrada-senha');
      const barraForca = document.getElementById('barra-forca');
      const textoFeedback = document.getElementById('texto-feedback');

      entradaSenha.addEventListener('input', function() {
        const valorSenha = entradaSenha.value;
        const pontuacao = calcularForcaSenha(valorSenha);

        if (valorSenha.length === 0) {
          barraForca.style.width = '0%';
          barraForca.style.backgroundColor = '#e0e0e0';
          textoFeedback.textContent = 'Digite uma senha para analisar.';
          textoFeedback.style.color = 'inherit';
          return;
        }

        if (pontuacao < 2) {
          barraForca.style.width = '33%';
          barraForca.style.backgroundColor = 'var(--cor-alerta)';
          textoFeedback.textContent = '⚠️ Senha Fraca! Fácil de ser descoberta por golpistas.';
          textoFeedback.style.color = 'var(--cor-alerta)';
        } else if (pontuacao === 2 || pontuacao === 3) {
          barraForca.style.width = '66%';
          barraForca.style.backgroundColor = '#f57c00'; // Laranja
          textoFeedback.textContent = '🟡 Senha Média! Adicione símbolos e mais letras para melhorar.';
          textoFeedback.style.color = '#f57c00';
        } else {
          barraForca.style.width = '100%';
          barraForca.style.backgroundColor = 'var(--cor-sucesso)';
          textoFeedback.textContent = '✅ Senha Forte! Excelente combinação de caracteres.';
          textoFeedback.style.color = 'var(--cor-sucesso)';
        }
      });

      function calcularForcaSenha(senha) {
        let pontos = 0;
        if (senha.length >= 8) pontos++;
        if (/[A-Z]/.test(senha) && /[a-z]/.test(senha)) pontos++;
        if (/[0-9]/.test(senha)) pontos++;
        if (/[^A-Za-z0-9]/.test(senha)) pontos++;
        return pontos;
      }

      /* ----------------------------------------------------------------------
         6. BOTÃO VOLTAR AO TOPO
         ---------------------------------------------------------------------- */
      const btnTopo = document.getElementById('btn-topo');

      window.addEventListener('scroll', function() {
        if (window.scrollY > 400) {
          btnTopo.style.display = 'flex';
        } else {
          btnTopo.style.display = 'none';
        }
      });

      btnTopo.addEventListener('click', function() {
        window.scrollTo({
          top: 0,
          behavior: 'smooth'
        });
      });

      /* ----------------------------------------------------------------------
         7. LEITURA EM VOZ ALTA (SPEECH SYNTHESIS API)
         ---------------------------------------------------------------------- */
      const btnLerVoz = document.getElementById('btn-ler-voz');

      if ('speechSynthesis' in window) {
        btnLerVoz.addEventListener('click', function() {
          // Se já estiver lendo, para a reprodução
          if (window.speechSynthesis.speaking) {
            window.speechSynthesis.cancel();
            resetarBotaoVoz();
            return;
          }

          // Se o usuário selecionou um trecho específico de texto, lê apenas a seleção.
          // Caso contrário, lê o conteúdo principal da página.
          let textoParaLer = window.getSelection().toString().trim();
          if (!textoParaLer) {
            const conteudoPrincipal = document.getElementById('conteudo-principal');
            textoParaLer = conteudoPrincipal ? conteudoPrincipal.innerText : document.body.innerText;
          }

          if (textoParaLer) {
            const mensagem = new SpeechSynthesisUtterance(textoParaLer);
            mensagem.lang = 'pt-BR';
            mensagem.rate = 0.9; // Velocidade de fala ajustada para melhor legibilidade auditiva de idosos

            mensagem.onend = function() {
              resetarBotaoVoz();
            };

            mensagem.onerror = function() {
              resetarBotaoVoz();
            };

            window.speechSynthesis.speak(mensagem);
            btnLerVoz.innerHTML = '⏹️ Parar Leitura';
            btnLerVoz.classList.add('lendo');
          }
        });
      } else {
        // Fallback para navegadores antigos sem suporte
        btnLerVoz.title = 'Seu navegador não suporta leitura por voz';
        btnLerVoz.style.opacity = '0.5';
      }

      function resetarBotaoVoz() {
        btnLerVoz.innerHTML = '🔊 Ouvir Página';
        btnLerVoz.classList.remove('lendo');
      }

    });
  </script>
</body>
</html>
