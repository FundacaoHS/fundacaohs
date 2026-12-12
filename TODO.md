# Roadmap & TODO — Projeto Fundação HS (`fundacaohs.cc`)

> Repositório oficial da **Fundação HS** (de São Paulo para Jaraguá do Sul / SC).
> Atualizado em: 11/12/2026 | Cadência: **3h/dia em Pomodoro** (`6 × 25/5 min` para setup/contas ou `3 × 50/10 min` para código/conteúdo) | Metodologia: Kaizen & KISS

---

## ⏱️ Plano Pomodoro Diário (3h = 6 × 25/5 min)

- **Regras:** 1 tarefa por pomodoro; se terminar antes, revisar/documentar; pausa sem telas (água/alongar); distrações vão para nota rápida e só são tratadas no intervalo.
- **Dia 1 (Setup & Migração — 6 Pomodoros 25/5):**
  - **🍅 P1 (25m):** Cloudflare Email Routing — validar/criar `contato@`, `social@`, `youtube@`, `lista@fundacaohs.cc`.
  - **🍅 P2 (25m):** Conta Google da Fundação HS — criar com `@fundacaohs.cc` e gravar senha/2FA no `pass` (`iam-app`).
  - **🍅 P3 (25m):** YouTube (`@FundacaoHS`) — converter canal atual para Conta de Marca e convidar a conta da Fundação HS como Proprietário (inicia janela de 7 dias).
  - **🍅 P4 (25m):** GitHub + Site — vincular remote `FundacaoHS/fundacaohs` e configurar deploy no Cloudflare Pages. *(Pausa longa 15m opcional após P4)*
  - **🍅 P5 (25m):** Instagram (`@fundacaohs`) + X (`@FundacaoHS`) — checar `pass` / recuperar ou criar contas com `social@fundacaohs.cc` + 2FA.
  - **🍅 P6 (25m):** Mensageiros + Lista — criar canal Telegram (`@fundacaohs`) / grupo WhatsApp / Signal e definir engine da Lista de Discussão (Mailman 3 / Listmonk / Groups).

---

## 📋 Frentes Definidas

| # | Frente | Alvo / Escopo | Status | Próximo Passo |
|---|--------|---------------|--------|---------------|
| 1 | **Site Oficial** | `fundacaohs.cc` (Cloudflare Pages) | 🟡 Protótipo Pronto | Criar repo `FundacaoHS/fundacaohs` no GitHub + conectar no Cloudflare Pages |
| 2 | **Blog & RSS** | Notas de bancada + `feed.xml` (RSS 2.0 / Atom) | 🟡 Protótipo Pronto | Separar engine/estrutura de posts (`#noticias`) + automação de `feed.xml` |
| 3 | **Wiki** | Base de conhecimento + acervo histórico e fotos | ⚪ Backlog | Definir engine estática (ex.: MkDocs/Hugo/HTML) + resgatar acervo (`CaixaFundacao.xlsx`, `OneDrive`) |
| 4 | **Lista de Discussão** | Mailing list / fórum por e-mail da comunidade | ⚪ Backlog | Definir plataforma (Mailman 3 / Listmonk / Groups) + DNS (SPF/DKIM/DMARC) |
| 5 | **YouTube (Migração + Canal)** | `@FundacaoHS` em e-mail/conta própria | 🟡 A Migrar | Criar e-mail próprio (`social@`/`youtube@fundacaohs.cc`) e transferir canal via Conta de Marca (Brand Account) |
| 6 | **Instagram** | `@fundacaohs` | ⚪ A Ativar | Validar entrada existente no `pass` (`iam-app`) ou criar com e-mail institucional + 2FA |
| 7 | **X (Twitter)** | `@FundacaoHS` | ⚪ A Recuperar/Ativar | Verificar histórico da conta `@FundacaoHS`, vincular e-mail próprio + 2FA |
| 8 | **Mensageiros & Comunidade** | WhatsApp, Signal, Telegram (`@fundacaohs`), IRC (`#fundacaohs`) | ⚪ Backlog | Criar canais/grupos oficiais e centralizar links em `links.html` |

---

## 🎯 Critérios & Tarefas por Frente

### 0. Pré-Requisito de Identidade & E-mail Institucional (Cloudflare + IAM)
- [x] Domínio `fundacaohs.cc` e e-mail na **Cloudflare** (Email Routing).
- [x] Alias único unificado ativo na Cloudflare: **`contato@fundacaohs.cc` → `leandro.recebe@gmail.com`** (validado via API).
- [ ] Criar conta Google dedicada da Fundação HS usando `contato@fundacaohs.cc` e registrar credenciais/2FA no `pass` via `iam-app`.

