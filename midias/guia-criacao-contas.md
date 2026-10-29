# Guia de Criação de Contas do Zero — Fundação HS

> **Objetivo:** Estabelecer a presença oficial da Fundação HS nas redes com padronização rigorosa de handle, bios, e-mails de segurança e links.
> **Domínio Base:** `fundacaohs.cc` (gerenciado na Cloudflare)

---

## 🔑 1. Pré-Requisito: E-mail Institucional Unificado

Antes de cadastrar as contas, utilize o **Cloudflare Email Routing** no painel do domínio `fundacaohs.cc`:
- Criar alias: `social@fundacaohs.cc` ou `contato@fundacaohs.cc`
- Encaminhar para: seu e-mail principal (ex.: `leandro.recebe@gmail.com`)
- **Vantagem:** Todas as contas ficam vinculadas ao domínio próprio da fundação, centralizadas e protegidas por 2FA/pass.

---

## 📋 2. Matriz de Identidade para Criação das Contas

| Rede | Handle Alvo | Nome de Exibição | Categoria | Link da Bio |
| :--- | :--- | :--- | :--- | :--- |
| **Instagram** | `@fundacaohs` | Fundação HS · Hackerspace | Centro Comunitário / Ciência e Tecnologia | `https://fundacaohs.cc` |
| **YouTube** | `@FundacaoHS` | Fundação HS | Ciência e Tecnologia | `https://fundacaohs.cc` |
| **X (Twitter)** | `@FundacaoHS` | Fundação HS | Ciência e Tecnologia | `https://fundacaohs.cc` |
| **Facebook** | `FundacaoHS` | Fundação HS | Organização Comunitária | `https://fundacaohs.cc` |
| **Telegram** | `@fundacaohs` | Fundação HS (Oficial) | Canal Público | `https://fundacaohs.cc` |

---

## 📝 3. Textos Exatos de Bio (Copiar e Colar)

### 📸 Instagram (`@fundacaohs`)
```
Fundação HS ⚡ Hackerspace
Hardware Aberto • Software Livre • Eletrônica • Do-ocracy
De SP para Jaraguá do Sul / SC 📍
Quebrando e remontando o mundo.
👇 Conheça nosso laboratório e projetos
fundacaohs.cc
```

### 🐦 X / Twitter (`@FundacaoHS`)
```
Hackerspace comunitário e independente. Hardware aberto, eletrônica, Unix/Linux e cultura maker. De São Paulo para Jaraguá do Sul / SC. 📍 fundacaohs.cc
```

### ▶️ YouTube (`@FundacaoHS`)
```
Canal oficial da Fundação HS, hackerspace de Jaraguá do Sul / Santa Catarina.
Aqui compartilhamos vídeos práticos de bancada, soldagem SMD, montagem de placas e PCBs, automação, projetos com microcontroladores (ESP32, RP2040), software livre e a evolução física do nosso laboratório.

Princípio norteador: Do-ocracy — quem faz, decide.
Site oficial: https://fundacaohs.cc
Canal IRC: #fundacaohs na Libera.Chat
Telegram: https://t.me/fundacaohs
```

### 👥 Facebook (`FundacaoHS`)
```
A Fundação HS é um hackerspace comunitário e independente, agora instalado em Jaraguá do Sul / SC. Nosso laboratório reúne bancadas de eletrônica, estações de solda, prototipagem rápida e desenvolvimento de software livre. Espaço aberto para quem quer aprender, ensinar e construir tecnologia na prática.
```

---

## 🛡️ 4. Diretrizes de Segurança (IAM & 2FA)

1. **Senha:** Gerar senhas de alta entropia (32+ caracteres) e armazenar diretamente no cofre `pass`:
   ```bash
   pass insert services/instagram.com/fundacaohs
   pass insert services/x.com/fundacaohs
   pass insert services/youtube.com/fundacaohs
   pass insert services/facebook.com/fundacaohs
   ```
2. **2FA Obrigatório:** Ativar autenticação de dois fatores (TOTP via app autenticador) em todas as contas logo após a criação e salvar a chave seed no `pass otp`.
