<p align="center">
  <img src="frontend/src/assets/logo.svg" alt="CyberLadies" width="280" />
</p>

<h1 align="center">CyberLadies</h1>

<p align="center"><strong>Conectando mulheres à tecnologia, ao conhecimento e a novas oportunidades.</strong></p>

<p align="center">
  <img alt="Projeto Integrador III" src="https://img.shields.io/badge/Projeto%20Integrador-III-6B4EFF?style=flat-square" />
  <img alt="Instituição não informada" src="https://img.shields.io/badge/Institui%C3%A7%C3%A3o-n%C3%A3o%20informada-8B6CEF?style=flat-square" />
  <img alt="Status" src="https://img.shields.io/badge/Status-em%20desenvolvimento-6B4EFF?style=flat-square" />
  <img alt="Java 21" src="https://img.shields.io/badge/Java-21-6B4EFF?style=flat-square&logo=openjdk&logoColor=white" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-8B6CEF?style=flat-square&logo=react&logoColor=white" />
</p>

O CyberLadies é uma plataforma de comunidade e desenvolvimento profissional para mulheres na tecnologia. Reúne conversas, conteúdos de aprendizagem, educadoras, mentorias e oportunidades em um espaço com identidade autenticada e recursos de acessibilidade.

> Projeto Integrador III. A aplicação pode ser executada localmente; publicação em produção e URLs públicas não foram confirmadas.

## Navegação

