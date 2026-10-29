# Governança & Gestão de Mídias — Fundação HS

> **Hub de Publicação, Roteiros e Presença Digital** da Fundação HS (`fundacaohs.cc`).
> Aqui centralizamos os calendários, diretrizes editoriais, roteiros de vídeo para o YouTube, copies para X e Facebook, e assets padronizados.

---

## 🎯 Pilares Editoriais & Matriz de Canais

| Canal | Foco Principal | Formato & Cadência | Público-Alvo |
| :--- | :--- | :--- | :--- |
| **YouTube** (`@FundacaoHS`) | Projetos práticos, montagem do espaço físico, tutoriais de eletrônica/solda, software livre e lives técnicas | Vídeos de bancada (8 a 15 min), Shorts/demos de projetos e transmissões | Makers, engenheiros, estudantes e curiosos |
| **X / Twitter** (`@FundacaoHS`) | Telemetria do hackerspace, threads sobre hacks rápidos, comentários sobre soberania tecnológica, avisos de Space aberto | Posts curtos (280 chars), fotos de bancada e threads técnicas | Comunidade tech global, hackers e ativistas de FOSS |
| **Facebook** (`FundacaoHS`) | Presença comunitária e regional em Jaraguá do Sul / Santa Catarina, anúncios de eventos abertos, workshops para escolas/iniciantes | Posts com fotos de eventos, avisos de feiras maker e álbuns das oficinas | Comunidade local, famílias, entusiastas regionais e parceiros |
| **Telegram** (`@fundacaohs`) | Broadcast de novos artigos, alertas rápidos de encontros e chat comunitário | Mensagens instantâneas e links diretos | Membros ativos e frequentadores do espaço |
| **IRC** (`#fundacaohs` Libera.Chat) | Comunicação hacker raiz, bots de notificação e discussões em tempo real | Chat de texto IRC puro | Usuários raiz de software livre e operadores de sistemas |
| **RSS Feed** (`/feed.xml`) | Artigos de profundidade, notas de bancada e manifestos | XML federado / feed descentralizado | Leitores de feed, agregadores e internet aberta |

---

## 📂 Estrutura Deste Diretório

```
midias/
├── canais.json            # Inventário formal dos canais, URLs e metadados
├── assets-guide.md        # Dimensões e padrões visuais de banners e avatares
├── roteiros-youtube/      # Roteiros para gravação de vídeos e episódios
│   └── 001-a-volta-de-sp-para-jaragua.md
└── posts/                 # Rascunhos de postagens para X, Facebook e blog
    └── 2026-10-anuncio-migracao.md
```

---

## ⚡ Regra de Publicação Multi-Canal (Broadcast em Cascata)

Sempre que um novo projeto ou artigo for concluído:
1. **Artigo SSOT**: Escrever primeiro o post canônico no site (`#noticias` ou post Markdown).
2. **RSS Feed**: Atualizar o `feed.xml` com o novo item.
3. **Vídeo YouTube**: Se houver demonstração visual, gravar e subir o vídeo com link de volta para `fundacaohs.cc`.
4. **X / Twitter**: Postar teaser sucinto com foto da bancada + link para o site/YouTube.
5. **Facebook**: Postar chamada amigável com foco na comunidade de Jaraguá do Sul e chamada para quem quiser visitar.
6. **Telegram & IRC**: Disparar notificação automática (via bot ou RSS bridge).
