# Identidade Visual & Design System — Fundação HS (`fundacaohs.cc`)

> **Conceito Norteador:** *Industrial Cyber-Hacker* — A fusão da cultura hacker raiz (terminais, hardware aberto, software livre, SpaceAPI) com a força industrial e maker de Jaraguá do Sul / SC.

---

## 1. Pesquisa & Benchmarks de Hackerspaces Globais

Analisamos os maiores hackerspaces do mundo para extrair seus padrões essenciais de design e identidade:

| Hackerspace | Origem | Estilo Visual | Elementos-Chave Incorporados |
| :--- | :--- | :--- | :--- |
| **c-base** | Berlim, Alemanha | Cyberpunk / Estação Espacial | Estética escura profunda, telemetria em tempo real, painéis angulares e badges técnicos |
| **Noisebridge** | San Francisco, EUA | Brutalismo Maker / Do-ocracy | Acessibilidade radical, status da porta aberto/fechado, manifesto em destaque |
| **Metalab** | Viena, Áustria | Minimalismo Técnico | Grid limpo, SpaceAPI nativa, documentação rica e tipografia de alta densidade |
| **Garoa Hacker Clube** | São Paulo, Brasil | Hacker Raiz Brasileiro | Foco comunitário, matriz de projetos, IRC/Telegram e transparência total |
| **NYC Resistor** | Nova York, EUA | Retro-hardware / Dithered | Cores de código de resistores, bancada de eletrônica e gambiarra criativa |

---

## 2. Paleta de Cores (Theming Tokens)

A paleta equilibra a sobriedade de um terminal escuro com cores de status de bancada de eletrônica:

```css
:root {
  /* Fundos (Dark Abissal & Placa de Circuito) */
  --bg-void:       #080c10;  /* Fundo principal — preto terminal profundo */
  --bg-surface:    #0f171e;  /* Superfície de containers e painéis */
  --bg-card:       #15202b;  /* Cards e caixas de código */
  --bg-card-hover: #1c2b3a;  /* Hover em elementos interativos */

  /* Linhas & Bordas Mecânicas */
  --border-dim:    #243242;  /* Bordas sutis */
  --border-bright: #3d5168;  /* Bordas em foco / destaque */

  /* Tipografia */
  --text-primary:  #e6edf3;  /* Texto principal fosforoso de alta legibilidade */
  --text-muted:    #8b9cb0;  /* Metadados, datas e comentários de código */
  --text-faint:    #4b5c6e;  /* Separadores e marcas de grid */

  /* Cores de Acento Hacker & Maker */
  --accent-green:  #00ff66;  /* Phosphor Green — Status Aberto, terminal prompt, sucesso */
  --accent-orange: #ff9900;  /* Industrial Amber — Solda, gambiarra, DNA industrial de Jaraguá */
  --accent-cyan:   #00e5ff;  /* Electric Cyan — Links, IRC, RSS, telemetria e rede */
  --accent-red:    #ff3366;  /* Laser Red — Status Fechado, alertas de segurança */
}
```

---

## 3. Tipografia

- **Títulos & Cabeçalhos:** `Space Grotesk`, `JetBrains Mono` ou `ui-sans-serif, system-ui` em caixa alta com tracking expandido (`letter-spacing: 0.05em`).
- **Corpo de Texto:** `Inter`, `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto` para leitura confortável e sem fadiga visual em artigos longos.
- **Códigos, Comandos & Badges:** `JetBrains Mono`, `Fira Code`, `Consolas`, `monospace`.

---

## 4. Componentes Canônicos de Hackerspace

1. **SpaceAPI Widget (Status da Porta):**
   - Indicador visual em tempo real no topo da página:
     - `[🟢 ESPAÇO ABERTO — Pode colar!]` ou `[🔴 ESPAÇO FECHADO — Noite de sono/código]`
   - Consome `/spaceapi.json` oficial padronizado pela especificação `spaceapi.io`.
2. **Badge Bar de Comunicação:**
   - Acesso rápido com visual terminal:
     - `[ 📡 IRC: #fundacaohs ]`
     - `[ ✈️ TELEGRAM: @fundacaohs ]`
     - `[ 📬 MAILING LIST ]`
     - `[ 📰 RSS FEED ]`
     - `[ 📚 WIKI ]`
3. **Banner de Transição & DNA:**
   - Destaque à migração histórica: **De São Paulo para Jaraguá do Sul / SC**.
   - Princípios: *Hardware Aberto, Software Livre, Gambiarra Criativa e Faça Você Mesmo (DIY)*.
4. **Feed de Notas de Bancada & Notícias:**
   - Entradas datadas em ordem cronológica reversa, tags temáticas (`#jaragua-do-sul`, `#hardware`, `#anuncios`, `#projetos`) e botão direto para o leitor RSS.

---

## 5. Logotipo & Marca (`fundacaohs.cc`)

- **Símbolo Canônico (Imutável):** Silhueta estilizada de **Isaac Asimov** (cabelo, costeletas e óculos) — arquivo vetorial oficial em [`assets/logo.svg`](../../assets/logo.svg) (origem histórica em `latex/Fundacao/img/asimov.svg` e `latex/Site/assets/logo.svg`). **Proibido substituir ou redesenhar o símbolo.**
- **Aplicação de Cores:**
  - Fundo claro (`#ffffff` / `#e6edf3`): silhueta preta (`#000000`).
  - Fundo escuro (`#080c10` / `#0f171e`): silhueta branca (`#e6edf3`) ou verde fósforo (`#00ff66`), mantendo os traços originais sem distorção.
- **Assinatura Textual:** `FUNDAÇÃO HS` / `[ FUNDAÇÃO HS ]` ou `fundacao:~$ hs`
- **Slogan:** *Cultura Hacker, Hardware Aberto & Gambiarra Criativa em Jaraguá do Sul.*
