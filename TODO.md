# Roadmap & Backlog — Projeto Fundação HS

> Repositório oficial e hub de iniciativas da **Fundação HS**.
> Criado em: 29/10/2026 | Gestão: Antigravity & Tron | Metodologia: Kaizen & KISS

---

## 📋 Resumo das Frentes de Trabalho

| # | Módulo / Frente | Prioridade | Status | Responsável | Descrição Breve |
|---|-----------------|------------|--------|-------------|-----------------|
| 1 | **Site Oficial** | Alta | 🟡 Protótipo Pronto (Em Revisão) | Frontend / Tron | Portal institucional público, leve, responsivo e estático |
| 2 | **Wiki com Fotos** | Alta | ⚪ Backlog | Frontend / Docs | Base de conhecimento e acervo fotográfico histórico |
| 3 | **RSS de Notícias** | Alta | 🟢 feed.xml Criado | Dev / SEO | Feed XML/Atom com auto-discovery integrado ao site |
| 4 | **Lista de E-mail** | Média | ⚪ Backlog | Infra / DevOps | Sistema de newsletter/comunicação periódica com opt-in |
| 5 | **Canal Telegram** | Média | ⚪ Backlog | Comunidade / Bot | Canal de anúncios + grupo comunitário e bot de broadcast |
| 6 | **Canal IRC** | Média | ⚪ Backlog | Infra / Rede | Canal IRC na rede pública (ex.: Libera.Chat) + webchat |
| 7 | **Gestão de Mídias (YouTube, X, Facebook)** | Alta | 🟢 Hub Configurado | Conteúdo / Comunidade | Roteiros de vídeo, copies, calendário editorial e matriz de canais |

---

## 🎯 Detalhamento das Tarefas (Critérios de Aceite)

### 1. Site Oficial da Fundação HS
- [ ] Definir gerador de site estático ou engine (ex.: Astro, Hugo, Vite+React ou HTML5 puro semântico).
- [ ] Estruturar páginas institucionais:
  - [ ] Home / Apresentação da Fundação HS.
  - [ ] Sobre / Missão, Visão e Princípios.
  - [ ] Projetos & Iniciativas.
  - [ ] Contato e Redes.
- [ ] Implementar design system responsivo (modo escuro/claro, acessibilidade WCAG, performance 100 no Lighthouse).
- [ ] Configurar pipeline de deploy contínuo (GitHub Pages / CI).

### 2. Wiki com Fotos (Galeria & Memória)
- [ ] Estruturar seção/módulo de Wiki integrado ou dedicado.
- [ ] Suporte a Markdown enriquecido com metadados e tags.
- [ ] Galeria de fotos/imagens com:
  - [ ] Otimização automática de assets (WebP/AVIF, thumbnails).
  - [ ] Visualização lightbox responsiva.
  - [ ] Descrições, datas e proveniência histórica.

### 3. Feed RSS de Notícias
- [ ] Gerador automático de `feed.xml` (RSS 2.0) e `atom.xml`.
- [ ] Inserir tags de auto-discovery no `<head>` do site:
  ```html
  <link rel="alternate" type="application/rss+xml" title="Fundação HS — RSS Feed" href="/feed.xml" />
  ```
- [ ] Suporte a categorias/tags em cada publicação.

### 4. Lista de E-mail (Mailing List / Newsletter)
- [ ] Definir solução de mailing (ex.: Listmonk self-hosted, Mailman 3 ou provedor confiável).
- [ ] Formulário de inscrição com duplo opt-in no rodapé e página do site.
- [ ] Conformidade LGPD (termo de consentimento explícito e botão de descadastro unclick).
- [ ] Configuração de DNS transacional: SPF, DKIM e DMARC com alinhamento estrito.

### 5. Canal Telegram
- [ ] Criar canal de transmissão oficial `@fundacaohs` (broadcast de notícias e notas).
- [ ] Configurar bot integrado (para retransmitir novos posts RSS diretamente no canal).
- [ ] Definir regras de moderação e grupo de discussão vinculado.

### 6. Canal IRC
- [ ] Selecionar rede IRC canônica (recomendado: `irc.libera.chat` ou `irc.oftc.net`).
- [ ] Registrar canal oficial `#fundacaohs` via NickServ / ChanServ.
- [ ] Configurar bot de presença e integração (ex.: anúncio de commits e novos posts).
- [ ] Integrar cliente webchat (KiwiIRC / The Lounge) direto no site da fundação.
- [ ] (Opcional) Avaliar bridge bidirecional entre IRC e Telegram.

### 7. Gestão de Mídias Sociais (YouTube, X, Facebook)
- [x] Criar estrutura de governança em `midias/` (`canais.json`, `README.md`).
- [x] Redigir roteiro do 1º episódio para o YouTube: `001-a-volta-de-sp-para-jaragua.md`.
- [x] Redigir pacote de postagens inaugurais para o X e Facebook em `midias/posts/`.
- [x] Integrar badges e links de redes sociais na barra principal e na seção dedicada de `index.html`.
- [ ] Gerar templates gráficos (banners, avatares, thumbnails no estilo cyber-hacker).
- [ ] Automatizar broadcast em cascata (Blog/RSS -> X, Facebook, Telegram e IRC).

---

## 📈 Log de Evolução

- **2026-10-29**: Inicialização do repositório, criação do `TODO.md`, protótipo do site, identidade visual e central de mídias em `midias/`.
