# João Paulo Aparecido Santos

<img src="img/joao-paulo.jpg" alt="Foto de João Paulo Aparecido Santos" width="220">

Meu nome é João Paulo Aparecido Santos, tenho 19 anos e moro em São José dos Campos (SP). Meu interesse por tecnologia começou na adolescência, pela matemática, pela física, pela lógica e pelos algoritmos. Entre 2022 e 2024 fiz o curso Técnico em Informática no Colégio Técnico Opção, onde tive contato com desenvolvimento de software, redes, manutenção de computadores, PHP e Arduino. O TCC foi o CantinaOnline+, um sistema de pedidos online para a cantina da escola.

O técnico me mostrou que eu queria construir sistemas de verdade, do banco de dados ao deploy. Para me aprofundar em engenharia de software, banco de dados e metodologias ágeis, entrei em 2025 no curso de Análise e Desenvolvimento de Sistemas da FATEC São José dos Campos, com conclusão prevista para dezembro de 2027.

Profissionalmente, comecei em maio de 2025 como estagiário de TI na OnVale Contabilidade, onde desenvolvi sistemas internos e automações, como o OnTrigger (envio automático de mensagens no WhatsApp a partir de planilhas) e o CF Prático (controle de fluxo de caixa). Depois do estágio, continuei atendendo a empresa como desenvolvedor freelancer entre fevereiro e maio de 2026. Desde novembro de 2026 desenvolvo e mantenho o sistema de pedidos da lanchonete Amarelinho Lanches, que está em produção e é usado diariamente.

Também fui campeão da Maratona Interna de Programação da FATEC São José dos Campos.