- [Sobre o projeto](#sobre-o-projeto)
- [Problema e proposta](#problema-e-proposta)
- [Funcionalidades e estado](#funcionalidades-e-estado)
- [Perfis de acesso](#perfis-de-acesso)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Autenticação e segurança](#autenticação-e-segurança)
- [API REST](#api-rest)
- [Executar localmente](#executar-localmente)
- [Testes](#testes)
- [Publicação e estado atual](#publicação-e-estado-atual)
- [Documentação](#documentação)
- [Equipe](#equipe)

---

## Sobre o projeto

O CyberLadies busca apoiar a participação e o crescimento de mulheres na área de tecnologia. A plataforma aproxima comunidade, aprendizagem e oportunidades em uma experiência integrada.

O fluxo de entrega com persistência mais consolidado é o **CyberTalk**: publicar, consultar, editar e excluir publicações próprias, com curtidas, comentários e anexos. Outros módulos já possuem fluxos integrados ao PostgreSQL, como Academy, CyberVagas, perfil, educadoras e CyberChat. O projeto também preserva módulos legados com dados em memória; eles estão identificados nas limitações abaixo.

## Problema e proposta

O acesso a redes de apoio, referências profissionais, orientação e oportunidades pode estar disperso. O CyberLadies propõe reunir esses pontos em um ambiente voltado a mulheres na tecnologia, com participação comunitária, trilhas de aprendizagem, atuação de educadoras e consulta a vagas.

A plataforma não presume parcerias, ofertas ou conteúdo externo: vagas e conteúdos dependem dos registros disponíveis no sistema.

## Funcionalidades e estado

Legenda: **Implementado** indica fluxo presente no código; **Parcial** indica que há telas ou operações, mas o módulo possui limites de persistência, autorização ou escopo. Itens não apresentados como disponíveis permanecem fora da entrega atual.

| Módulo | Estado | O que existe |
| --- | --- | --- |
| Comunidade e CyberTalk | Implementado | Adesão explícita, publicações persistidas, anexos, edição/exclusão pela autora, curtidas, comentários e perfil comunitário com publicações. |
| Academy | Implementado | Catálogo de trilhas e aulas, inscrições, progresso, conclusão de aulas, certificados elegíveis e agendamento de mentorias conforme disponibilidade. |
| Educadoras | Implementado | Solicitação de perfil, análise administrativa, dashboard após aprovação, rascunhos de materiais e acompanhamento de alunas. Publicação editorial de trilhas e aulas está bloqueada. |
| Mentorias | Parcial | Agendamento persistente no fluxo Academy. Há também endpoints legados de mentorias em memória. |
| Empresas e oportunidades | Parcial | Vagas ativas consultáveis e candidaturas persistidas para a própria conta. Cadastro/gestão de empresas e escrita pública de vagas não estão habilitados no fluxo de vagas. APIs legadas de empresas usam memória. |
| CyberChat | Implementado | Conversas, mensagens, histórico, contextos e leitura com autorização por vínculo entre participantes. Atualização é por consulta, sem WebSocket ou SSE. |
| Administração | Implementado | Consulta e decisão de solicitações de educadora por conta ADMIN. A criação inicial de ADMIN é uma operação documentada e controlada. |
| Acessibilidade | Implementado | Alto contraste, ampliação de texto de 100% a 200%, teclado, foco, atalho para conteúdo e preferências persistidas no navegador. Não representa certificação WCAG. |
| Agenda, avaliações, cursos, certificados e notificações legados | Parcial | Endpoints existentes, mas operações desses módulos usam objetos/listas em memória, sem persistência PostgreSQL equivalente aos fluxos atuais. |

Funcionalidades citadas como ausentes — por exemplo, gestão empresarial de vagas, publicação editorial, moderação, amizades, sugestões e redefinição pública de senha — são possibilidades de evolução, sem indicação de prazo neste repositório.

## Perfis de acesso

A sessão é associada à conta e os papéis são obtidos no servidor. A interface adapta a navegação ao perfil, mas a autorização das APIs não depende de dados de perfil enviados pelo navegador.

| Perfil | Responsabilidades e acesso confirmado |
| --- | --- |
| `CYBERLADIE` | Participa da comunidade; cria conteúdo em seu nome, acompanha o Academy, gerencia seu perfil e pode candidatar-se a vagas. |
| `EDUCADORA` | A solicitação começa pendente. Acesso à área aprovada requer decisão administrativa; pode usar o dashboard e recursos de acompanhamento e rascunhos disponíveis. |
| `EMPRESA` | Perfil reconhecido no cadastro/autenticação. Gestão de vagas pela empresa ainda não está habilitada; endpoints de escrita de vagas retornam bloqueio. |
| `ADMIN` | Consulta e aprova ou rejeita solicitações pendentes de educadora. Conta criada por procedimento operacional, não por cadastro público. |

## Tecnologias

### Front-end

![React 19](https://img.shields.io/badge/React-19-8B6CEF?style=flat-square&logo=react&logoColor=white) ![Vite 8](https://img.shields.io/badge/Vite-8-6B4EFF?style=flat-square&logo=vite&logoColor=white) ![React Router 7](https://img.shields.io/badge/React%20Router-7-6B4EFF?style=flat-square&logo=reactrouter&logoColor=white)

React 19, React Router 7, Vite 8, CSS e Lucide React. Versões declaradas em `frontend/package.json`.

### Back-end

![Java 21](https://img.shields.io/badge/Java-21-6B4EFF?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 4.1.1](https://img.shields.io/badge/Spring%20Boot-4.1.1-8B6CEF?style=flat-square&logo=springboot&logoColor=white)

Java 21 e Spring Boot 4.1.1, com Spring MVC, Bean Validation, JdbcClient, Flyway e Spring Security Crypto para codificação de senhas. JPA consta entre as dependências, mas os repositórios dos fluxos persistentes descritos aqui usam JDBC parametrizado.

### Banco de dados

![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-6B4EFF?style=flat-square&logo=postgresql&logoColor=white)

PostgreSQL 16. Migrações Flyway versionadas de `V1` a `V10`; a inicialização não executa `schema.sql` nem dados de demonstração.

### Testes

JUnit, Spring MVC Test/MockMvc e integração com PostgreSQL no back-end; Node test runner e Playwright no front-end.

### Ferramentas e infraestrutura

Docker Compose para desenvolvimento local; Dockerfiles, Caddy e `compose.production.yaml` como configuração de produção; Vercel config presente no frontend. A presença de arquivos de configuração não confirma publicação ativa. Chrome é usado nos cenários Playwright documentados.

## Arquitetura

```text
CyberLadies/
├── backend/
│   ├── src/main/java/CyberLadies/     # API e módulos de domínio
│   ├── src/main/resources/db/migration/ # Migrações Flyway V1–V10
│   └── src/test/                      # Testes e fixtures isoladas
├── frontend/
│   ├── src/pages/                     # Páginas e rotas
│   ├── src/components/                # Componentes de interface
│   ├── src/services/                  # Clientes e serviços da API
│   ├── src/styles/                    # Estilos compartilhados
│   └── tests/                         # Testes unitários e E2E
├── docs/                              # Guias e contratos do projeto
├── scripts/                           # Operação do ambiente local
├── compose.yaml                       # Ambiente Docker de desenvolvimento
└── compose.production.yaml            # Composição para servidor autorizado
```

No back-end, controllers recebem HTTP e validam entradas; services coordenam casos de uso e transações; repositories executam consultas parametrizadas. DTOs representam entrada e saída, enquanto modelos de domínio concentram dados e regras. Migrações Flyway evoluem o banco sem editar versões já aplicadas. Nem todos os módulos antigos seguem essa arquitetura persistente.

**Exemplo — criar publicação:** o cliente chama `POST /api/posts` com sessão Bearer; `ComunidadeApi` valida a entrada; `ComunidadeService` verifica identidade e autoria e coordena a transação; `PublicacaoRepository` persiste os dados no PostgreSQL; a API retorna a publicação criada. O anexo, quando enviado, segue como multipart e fica no banco.

## Autenticação e segurança

- Login emite token Bearer aleatório opaco de 32 bytes, com validade de oito horas; o servidor armazena seu hash SHA-256.
- Senhas são codificadas com `Pbkdf2PasswordEncoder` do Spring Security.
- O backend resolve conta e papéis associados à sessão; endpoints protegidos validam a identidade no servidor.
- No CyberTalk, a autoria é vinculada à conta autenticada. Edição e remoção de publicações exigem que a conta seja autora.
- Solicitação de educadora não concede acesso aprovado; ADMIN decide aprovação ou rejeição.
- Upload de anexos respeita limite configurado de 5 MB por arquivo; pedidos multipart até 6 MB.
- Há validação de entrada, consultas SQL parametrizadas, CORS configurável e desativação de inicialização automática por `schema.sql`.
- O token do navegador é mantido em `sessionStorage`. Não compartilhe `.env`, senhas ou tokens.

## API REST

Prefixo `/api`. Salvo indicação, os endpoints com dados pessoais ou operações de escrita exigem sessão Bearer. Os endpoints abaixo são os fluxos principais implementados; há endpoints adicionais e rotas legadas listados no código.

### Conta e comunidade

| Método | Endpoint | Acesso / descrição |
| --- | --- | --- |
| POST | `/auth/cadastro/usuaria` | Público; cria conta CYBERLADIE. |
| POST | `/auth/cadastro/educadora` | Público; cria educadora pendente. |
| POST | `/auth/cadastro/empresa` | Público; cria conta de empresa. |
| POST | `/auth/login` | Público; autentica e emite token. |
| GET | `/auth/me` | Sessão; retorna identidade e papéis. |
| DELETE | `/auth/sessao` | Sessão; encerra o token apresentado. |
| GET | `/usuaria` | Sessão; consulta identidade comunitária. |
| PUT | `/comunidade/adesao` | Sessão; adere à comunidade. |
| GET / POST | `/posts` | Membro da comunidade; lista ou cria publicação. POST aceita JSON ou multipart. |
| GET / PUT / DELETE | `/posts/{id}` | Sessão; consulta, atualiza ou exclui publicação; escrita somente pela autora. |
| PUT / DELETE | `/posts/{id}/curtida` | Membro; adiciona ou remove curtida. |
| GET / POST | `/posts/{id}/comentarios` | Membro; consulta ou cria comentário. |
| GET | `/posts/{id}/anexo` | Sessão; baixa anexo da publicação. |
| GET | `/comunidade/perfis/{id}` e `/comunidade/perfis/{id}/publicacoes` | Perfil comunitário e publicações públicas da autora. |

### Educadoras e Academy

| Método | Endpoint | Acesso / descrição |
| --- | --- | --- |
| GET / POST | `/educadora/solicitacao` | Sessão; consulta ou envia solicitação de educadora. |
| GET | `/admin/educadoras/solicitacoes` e `/admin/educadoras/solicitacoes/{contaId}` | ADMIN; lista ou consulta solicitação. |
| POST | `/admin/educadoras/solicitacoes/{contaId}/decisao` | ADMIN; decide solicitação pendente. |
| GET | `/educadora/dashboard` | Educadora aprovada; consulta dashboard. |
| GET / POST / PUT | `/educadora/materiais/rascunhos` e `/educadora/materiais/rascunhos/{id}` | Educadora autorizada; consulta, cria ou atualiza rascunhos. |
| GET | `/academy/catalogo`, `/academy/trilhas`, `/academy/trilhas/{id}`, `/academy/aulas` | Catálogo e conteúdos disponíveis. |
| POST | `/academy/trilhas/{id}/inscricoes` | Conta elegível; inscreve em trilha. |
| GET | `/academy/me/inscricoes`, `/academy/me/progresso` | Sessão; consulta inscrições e progresso próprios. |
| PUT | `/academy/aulas/{id}/conclusao` | Conta inscrita; registra conclusão. |
| GET | `/academy/me/certificados` e `/academy/me/certificados/{id}` | Sessão; certificados elegíveis próprios. |
| GET | `/academy/mentoras`, `/academy/mentoras/{id}/horarios` | Consulta mentoras e horários disponíveis. |
| POST / GET / DELETE | `/academy/agendamentos`, `/academy/me/agendamentos` | Agenda, consulta ou cancela mentoria conforme vínculo e disponibilidade. |

### Vagas, candidaturas, perfil e chat

| Método | Endpoint | Acesso / descrição |
| --- | --- | --- |
| GET | `/vagas` e `/vagas/{id}` | Público; consulta vagas ativas. |
| POST | `/candidaturas` | CYBERLADIE autenticada; envia candidatura. |
| GET | `/candidaturas` e `/candidaturas/{id}` | Sessão; consulta candidaturas próprias. |
| POST / PUT / PATCH / DELETE | `/vagas` e `/vagas/{id}` | Bloqueados; gestão empresarial ainda não está disponível. |
| GET / PUT | `/perfil` | Sessão; consulta ou atualiza perfil próprio. |
| POST / PUT / DELETE | `/perfil/certificacoes`, `/perfil/experiencias` e respectivos `/{id}` | Sessão; gerencia informações do perfil próprio. |
| GET / PUT / DELETE | `/perfil/foto` | Sessão; consulta, envia ou remove foto própria. |
| GET | `/chat/contextos`, `/chat/conversas`, `/chat/conversas/{id}` | Sessão; consulta contextos e conversas permitidas. |
| POST | `/chat/conversas` | Sessão; cria conversa conforme vínculos elegíveis. |
| GET / POST | `/chat/conversas/{id}/mensagens` | Participante; consulta histórico ou envia mensagem. |
| PUT | `/chat/conversas/{id}/leitura` | Participante; atualiza marcador de leitura. |

O CyberTalk usa `PUT` para edição; não há `PATCH` para publicações. Endpoints de módulos legados, como agenda, avaliações, cursos, empresas e notificações, também aparecem no código, mas não devem ser confundidos com recursos persistidos e autorizados dos módulos atuais.

## Executar localmente

### Pré-requisitos

- Docker Engine/Desktop com Compose v2 **ou** Java 21, Node.js 22.12+ e PostgreSQL 16.
- Portas locais 5173 (frontend) e, na execução sem Docker, 8080 (API) e 5432 (PostgreSQL) disponíveis.
- Acesso à internet para baixar dependências na primeira execução.

### Clonar

```sh
git clone https://github.com/anallybn/CyberLadies.git
cd CyberLadies
```

### Com Docker

Na raiz do projeto, crie `.env` a partir de `.env.example` e defina uma senha própria em `DATABASE_PASSWORD`. Não versione esse arquivo.

```sh
docker compose up --build
```

Aguarde a API ficar saudável e acesse [http://localhost:5173/cadastro/usuaria](http://localhost:5173/cadastro/usuaria). O frontend usa `/api` via proxy. Para encerrar, execute `docker compose down`; o volume do banco permanece. `docker compose down -v` remove o volume e seus dados. Este Compose é de desenvolvimento, não é um endereço de produção.

### Sem Docker

Crie um banco vazio `cyberladies` e um usuário proprietário no PostgreSQL. Exemplo com ferramentas PostgreSQL:

```sh
createuser -h 127.0.0.1 -p 5432 -U postgres --pwprompt cyberladies
createdb -h 127.0.0.1 -p 5432 -U postgres -O cyberladies cyberladies
```

No PowerShell, configure as variáveis da API e inicie-a:

```powershell
$env:DATABASE_URL='jdbc:postgresql://127.0.0.1:5432/cyberladies'
$env:DATABASE_USER='cyberladies'
$senhaBanco=Read-Host 'Senha do banco' -AsSecureString
$env:DATABASE_PASSWORD=[Net.NetworkCredential]::new('', $senhaBanco).Password
Set-Location backend
.\mvnw.cmd spring-boot:run
```

Em Linux/macOS, exporte as mesmas variáveis e execute `./mvnw spring-boot:run` dentro de `backend`. A API fica em [http://127.0.0.1:8080](http://127.0.0.1:8080); Flyway cria o schema no banco vazio.

Em outro terminal, inicie o frontend:

```sh
cd frontend
npm ci
npm run dev
```

Acesse [http://127.0.0.1:5173](http://127.0.0.1:5173). Vite encaminha `/api` para `http://127.0.0.1:8080`; a variável `API_PROXY` pode alterar o destino. Não configure uma URL local em `VITE_API_URL` para build de produção.

### Ambiente de apresentação desta máquina

O repositório também possui scripts para um ambiente pessoal já existente em `http://127.0.0.1:5178`, com API e banco fora do repositório. Eles não preparam uma instalação nova; consulte [AMBIENTE_LOCAL.md](docs/AMBIENTE_LOCAL.md) antes de usá-los.

## Testes

### Front-end

Na pasta `frontend`:

```sh
npm ci
npm run lint
npm run build
npm test
```

Os testes de navegador usam Playwright. Com Chrome instalado, execute `npm run test:e2e`; para usar Chromium do Playwright, instale-o com `npx playwright install chromium` e defina `E2E_BROWSER=chromium`.

### Back-end

Os testes de integração precisam de PostgreSQL 16 e bancos de teste isolados. **Não aponte testes para o banco de apresentação ou produção.** Crie `cyberladies_auth_test` e `cyberladies_auth_chat_test`, com proprietário `migration_test`; a permissão `CREATEDB` é necessária para o teste de banco vazio. Configure `DATABASE_URL`, `DATABASE_USER=migration_test` e `DATABASE_PASSWORD` no terminal, apontando a API de testes para o banco `cyberladies_auth_test`, e execute na pasta `backend`:

```sh
./mvnw test
```

No Windows use `mvnw.cmd test`. Os quatro ensaios históricos de adoção exigem preparação adicional e `MIGRATION_TESTS=true`. Para Playwright E2E, crie também o banco isolado `cyberladies_frontend_e2e`, inicie uma segunda API na porta 18081 com esse banco, defina `E2E_ISOLATED=true` no frontend e execute `npm run test:e2e`; o runner usa Vite na porta 5175. Esses cenários gravam fixtures e não devem usar o banco de apresentação. Consulte [VALIDACAO_FRONTEND.md](docs/VALIDACAO_FRONTEND.md) e [FECHAMENTO.md](docs/FECHAMENTO.md) para os procedimentos e guardas completos.

## Publicação e estado atual

O repositório contém configuração de Vercel para o frontend e Compose de produção com Docker, Caddy e PostgreSQL. Não foi confirmada URL pública funcional para frontend ou API; a configuração, por si só, não comprova deploy. O link conhecido é o [repositório GitHub](https://github.com/anallybn/CyberLadies). Consulte [FECHAMENTO.md](docs/FECHAMENTO.md) e [MIGRACOES.md](docs/MIGRACOES.md) antes de qualquer operação de publicação ou banco.

Limitações conhecidas:

- Escrita e administração de vagas por empresas não estão habilitadas; vagas disponíveis dependem dos registros existentes.
- Agenda, avaliações, certificados legados, cursos, empresas e mentorias legadas mantêm dados em memória; notificações manipulam o objeto recebido sem persistência. Isso difere dos fluxos persistidos do Academy, CyberVagas e CyberChat.
- Os endpoints legados em memória precisam de revisão de autorização antes de exposição pública irrestrita.
- Não há publicação editorial de conteúdo, moderação, amizades, sugestões ou redefinição pública de senha.
- O perfil comunitário não expõe automaticamente foto, apresentação e demais dados privados do perfil.
- Acessibilidade foi verificada no escopo documentado, sem auditoria completa de leitores de tela e outros navegadores ou certificação WCAG.

## Documentação

Guias, contratos e registros presentes no repositório:

- [Índice de documentação](docs/README.md)
- [CyberTalk: perfis e privacidade](docs/PERFIS_CYBERTALK.md)
- [Autenticação e perfis](docs/AutenticacaoPerfis.md)
- [Academy](docs/CyberAcademy.md) · [CyberChat](docs/CyberChat.md) · [CyberVagas](docs/CyberVagas.md)
- [Dashboard da educadora](docs/DashboardEducadora.md) · [Análise de educadoras](docs/ANALISE_EDUCADORAS.md) · [Rascunhos](docs/RascunhosEducadora.md) · [Minhas alunas](docs/MinhasAlunas.md) · [Materiais](docs/MeusMateriais.md)
- [Perfil](docs/Perfil.md) · [Navegação por perfis](docs/NavegacaoPerfis.md) · [Acessibilidade](docs/ACESSIBILIDADE.md)
- [Guia do frontend](docs/FRONTEND.md) · [Integração da apresentação](docs/INTEGRACAO_APRESENTACAO.md) · [Validação do frontend](docs/VALIDACAO_FRONTEND.md)
- [Ambiente local](docs/AMBIENTE_LOCAL.md) · [Administração](docs/ADMINISTRADOR.md) · [Migrações e backup](docs/MIGRACOES.md) · [Fechamento](docs/FECHAMENTO.md) · [Correção de integração](docs/CORRECAO_INTEGRACAO.md)

## Equipe

Os nomes e evidências abaixo foram conferidos no histórico Git. Commit é evidência de alteração registrada, não comprova autoria exclusiva. RMs, nomes completos adicionais e liderança para envio não constam de fonte confirmada no repositório.

| Integrante identificado no Git | Contribuições registradas |
| --- | --- |
| Anally Noronha | Telas e integração de Academy, perfil, educadora e Chat (`b3c30be`, `695fd1f`). |
| Laura Macedo | CRUDs iniciais em memória, incluindo agenda, avaliações e cursos (`688fae4`, `1fe447d`, `69acec1`). |
| Maria Eduarda Silva | Integração, autenticação e papéis, persistência, acessibilidade e fechamento (`315460c`, `4caf700`). |

## Rodapé

**Tecnologia abre caminhos quando conhecimento e comunidade caminham juntos.**
