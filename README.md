<p align="center">
  <img src="prints/logo-agile.png" alt="Ágile by Web Wild" width="320">
</p>

<h1 align="center">Ágile by Web Wild — agendamento + CRM para lojas de veículos</h1>

<p align="center">
  <strong>Um produto da Web Wild — webwild.com.br</strong><br><strong>O cliente vê o carro no Instagram, abre o link da loja e agenda a visita
  direto com um vendedor, num horário livre.</strong><br>
  Sem lotar a loja. Com o vendedor já preparado.
</p>

<p align="center">
  <a href="https://nexcrm.cloud"><img src="https://img.shields.io/badge/site-nexcrm.cloud-0b5fff?style=for-the-badge" alt="Site no ar"></a>
  <a href="https://nexcrm.cloud/assinar"><img src="https://img.shields.io/badge/testar-7_dias_gr%C3%A1tis-16a34a?style=for-the-badge" alt="7 dias grátis"></a>
  <a href="https://www.instagram.com/webwild.com.br/"><img src="https://img.shields.io/badge/Instagram-%40webwild.com.br-e1306c?style=for-the-badge" alt="Instagram"></a>
</p>

<p align="center">
  <img src="prints/01-home.jpg" alt="Ágile by Web Wild — home: venda seu veículo com horário marcado" width="860">
</p>

> **Este repositório é a vitrine pública do projeto.** O código-fonte completo
> é privado. Aqui você encontra a apresentação, as telas reais do sistema no ar
> e a arquitetura em alto nível — sem código funcional, sem configurações e
> sem nenhum segredo.

---

## O problema

Loja de carros e motos vende pelo Instagram e pelo WhatsApp, mas o atendimento
é uma bagunça organizada na base da conversa solta:

- O cliente chama no direct, demora pra responder e esfria.
- Todo mundo aparece no mesmo horário, a loja lota e ninguém é bem atendido.
- O vendedor não sabe quem vem, pra ver qual carro, nem a que horas.
- O estoque vive em planilha, foto no celular e anúncio esquecido.
- Não existe um link único e profissional da loja pra colocar na bio.

## A solução

A **Ágile by Web Wild** é um sistema white-label de **agendamento + CRM** feito só para
lojas de veículos. Cada loja ganha a sua própria vitrine online, com o nome,
a logo e as cores dela, e um painel completo pra gerenciar tudo:

1. O cliente encontra o veículo (Instagram, link da bio, busca).
2. Abre a página da loja ou do veículo e escolhe **vendedor, dia e horário livre**.
3. Agenda em segundos e confirma pelo **WhatsApp**.
4. O vendedor chega no horário sabendo quem é o cliente e qual carro ele quer ver.
5. O dono acompanha agenda, clientes, estoque e métricas num painel só.

**Modelo comercial:** 7 dias grátis, sem cartão. Depois **R$ 159/mês, sem
fidelidade**, cobrado via Asaas (Pix, boleto ou cartão).

---

## O sistema no ar — prints reais, na ordem de uso

