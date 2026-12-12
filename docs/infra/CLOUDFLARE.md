# Infraestrutura & Hospedagem na Cloudflare — `fundacaohs.cc`

> Como o domínio `fundacaohs.cc` já está sob gestão da Cloudflare, podemos utilizar o ecossistema completo de borda (Edge) gratuito, ultra-rápido e com zero manutenção de servidores.

---

## 🚀 1. Hospedagem via Cloudflare Pages

O site `fundacaohs.cc` é estático e é servido pelo **Cloudflare Pages** (projeto `fundacaohs`, conta `Leandro.recebe@gmail.com`, production branch `main`).
- **Custo:** R$ 0 / mês (tier gratuito).
- **Rede:** servido da borda da Cloudflare (CDN global, incluindo Brasil).
- **SSL/TLS:** certificado gerenciado e renovado automaticamente.
- **Domínios custom:** `fundacaohs.cc`, `www.fundacaohs.cc` e `fundacaohs.org` apontam (CNAME proxied) para `fundacaohs.pages.dev`.

### Deploy (upload direto — SEM build automático de Git)
> **Estado real (2026-12-12):** o deploy é **manual por upload direto** (Wrangler). **Não** existe conexão Git/CI nem build automático — a versão anterior desta doc descrevia um fluxo "Connect to Git" que nunca foi ativado.

A partir da raiz do repositório:
1. Monte o diretório estático do site (somente os arquivos servidos; sem `docs/` e `TODO.md`).
2. Publique com o Wrangler, autenticando pelo token do cofre:
   ```bash
   npx wrangler pages deploy <dir> --project-name fundacaohs --branch main
   ```
   - Token da API: `pass:services/cloudflare/pages-token` (escopos: Pages Write; DNS Write + Zone Read de `fundacaohs.cc` e `fundacaohs.org`).
   - Injete o token como `CLOUDFLARE_API_TOKEN` via `iam-secret.sh exec` / `pass` — nunca em texto claro.

**Histórico:** o site já esteve no **GitHub Pages** (repo `FundacaoHS/Site`, branch `gh-pages`, IPs `185.199.108-111.153`). Em 2026-12-12 migrou para Cloudflare Pages (corte de DNS dos A/CNAME do GitHub para `fundacaohs.pages.dev`, e-mail routing preservado). O Pages do GitHub ficou órfão (o GitHub não permite desativá-lo via API nesse repo; remover pelo painel se desejado).
**Pendência opcional:** automatizar o deploy via GitHub Actions no push para `master`.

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