O portfólio completo, com todos os projetos, está em **[jopaulo.yech.com.br](https://jopaulo.yech.com.br)**.

## Contatos

* [GitHub](https://github.com/jopaul0)
* [LinkedIn](https://www.linkedin.com/in/joaosantos02)
* [E-mail](mailto:jopaulo.as8@gmail.com)
* [Portfólio](https://jopaulo.yech.com.br)

## Meus Principais Conhecimentos

Gosto de entender como as coisas funcionam por dentro e não me limito a uma única camada: já trabalhei com front-end, back-end, banco de dados, infraestrutura e integrações com IA. Os temas que mais quero desenvolver na carreira são **inteligência artificial (LLMs, RAG e agentes), back-end, infraestrutura e automação**. Entre todos os meus conhecimentos, se destacam:

* TypeScript e JavaScript
* Python
* Java
* Node.js e Express
* React e Next.js
* Django, Django REST Framework, Flask e FastAPI
* SQL (PostgreSQL e MySQL) e Prisma ORM
* RAG, embeddings e pgvector com modelos locais (Ollama)
* Docker e Docker Compose
* Linux e Git
* Scrum

## Meus Projetos

### Projetos de API (Aprendizagem por Projeto Integrado)

Na FATEC, cada semestre tem um projeto integrador, chamado de API, desenvolvido em equipe com Scrum e com requisitos de uma empresa parceira. Todos os projetos abaixo foram desenvolvidos pela equipe DotTec.

| Semestre | Projeto | Empresa parceira | Papel | Solução |
| --- | --- | --- | --- | --- |
| [Primeiro Semestre (2025-1)](#primeiro-semestre-2025-1) | SAMA | FATEC (cliente interno) | Scrum Master | Envio de atestados médicos e avaliação de equipes ágeis |
| [Segundo Semestre (2025-2)](#segundo-semestre-2025-2) | PDI | Youtan | Desenvolvedor | Aplicação desktop para planos de desenvolvimento individual |
| [Terceiro Semestre (2026-1)](#terceiro-semestre-2026-1) | Real IT | DM Card | Product Owner | Inteligência de mercado com dados públicos e índice de oportunidade por região |
| [Quarto Semestre (2026-2)](#quarto-semestre-2026-2) | AI4PO | Pro4Tech | Desenvolvedor | Assistente com IA e RAG para Product Owners |

---

### Primeiro Semestre (2025-1)

**SAMA: Sistema de Atestados Médicos e Avaliações**

O projeto teve como empresa parceira a própria FATEC, como cliente interno. <!-- Completar: nome do professor responsável pelos requisitos. -->

O problema apresentado era a falta de um canal digital para os alunos enviarem atestados médicos à secretaria e acompanharem a análise, além da necessidade de avaliar o desempenho de equipes ágeis com mais transparência.

Como solução, minha equipe desenvolveu um sistema web em que o aluno se cadastra, envia o atestado em PDF e acompanha o status, enquanto a secretaria aprova ou recusa os documentos e acompanha um dashboard de afastamentos. O sistema também permite cadastrar equipes ágeis, avaliar os membros por critérios de desempenho e comparar os resultados em gráficos exportáveis.

[GIT](https://github.com/dottecteam/SAMA)

<details>
<summary>Detalhes</summary>

Entregas por sprint:

* **Sprint 1:** página inicial, envio e consulta de atestados, acesso da secretaria e FAQ.
* **Sprint 2:** cadastro de usuários, aprovação de atestados, dashboard de atestados e cadastro de equipes ágeis.
* **Sprint 3:** edição de equipes, avaliações, dashboard de avaliações e edição de perfil.

</details>

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Python - Linguagem do back-end;
* Flask - Framework do servidor web, com rotas e templates Jinja2 organizados no padrão MVC;
* cryptography - Criptografia dos dados sensíveis dos usuários;
* HTML, CSS e Bootstrap - Construção das telas e do layout responsivo;
* JavaScript, jQuery e AJAX - Interações dinâmicas no front-end, como atualizar tabelas sem recarregar a página;
* Chart.js - Gráficos dos dashboards de atestados e de avaliações;
* Render - Hospedagem da versão de demonstração.

#### Contribuições Pessoais

Nesse projeto atuei como **Scrum Master** e também como desenvolvedor, sendo o maior contribuidor em commits do repositório. Criei a estrutura inicial do projeto em Flask, os templates base das páginas e reorganizei o cadastro de usuários no padrão MVC.

Na parte de atestados, desenvolvi o formulário de envio com validação de CPF, a consulta de atestados por CPF, o login da secretaria, a verificação de e-mail no cadastro e a atualização da tabela por AJAX ao aprovar, recusar ou remover um atestado. Na parte de equipes ágeis, implementei o login de equipe, o envio por e-mail do ID da equipe ao Scrum Master, a restrição para adicionar apenas usuários cadastrados, o upload de imagem da equipe, a exclusão de avaliações, o dashboard com escolha de avaliação e a exportação do dashboard em PDF. Também criei o registro de operações (log) do sistema, corrigi problemas como divisão por zero no dashboard sem avaliações, publiquei o sistema no Render e mantive o README e o MVP de cada sprint.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Python - Faço/uso com autonomia;
* Flask - Faço/uso com autonomia;
* HTML, CSS e Bootstrap - Faço/uso com autonomia;
* JavaScript, jQuery e AJAX - Faço/uso com autonomia;
* Chart.js - Faço/uso com autonomia;
* Git e GitHub - Consigo ensinar.

#### Soft Skills

Como Scrum Master no primeiro semestre, precisei de **organização** e **liderança** antes mesmo de o time dominar a tecnologia. No início da primeira sprint criei a estrutura do projeto e os templates base, e depois reorganizei o cadastro no padrão MVC. Assim, cada integrante sabia onde colocar o seu código, e as funcionalidades de atestados e de equipes ágeis puderam ser desenvolvidas em paralelo.

Também precisei de **comprometimento com a entrega** na reta final da terceira sprint. Nos últimos dias apareceram erros que impediam a apresentação, como a divisão por zero no dashboard sem avaliações e o acesso ao painel com zero avaliações. Concentrei-me nesses bugs e na publicação do sistema no Render, para que a versão final estivesse estável na apresentação.

<!-- Revisar: se quiser, troque ou complemente com uma situação vivida na equipe. -->

---

### Segundo Semestre (2025-2)

**PDI: Planos de Desenvolvimento Individual**

O projeto teve como empresa parceira a [Youtan](https://youtan.com.br), empresa de tecnologia de São José dos Campos.

O problema apresentado era a dificuldade de RH e gestores em criar, organizar e acompanhar os Planos de Desenvolvimento Individual (PDIs) dos colaboradores, que ficavam dispersos e sem uma visão consolidada do progresso.

Como solução, minha equipe desenvolveu uma aplicação desktop em Java com MySQL que centraliza o cadastro de colaboradores, setores e metas dos PDIs, categorizadas por hard e soft skills. Ela tem perfis de acesso para RH e gerentes de setor, além de um dashboard com indicadores, notificações de prazos e anexos de documentos como certificados.

[GIT](https://github.com/dottecteam/PDI)

<details>
<summary>Detalhes</summary>

Entregas por sprint:

* **Sprint 1:** cadastro e gestão de colaboradores, metas e categorias.
* **Sprint 2:** setores, dashboard, gestão de contas de gerentes e login com acesso limitado por setor.
* **Sprint 3:** interface responsiva, exportação do dashboard para planilha, upload de documentos, lembretes e modelos de metas.

</details>

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Java - Linguagem utilizada em toda a aplicação;
* JavaFX e FXML - Construção das telas desktop;
* MySQL - Banco de dados relacional, acessado por classes DAO com o MySQL Connector;
* jBCrypt - Hash das senhas dos usuários;
* Apache POI - Exportação dos dados do dashboard para planilhas XLSX;
* AnimateFX - Animações da interface;
* Maven - Gerenciamento de dependências e build;
* Figma, Lucidchart e Notion - Protótipos, modelagem e organização do backlog.

#### Contribuições Pessoais

Nesse projeto atuei como **desenvolvedor**. Implementei a camada de acesso a dados dos colaboradores (CollaboratorDAO, com operações de CRUD) e a validação e o salvamento no controller de cadastro. Também participei da refatoração da arquitetura do projeto, reorganizando models, DAOs, controllers, ViewModels e Views.

Desenvolvi a tela de login com hash de senhas usando jBCrypt e, no dashboard, os widgets que podem ser arrastados e redimensionados, além da exportação dos dados para XLSX com Apache POI. Criei o sistema de notificações (tela, badge de não lidas e envio), os logs em JSON e o módulo de anexos das atividades, com model, DAO, upload, abertura e exclusão de arquivos. Na última sprint, trabalhei no gerenciamento de setores e usuários, na tela de perfil, na busca de colaboradores e nos ajustes do dashboard do RH.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Java - Faço/uso com autonomia;
* JavaFX - Faço/uso com autonomia;
* MySQL e SQL - Faço/uso com autonomia;
* Padrão DAO e MVVM - Faço/uso com autonomia;
* Apache POI - Faço/uso com ajuda;
* Maven - Faço/uso com ajuda.

#### Soft Skills

Usei **adaptabilidade** quando, no meio do semestre, o projeto passou por uma reestruturação da arquitetura. Parte do que eu já tinha feito na primeira sprint, como o CollaboratorDAO e o controller de cadastro, precisou ser refatorada para a nova organização de models, DAOs, controllers e ViewModels. Participei dessa refatoração entre 9 e 16 de outubro e adaptei os meus módulos até o cadastro de colaboradores voltar a funcionar na nova estrutura.

Também precisei de **gestão de tempo** na última sprint, que concentrava muitas histórias. Dividi o meu trabalho em entregas pequenas, uma por história (notificações, anexos, exportação para planilha e logs), e concluí essas entregas entre 23 e 27 de novembro, junto com os ajustes finais do dashboard e do gerenciamento de setores.

<!-- Revisar: se quiser, troque ou complemente com uma situação vivida na equipe. -->

---

### Terceiro Semestre (2026-1)

**Real IT: Inteligência de Mercado com Dados Reais**

O projeto teve como empresa parceira a DM Card, empresa do setor financeiro que atua com cartões e crédito.

O problema apresentado era a necessidade de identificar regiões do Brasil com maior potencial para concessão de crédito e expansão de negócios, usando dados públicos que estão espalhados em várias fontes e formatos.

Como solução, minha equipe desenvolveu uma plataforma web que coleta dados públicos do Banco Central (SCR e PIX) e do IBGE, padroniza essas informações e calcula um Índice de Oportunidade (Score) por região. Os resultados aparecem em dashboards com mapa de calor, ranking regional, filtros e comparação entre regiões, com exportação de relatórios.

[GIT](https://github.com/dottecteam/RealIT)

<details>
<summary>Detalhes</summary>

Entregas por sprint:

* **Sprint 1 (16/03 a 05/04):** integração com as APIs públicas, pipeline de dados, back-end e primeira versão do Score.
* **Sprint 2 (06/04 a 03/05):** dashboards interativos, mapa de calor, ranking regional, filtros e navegação entre macro e microrregiões.
* **Sprint 3 (04/05 a 31/05):** autenticação, comparação entre regiões, exportação de relatórios e site institucional.

</details>

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Python, FastAPI, Pandas e NumPy - Ingestão, ETL e cálculo do Score a partir dos dados públicos;
* Google Colab - Notebook para execução manual e exploração dos dados;
* TypeScript - Linguagem do back-end e do front-end;
* Node.js e Express - API REST que disponibiliza os dados ao front-end;
* Prisma ORM - Modelagem do banco de dados, migrations e consultas;
* JWT, bcrypt, Zod, Helmet e express-rate-limit - Autenticação, hash de senhas, validação de dados e proteção da API;
* Next.js, React e Tailwind CSS - Interface do dashboard e do site institucional;
* ApexCharts - Gráficos dos dashboards;
* Docker e Docker Compose - Execução da API e do front-end em containers.

#### Contribuições Pessoais

Nesse projeto atuei como **Product Owner** e também fui o maior contribuidor em commits da equipe. Como PO, escrevi e mantive o backlog do produto, os backlogs das três sprints e o MVP, refinando as histórias de usuário a partir das reuniões com a empresa parceira. Também defini os padrões de desenvolvimento da equipe: template de pull request com checklist de qualidade, uso do GitHub Projects, arquitetura da documentação e guia de ambientes.

No back-end, configurei o projeto com TypeScript, Express e Prisma, reestruturei o schema do banco de dados e implementei a autenticação com JWT, o CRUD de usuários restrito a administradores e a validação de parâmetros com middleware. Também corrigi uma vulnerabilidade de dados não validados enviados ao banco e adicionei limite de requisições por IP. Criei as rotas de resumo de estado e de região, histórico de região e ranking, ajustei o cálculo do Score e documentei a API.

No front-end, criei o projeto em Next.js, React e Tailwind com a identidade visual da DM Card, a tela de login com validação e a integração com a API. Reconstruí de forma nativa o mapa do Brasil usado no mapa de calor, no lugar de uma biblioteca externa, e refatorei os gráficos em um serviço reutilizável do ApexCharts. Por fim, coloquei a API e o front-end em containers com Docker Compose e documentei como executar o projeto.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* TypeScript - Consigo ensinar;
* Node.js e Express - Consigo ensinar;
* Prisma ORM - Faço/uso com autonomia;
* Autenticação com JWT e segurança de APIs - Faço/uso com autonomia;
* Next.js e React - Consigo ensinar;
* Tailwind CSS - Faço/uso com autonomia;
* ApexCharts - Faço/uso com autonomia;
* Docker e Docker Compose - Faço/uso com autonomia;
* Python, Pandas e FastAPI - Faço/uso com ajuda;
* Scrum (papel de Product Owner) - Faço/uso com autonomia.

#### Soft Skills

Como Product Owner, usei **comunicação** para manter a equipe alinhada às decisões tomadas nas reuniões do projeto. Logo depois da reunião do dia 12/03, revisei o backlog do produto e os backlogs das três sprints com as mudanças definidas e, no dia 16/03, início da primeira sprint, reestruturei e renumerei as tarefas. Assim, a equipe começou o desenvolvimento já com o backlog atualizado, em vez de descobrir as mudanças no meio da sprint.

Também precisei de **liderança** e **didática** para que a equipe trabalhasse no mesmo padrão. Antes do início do desenvolvimento, criei o template de pull request com checklist de qualidade, documentei o uso do GitHub Projects e escrevi um manual de instalação da API. Também coloquei em cada diretório do back-end uma explicação da sua função, o que facilitou o trabalho de colegas que ainda não conheciam Express e Prisma.

<!-- Revisar: se quiser, troque ou complemente com uma situação vivida na equipe. -->

---

### Quarto Semestre (2026-2)

**AI4PO: Artificial Intelligence for Product Owners**

O projeto teve como empresa parceira a Pro4Tech, empresa de desenvolvimento de software. *Projeto em andamento.*

O problema apresentado é que o conhecimento acumulado nos projetos da empresa (backlogs, requisitos, atas e decisões) fica espalhado em documentos, o que dificulta para os Product Owners consultarem projetos anteriores e escreverem novos requisitos com qualidade.

Como solução, minha equipe está desenvolvendo uma plataforma web com um chatbot baseado em RAG (Retrieval-Augmented Generation). Ele indexa os documentos dos projetos em uma base vetorial e responde às perguntas do PO citando as fontes. A IA também ajuda a criar, analisar e padronizar requisitos no modelo da Pro4Tech, e a plataforma registra as competências dos profissionais e os projetos em que atuaram.

[GIT](https://github.com/dottecteam/AI4PO)

#### Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas nesse projeto:

* Python, Django e Django REST Framework - API do back-end, autenticação com JWT e painel de administração;
* PostgreSQL com pgvector - Banco de dados relacional e armazenamento de embeddings para busca semântica;
* Ollama - Execução local dos modelos de linguagem e de embeddings;
* RAG - Recuperação de trechos relevantes dos documentos para dar contexto às respostas da IA;
* Next.js, React e TypeScript - Interface do chatbot, dos projetos, do dashboard e dos profissionais;
* Docker Compose - Orquestração do banco de dados, do back-end e do front-end.

#### Contribuições Pessoais

Nesse projeto atuo como **desenvolvedor**, com foco na camada de IA do back-end. Implementei a fase inicial da recuperação sobre a base vetorial e uma lista de ferramentas que o agente pode escolher para montar a resposta ao PO. Também redefini as instruções do modelo para que ele conhecesse suas ferramentas e regras, e corrigi o envio de documentos e a forma como o modelo os interpretava.

Otimizei a busca do histórico da conversa e criei um resumo gerado pela LLM para o chatbot se lembrar de conversas longas. Ajustei a busca vetorial para retornar trechos estruturados com a origem e exibi as fontes das respostas no front-end. Também desativei o modo de raciocínio (think) nas chamadas ao Ollama e fiz a especificação estruturada enviada pelo chat seguir para a validação em vez da reformatação.

No front-end e na plataforma, implementei o middleware que redireciona usuários sem token para o login, as rotas iniciais de administradores, a tela de perfil do profissional com projetos e competências, a tela de gerenciamento de competências e os gráficos de projetos e equipe no dashboard. Também configurei o Docker Compose para que o back-end só inicie depois do banco de dados.

#### Hard Skills

Exercitei as seguintes hard skills durante esse projeto:

* Python - Faço/uso com autonomia;
* Django e Django REST Framework - Faço/uso com autonomia;
* RAG e embeddings - Faço/uso com autonomia;
* PostgreSQL e pgvector - Faço/uso com autonomia;
* Ollama e LLMs locais - Faço/uso com autonomia;
* Next.js, React e TypeScript - Consigo ensinar;
* Docker Compose - Faço/uso com autonomia.

#### Soft Skills

Usei **proatividade** e **pensamento crítico** ao trabalhar na confiabilidade das respostas do chatbot. Criei uma rota de busca que funciona sem o chat, para testar a busca vetorial isoladamente, e ajustei a busca para retornar trechos estruturados com a origem, exibindo as fontes de cada resposta no front-end. Assim, o PO consegue conferir de onde veio a informação em vez de confiar cegamente na IA.

Também precisei de **colaboração** para trabalhar em uma equipe grande, com PO e Scrum Master definidos e várias frentes em paralelo. Atuei em partes que dependiam do trabalho dos colegas, como o envio de documentos e os cadastros, e mantive meus commits ligados às histórias do backlog para facilitar a revisão e o acompanhamento da sprint.

<!-- Revisar: se quiser, troque ou complemente com uma situação vivida na equipe. -->

---

### Outros projetos

Além dos projetos de API, desenvolvi projetos profissionais, de disciplinas e pessoais. Os detalhes de cada um estão no [portfólio](https://jopaulo.yech.com.br/projetos).

| Projeto | Contexto | Descrição |
| --- | --- | --- |
| [Sistema de Pedidos Amarelinho](https://jopaulo.yech.com.br/projetos/sistema-de-pedidos-amarelinho) | Cliente | Cardápio digital, cozinha em tempo real e impressão automática de pedidos para uma lanchonete, em produção. |
| [CF Prático](https://github.com/jopaul0/cfpratico) | Profissional (OnVale) | Controle de fluxo de caixa para pequenas empresas, com versões web, desktop e Android que funcionam offline. |
| [Blog Generator for WP](https://github.com/jopaul0/blog-generator-wp-plugin) | Profissional | Plugin WordPress que gera artigos otimizados para SEO com a API do Google Gemini. |
| [OnTrigger](https://jopaulo.yech.com.br/projetos/ontrigger) | Profissional (OnVale) | Aplicação desktop que monitora planilhas do Google e envia mensagens automáticas no WhatsApp. |
| [Aerocode](https://github.com/jopaul0/AV2) | Acadêmico (FATEC) | Gestão da produção de aeronaves, com CLI em TypeScript e SPA em React com controle de acesso por perfil. |
| [Portal Lux](https://jopaulo.yech.com.br/projetos/portal-lux) | Acadêmico (FATEC) | Plataforma de blogs com contas, posts, comentários e curtidas. |
| [CantinaOnline+](https://github.com/jopaul0/cantinaonline-tcc) | TCC do técnico | Pedidos online para a cantina da escola. |