> Telas capturadas do sistema publicado em [nexcrm.cloud](https://nexcrm.cloud),
> do primeiro contato do cliente até a gestão da loja.

### 1. Home — a promessa em uma tela

O lojista entende em segundos: o cliente sai do Instagram, escolhe o carro
e agenda a visita com horário marcado — sem sumir no WhatsApp, sem loja lotada.

![Home da Ágile by Web Wild](prints/01-home.jpg)

*Home: proposta, chamada para testar 7 dias grátis e o painel ao lado do celular do cliente.*

### 2. Painel completo — sua loja no painel, seu cliente no celular

A seção que resume o produto: a loja acompanha agenda, leads e estoque no
computador; o cliente marca a visita em segundos pelo link da bio.

![Seção painel completo](prints/02-painel.jpg)

*Painel completo: agendamento confirmado, veículo, vendedor preparado e link curto da loja numa composição só.*

### 3. Explorar — o cliente encontra o veículo

Marketplace multi-loja com busca e filtros (modelo, tipo, loja, preço, ano):
o cliente compara, simula a parcela e já agenda com horário garantido.

![Explorar veículos](prints/03-explorar.jpg)

*Explorar: busca entre todas as lojas ativas da plataforma.*

### 4. Página da loja — a vitrine white-label

Cada loja tem sua página com nome, endereço e ações diretas: WhatsApp da
loja, avaliação do usado na troca, link curto e compartilhamento.

![Página da loja](prints/04-loja.jpg)

*Vitrine da loja: identidade própria, contato e avaliação do usado sem sair da página.*

### 5. Página do veículo — preço claro, decisão fácil

Foto grande, preço e simulação de parcela logo de cara, com os botões de
agendar visita/test ride e chamar no WhatsApp.

![Página do veículo](prints/05-veiculo.jpg)

*Veículo: foto, preço, parcela simulada e agendamento direto com o vendedor.*

### 6. Assinar — cadastro em minutos, 7 dias grátis

O lojista cria a conta sem cartão (inclusive com login Google), testa tudo
por 7 dias e só depois assina: R$ 159/mês, sem fidelidade.

![Página de assinatura](prints/06-assinar.jpg)

*Assinar: trial sem cartão, pagamento via Asaas e cancelamento sem multa.*

### 7. Dashboard — o dia da loja numa tela

Ao entrar, o dono vê a agenda de hoje, os atendimentos e o banner vivo do
sistema, com navegação de app no celular e assistente integrado.

![Dashboard da loja](prints/07-dashboard.jpg)

*Dashboard: agenda do dia, atendimentos e atalhos — pensado como app, tema claro/escuro.*

### 8. CRM profissional — clientes e produtos sem planilha

Quem já chamou a loja e o que ela tem pra vender, num lugar só: busca por
cliente, WhatsApp ou veículo de interesse, com ficha e contato direto.

![CRM profissional](prints/08-crm.jpg)

*CRM: clientes derivados de agendamentos e avaliações reais, isolados por loja.*

---

## Funcionalidades

### Loja pública (white-label)
- Página própria da loja com logo, nome e cor da loja — discreto "powered by Ágile by Web Wild"
- Catálogo de veículos com busca, filtros e paginação
- Página do veículo: galeria, ficha técnica, simulador de financiamento,
  compartilhamento, WhatsApp e veículos semelhantes
- Marketplace multi-loja (`/explorar`) com busca entre todas as lojas ativas
- Avaliação do veículo do cliente na troca (lead direto no painel)
- Agendamento por vendedor/dia/horário com trava anti-dupla-reserva

### Painel da loja
- **Dashboard** com KPIs reais, próximos atendimentos e gráfico de 7 dias
- **CRM profissional**: Clientes (derivados de agendamentos e avaliações reais)
  e Produtos (estoque real da loja), sempre isolados por loja
- **Agenda** completa por vendedor, com horários e dias de atendimento
- **Vendedores** com avatar padrão, horários próprios e link individual
- **Minha loja**: editor da vitrine (nome, logo, cor, WhatsApp, cidade)
- **Encurtador próprio**: links curtos no domínio da plataforma
  (`i.nexcrm.cloud/<código>`) para loja, veículo, vendedor e links livres
- **Assistir canais (TV)**: player HLS interno para lista M3U de canais abertos
  do próprio lojista, com busca e grupos
- **Assinatura**: trial, fatura e status da cobrança no próprio painel
- Tema claro/escuro, menu recolhível e experiência mobile de app (PWA instalável)

### Plataforma (admin Ágile by Web Wild)
- Master com lojas, MRR, trial e status de pagamento
- Integrações: Asaas, login social, analytics — segredos criptografados,
  nunca exibidos inteiros
- Analytics interno agregado (sem IP, sem cookie de rastreio)
- Backup do banco pelo painel (só plataforma, com CSRF e rate limit)
- Limpeza de cache e ferramentas de operação

### Conta e cobrança
- Cadastro com verificação de e-mail por código (hash, expiração, tentativas limitadas)
- **Login com Google e Facebook** (OAuth 2.0 de verdade: PKCE, nonce,
  validação de assinatura do `id_token`, `debug_token` + `appsecret_proof`)
- Trial de 7 dias que só começa após a confirmação da conta
- Assinatura via **Asaas**: Pix, boleto ou cartão, webhook idempotente,
  pausa automática da vitrine em caso de inadimplência (dados preservados)

---

## Arquitetura

Stack enxuta, feita pra rodar rápido até em hospedagem compartilhada —
sem framework pesado, sem build obrigatório, sem dependência desnecessária.

| Camada | Tecnologia |
|---|---|
| Backend | **PHP** puro (procedural organizado por módulos), PDO com prepared statements |
| Banco | **MySQL/MariaDB** (InnoDB, utf8mb4), transações onde importa |
| Frontend | **HTML/CSS/JS** próprios, fonte Inter self-hosted, GSAP só na home |
| Imagens | **WebP** com variantes responsivas, lazy loading fora do LCP |
| PWA | Manifest + service worker (nunca cacheia admin/POST/API) |
| Pagamentos | **Asaas** (assinatura + webhook assinado) |
| Login social | **Google** e **Facebook** OAuth 2.0 server-side, sem SDK |
| E-mail | SMTP autenticado próprio, SPF/DKIM/DMARC |
| Vídeo/TV | HLS (hls.js) direto do navegador pra fonte, sem proxy |
| SEO | Sitemap dinâmico, robots, Open Graph, JSON-LD, Search Console |
| Analytics | Contador interno agregado + GA4 opcional com consentimento |

### Estrutura conceitual

```
/
├── index.php            # home institucional
├── explorar.php         # marketplace multi-loja
├── loja.php             # vitrine white-label da loja
├── veiculo.php          # página do veículo
├── agendar.php          # agendamento cliente → vendedor
├── avaliar.php          # avaliação de troca
├── assinar.php          # cadastro + trial
├── auth.php             # login social (Google/Facebook)
├── admin/               # painel: dashboard, agenda, CRM, TV,
│                        # encurtador, master, integrações, backup
├── api/                 # horários e eventos (JSON)
├── i/                   # resolvedor de links curtos
├── includes/            # módulos: db, segurança, e-mail, Asaas,
│                        # social, SEO, analytics, encurtador, TV
└── assets/              # CSS/JS/WebP versionados (?v=N)
```

> Estrutura ilustrativa da organização do projeto. O código-fonte em si
> não é publicado neste repositório.

### Decisões de engenharia que importam

- **Anti-dupla-reserva de verdade**: agendamento dentro de transação com
  `SELECT ... FOR UPDATE` — dois clientes não pegam o mesmo horário.
- **Isolamento multi-loja**: toda consulta do painel é escopada pela loja
  logada; auditoria de IDOR feita rota a rota.
- **Segredos fora do código**: chaves de API e secrets OAuth ficam
  criptografados (AES-256-GCM) fora do alcance web, exibidos só pelos
  últimos 4 caracteres.
- **Formulários públicos sem depender de cookie de sessão**: token HMAC
  com segredo do servidor (funciona até no webview do Instagram), honeypot
  e rate limit que só conta criações reais.
- **Performance em hospedagem grátis**: assets versionados imutáveis,
  compressão, CSS minificado no pacote, JS com `defer`, imagens no tamanho
  certo e zero cache de conteúdo logado.
- **Deploy disciplinado**: build e teste fora da produção, pacote fechado,
  upload, extração e verificação pública — config e uploads de produção
  nunca são sobrescritos.

---

## Segurança

Auditoria completa do sistema (0 críticos encontrados) e hardening aplicado:

- Headers de segurança e **CSP por rota** (admin/auth/API sem CDN;
  API/webhook com `default-src 'none'`)
- Sessão `HttpOnly`/`SameSite`/`Secure`, timeout de inatividade, regeneração
  no login, logout só via POST + CSRF
- **CSRF em todos os POST** do painel, com checagem de Origin/Referer
- Prepared statements em tudo, escape consistente na saída (XSS)
- Rate limit em login, cadastro, login social, API e webhook
  (com anti-spraying de senha)
- Upload de logo validado por MIME real, tamanho limitado, nome aleatório,
  sem execução de PHP na pasta de uploads, sem SVG
- Webhook de pagamento fail-closed: token com `hash_equals`, allowlist,
  limite de tamanho e idempotência por evento
- Encurtador sem open redirect, sem host privado/loop, códigos aleatórios
- Importação de lista TV com anti-SSRF (IP fixado, anti-rebinding)
- Erros personalizados (400–503) sem vazar detalhe interno
- HTTPS sempre, HSTS, arquivos sensíveis bloqueados no servidor web
- **LGPD**: páginas de privacidade, termos e cookies; banner de
  consentimento antes de qualquer medição externa; analytics interno
  sem dado pessoal

## SEO e analytics

- Title/description únicos por página pública, canonical limpa,
  Open Graph/Twitter completos, `hreflang` pt-BR
- **JSON-LD**: Organization, SoftwareApplication, FAQ, AutoDealer (loja)
  e Car/Motorcycle (veículo) — só com dados reais, sem avaliação inventada
- `sitemap.xml` dinâmico (lojas ativas + veículos disponíveis) e
  `robots.txt` bloqueando admin/auth/API/webhook
- Google Search Console verificado, sitemap enviado e processado
- Analytics interno diário agregado + **GA4 opcional** (só carrega com
  ID configurado **e** consentimento do visitante)

---

## Como rodar (alto nível)

O sistema roda em qualquer hospedagem **PHP + MySQL** comum:

1. Subir os arquivos para o diretório público do domínio.
2. Criar o banco MySQL e o usuário dedicado.
3. Preencher a configuração local (banco, domínio, e-mail) — nunca versionada.
4. Apontar o subdomínio de links curtos para a pasta do resolvedor.
5. Configurar SMTP autenticado (SPF/DKIM/DMARC) para os e-mails do sistema.
6. No painel de integrações: chave do Asaas, credenciais Google/Facebook
   e, se quiser, GA4/Search Console.

Sem Composer, sem Node, sem build: o pacote publicado já vai pronto.

---

## Roadmap honesto

- [x] Vitrine white-label + catálogo + agendamento anti-dupla-reserva
- [x] Painel completo: dashboard, agenda, CRM, vendedores, encurtador
- [x] Trial de 7 dias + assinatura Asaas + webhook idempotente
- [x] Login com Google (publicado) e Facebook (em configuração)
- [x] SEO técnico, Search Console, analytics interno e GA4 opcional
- [x] Auditoria de segurança + hardening + backup pelo painel
- [x] Player de TV (HLS) para lista de canais abertos do lojista
- [ ] Cloudflare (CDN) na frente da hospedagem
- [ ] 2FA (TOTP) para a conta da plataforma
- [ ] Migração para VPS quando a base de lojas pedir
- [ ] App nas lojas (Google Play) — horizonte 2027
- [ ] Domínio próprio definitivo da marca Ágile by Web Wild

## Status

Sistema **no ar e em evolução contínua**, construído em ciclos curtos de
versão com teste antes de cada publicação. A Ágile by Web Wild é uma empresa nova,
buscando as primeiras lojas parceiras — sem número inventado, sem cliente
fictício: o que você vê aqui é o sistema real funcionando.

---

## Experimentar

- **Site:** https://nexcrm.cloud
- **Testar 7 dias grátis:** https://nexcrm.cloud/assinar
- **Explorar lojas:** https://nexcrm.cloud/explorar
- **Instagram:** [@webwild.com.br](https://www.instagram.com/webwild.com.br/)
- **Contato:** dantoswallysson@gmail.com

<p align="center"><em>Sua loja no painel. Seu cliente no celular.</em></p>


---

## A união: Web Wild + Ágile + W3D

A Ágile é a peça que **opera** dentro do ecossistema da Web Wild:

| Produto | Papel | Onde vive |
|---|---|---|
| **Web Wild** | **Cria** — sites e sistemas para negócios locais | [webwild.com.br](https://webwild.com.br) · [github.com/waissow/webwild](https://github.com/waissow/webwild) |
| **Ágile by Web Wild** | **Opera** — agendamento + CRM para lojas de veículos | [nexcrm.cloud](https://nexcrm.cloud) · este repositório |
| **W3D by Web Wild** | **Pensa junto** — a IA própria da Web Wild (beta) | [github.com/waissow/w3d](https://github.com/waissow/w3d) |

O cliente descobre a loja pelo site da **Web Wild**, agenda e é atendido pela **Ágile**, e o dono decide melhor com a **W3D** — texto do anúncio, mensagem no WhatsApp, resposta pra objeção e ideia da próxima campanha.

**Web Wild cria. Ágile opera. W3D pensa junto.**