### 1. Site Oficial (`fundacaohs.cc`)
- [x] Protótipo inicial (`index.html`, `links.html`, `assets/style.css`, `public/spaceapi.json`, `CNAME`).
- [ ] Configurar remote Git (`https://github.com/FundacaoHS/fundacaohs`) e publicar via **Cloudflare Pages**.
- [ ] Garantir páginas/seções: Home, Sobre (Do-ocracy / SP -> Jaraguá do Sul), Projetos, Links e Contato.
- [ ] Ativar Cloudflare Web Analytics (sem cookies, aderente à LGPD) e SSL `Full (Strict)`.

### 2. Blog & RSS (`/feed.xml`)
- [x] `feed.xml` criado com auto-discovery no `<head>` do `index.html`.
- [ ] Definir fluxo simples de publicação de artigos/notas de bancada (Markdown -> HTML + atualização automática do `feed.xml`).
- [ ] Publicar post inaugural oficial (`2026-10-anuncio-migracao.md` / *A Volta do Hacker Space*).

### 3. Wiki (Documentação & Acervo Fotográfico)
- [ ] Definir estrutura da Wiki integrada ao site (`/wiki/`).
- [ ] Resgatar e classificar acervo histórico (fotos antigas do OneDrive, registros de SP, `CaixaFundacao.xlsx` se aplicável).
- [ ] Otimizar imagens (WebP/AVIF + thumbnails + lightbox) com descrição, data e proveniência.

### 4. Lista de Discussão (Mailing List)
- [ ] Avaliar e escolher solução: **Mailman 3** (lista de discussão bidirecional clássica de hackerspace), **Listmonk** (newsletter/anúncios) ou reativação/migração de `fundacaohs@googlegroups.com`.
- [ ] Configurar registros DNS de envio e reputação: **SPF**, **DKIM** e **DMARC**.
- [ ] Adicionar formulário de inscrição / instruções de entrada no site (duplo opt-in + LGPD).

### 5. Canal no YouTube (`@FundacaoHS`) — Migração para Conta Própria
- [ ] **Passo 1:** Criar/preparar a conta Google própria da Fundação HS (e-mail institucional + 2FA no `pass` via `iam-app`).
- [ ] **Passo 2:** No canal atual (vinculado ao seu e-mail pessoal), converter para **Conta de Marca (Brand Account)** nas configurações avançadas do YouTube, caso ainda seja canal pessoal.
- [ ] **Passo 3:** Adicionar a conta Google da Fundação HS como **Proprietário (Owner)** da Conta de Marca, aguardar o prazo de segurança do Google (7 dias) e transferir para **Proprietário Principal (Primary Owner)**, removendo o e-mail pessoal depois de validado.
- [x] **Passo 4:** Atualizar bio (`midias/guia-criacao-contas.md`), aplicar banner (`midias/assets/youtube-banner.png`, `2560x1440`), avatar (`midias/assets/youtube-avatar.png`, `800x800`), marca d'água e links para `fundacaohs.cc` no YouTube Studio.
- [ ] **Passo 5:** Gravar e publicar Episódio #001 (`midias/roteiros-youtube/001-a-volta-de-sp-para-jaragua.md`).

### 6. Instagram (`@fundacaohs`)
- [ ] Verificar com `iam-app` a entrada `instagram.com` já existente no `pass` (se é da Fundação ou pessoal).
- [ ] Criar ou migrar conta `@fundacaohs` para o e-mail `social@fundacaohs.cc` com 2FA (TOTP salvo no `pass`).
- [ ] Aplicar bio oficial (`midias/guia-criacao-contas.md`), avatar e link para `fundacaohs.cc/links.html`.

### 7. X / Twitter (`@FundacaoHS`)
- [ ] Verificar status atual do handle `@FundacaoHS` (referenciado historicamente no `hackerspaces.org`).
- [ ] Recuperar acesso ou criar conta vinculada a `social@fundacaohs.cc` com 2FA no `pass`.
- [ ] Aplicar bio, banner (`1500x500`) e publicar thread inaugural (`midias/posts/2026-10-anuncio-migracao.md`).

### 8. Mensageiros & Comunidade
- [ ] **Telegram:** Criar canal `@fundacaohs` + grupo de discussão + bot de broadcast RSS.
- [ ] **WhatsApp:** Criar Comunidade / Canal de avisos da Fundação HS (Jaraguá do Sul / SC).
- [ ] **Signal:** Criar grupo/contato oficial focado em privacidade.
- [ ] **IRC:** Registrar `#fundacaohs` na Libera.Chat (`NickServ`/`ChanServ`) e embutir webchat no site.

---

## 📈 Log de Evolução

- **2026-10-29**: Inicialização do repositório, protótipo do site, identidade visual e central de mídias.
- **2026-12-11**: Consolidação do TODO oficial (Site, Blog/RSS, Wiki, Lista de Discussão, migração do YouTube para conta própria, Instagram, X e Mensageiros).
