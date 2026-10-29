# Infraestrutura & Hospedagem na Cloudflare — `fundacaohs.cc`

> Como o domínio `fundacaohs.cc` já está sob gestão da Cloudflare, podemos utilizar o ecossistema completo de borda (Edge) gratuito, ultra-rápido e com zero manutenção de servidores.

---

## 🚀 1. Hospedagem via Cloudflare Pages

O site `fundacaohs.cc` é estático, leve e ultra-rápido, ideal para o **Cloudflare Pages**:
- **Custo:** R$ 0 / mês (tier gratuito generoso).
- **Rede:** Servido diretamente de centenas de data centers ao redor do mundo (incluindo Brasil: São Paulo, Rio, Porto Alegre, Curitiba, etc.).
- **Deploy Automático:** Conectado ao repositório GitHub (`FundacaoHS/fundacaohs`) — cada commit na branch `master` faz build e deploy instantâneo em menos de 10 segundos.
- **SSL/TLS:** Certificado gerenciado automaticamente e renovado sem intervenção manual.

### Como Conectar o Cloudflare Pages ao GitHub:
1. Acesse o painel da Cloudflare -> **Compute (Workers & Pages)** -> **Pages** -> **Create a project**.
2. Selecione **Connect to Git** e autorize a organização **FundacaoHS**.
3. Selecione o repositório `fundacaohs`.
4. Configuração de Build:
   - **Framework preset:** `None`
   - **Build command:** *(deixar vazio)*
   - **Build output directory:** `/` (ou a raiz do repo onde reside o `index.html`)
5. Clique em **Save and Deploy**.
6. Em **Custom Domains**, vincule:
   - `fundacaohs.cc`
   - `www.fundacaohs.cc`

---

## 📧 2. Cloudflare Email Routing (E-mails Institucionais Gratuitos)

Sem precisar pagar servidores de e-mail (como Google Workspace ou Protonmail) para as caixas de recepção:
1. No painel do domínio `fundacaohs.cc` na Cloudflare, vá em **Email** -> **Email Routing**.
2. Habilite o serviço (a Cloudflare configura os registros MX e TXT SPF automaticamente no seu DNS).
3. Crie as regras de encaminhamento (Custom Addresses):
   - `contato@fundacaohs.cc` -> encaminha para `leandro.recebe@gmail.com`
   - `social@fundacaohs.cc` -> encaminha para `leandro.recebe@gmail.com` (para cadastrar Instagram, YouTube, X, Facebook)
   - `newsletter@fundacaohs.cc` -> encaminha para `leandro.recebe@gmail.com`
   - `abuse@fundacaohs.cc` / `noc@fundacaohs.cc` -> encaminha para `leandro.recebe@gmail.com`

---

## 🔒 3. Recomendações de Segurança no Painel Cloudflare

- **SSL/TLS:** Modo **Full (Strict)**.
- **Edge Certificates:** Ativar **Always Use HTTPS** e **Automatic HTTPS Rewrites**.
- **Mínimo TLS:** TLS 1.3 (e habilitar suporte a **0-RTT** e **HTTP/3 QUIC**).
- **Segurança (WAF):**
  - Ativar **Bot Fight Mode** para bloquear scrapers maliciosos.
  - Rate limiting básico para proteção contra DoS.
- **Cloudflare Web Analytics:** Ativar (análise de acessos sem cookies, 100% aderente à LGPD/GDPR sem necessidade de pop-up de cookies).
