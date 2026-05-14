---
name: barretos-design
description: Gera landing pages, peças de email, banners e qualquer UI dos produtos da GR Group (Barretos Country Thermas Park, GR Hotels, GR Ticket, GR Marketing) usando o design system aprovado. Acione quando o pedido envolver site de marca, página de campanha, template de email, peça promocional ou novo produto desse grupo. Cobre tokens (cores, tipografia, espaçamento), componentes (hero, cards, CTAs, header, footer), motion (reveal, parallax, title cascade) e variantes safe pra email. Compatível com Claude Code, Codex, ChatGPT e Gemini.
---

# Barretos Country / GR Group — Design System Skill

Sistema visual aprovado para todos os produtos digitais da **GR Group**: Barretos Country Thermas Park, GR Hotels, GR Marketing, GR Ticket. Use este documento como fonte única de verdade. Não invente fonte, cor ou animação fora do que está aqui.

## 1. Quando aplicar

Acione esta skill quando o usuário pedir:

- Landing page, página de campanha ou hotsite de qualquer marca GR Group
- Email marketing ou transacional (confirmação de compra, lembrete de visita, newsletter)
- Banner web, peça de redes sociais com texto sobre foto
- Nova feature dentro do GR Ticket, GR Hotels ou GR Marketing
- Página de produto, sobre, contato, FAQ da marca
- Componente isolado (botão, card, header) que vai aparecer numa peça da marca

**Não aplique quando** o pedido for backend puro, integração de API sem UI, ou produto que não pertence à GR Group.

## 2. Princípios (não-negociáveis)

1. **One operating system** — vitrine, painel interno, email e banner usam os mesmos tokens. Não fazer "tema separado" pra cada peça.
2. **Trust is visual** — números operacionais (preço, código de venda, data, total) em fonte mono com tabular-nums.
3. **Clarity beats decoration** — decoração só quando reforça hierarquia. Sol como acento humano, água como ambiente. Nada de glitter ou geometria gratuita.
4. **Sunlit contrast** — texto principal sempre ≥ 7:1 sobre superfície. Pensa em operadores trabalhando sob sol direto.
5. **Brazilian warmth** — neutros warm (hue 88 cream), acento sun, ambiente aqua. Sem roxo SaaS, sem ciano neon, sem dark cyberpunk.

## 3. Tokens

Todos em OKLCH (CSS moderno) com hex de referência. Em email use os hex.

### 3.1 Cor (tema claro padrão)

| Token | OKLCH | Hex | Uso |
|---|---|---|---|
| `--ink` | `oklch(28% 0.020 240)` | `#303A42` | Texto principal |
| `--ink-2` | `oklch(38% 0.018 240)` | `#4A5560` | Subtítulos |
| `--ink-soft` | `oklch(48% 0.014 235)` | `#677380` | Body text |
| `--muted` | `oklch(58% 0.012 232)` | `#869099` | Labels, helpers |
| `--paper` | `oklch(97.2% 0.018 88)` | `#FBF6E7` | Background página |
| `--surface` | `oklch(99.4% 0.006 88)` | `#FEFCF4` | Cards, painéis |
| `--surface-2` | `oklch(96.6% 0.014 88)` | `#F4EEDE` | Hover, divisórias |
| `--line` | `oklch(89% 0.012 88)` | `#E0D9C5` | Bordas |
| `--primary` | `oklch(46% 0.140 277)` | `#3f51b5` | CTA, focus, selected (indigo SóFalta) |
| `--primary-strong` | `oklch(38% 0.130 277)` | `#2D3D9F` | Hover do primary |
| `--primary-soft` | `oklch(94% 0.025 275)` | `#E8EAF6` | Soft backgrounds |
| `--aqua` | `oklch(50% 0.130 250)` | `#0C62AD` | Acento água |
| `--aqua-deep` | `oklch(36% 0.115 252)` | `#1E3A6B` | Header dark, footer |
| `--sun` | `oklch(76% 0.170 65)` | `#ff9800` | Badges, preços, hero accent |
| `--sun-strong` | `oklch(68% 0.190 55)` | `#E67E00` | Texto sobre fundo claro |
| `--green` | `oklch(55% 0.155 152)` | `#008e47` | Available, success (Barretos) |
| `--red` | `oklch(56% 0.180 24)` | `#DC4030` | Error, deny |
| `--on-primary` | `oklch(99% 0.004 220)` | `#FAFBFE` | Texto sobre primary |
| `--on-dark` | `oklch(98% 0.010 88)` | `#FAF5E6` | Texto sobre dark |
| `--on-sun` | `oklch(28% 0.080 50)` | `#5C3A12` | Texto sobre sun |

### 3.2 Tipografia

| Fonte | Origem | Uso |
|---|---|---|
| **Switzer** | https://fontshare.com/fonts/switzer | UI, body, headings (peso 500/600/700) |
| **Geist Mono** | https://fonts.google.com/specimen/Geist+Mono | Números operacionais, barcodes, preços, datas, códigos |

**Import (HTML head):**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://api.fontshare.com">
<link rel="stylesheet" href="https://api.fontshare.com/v2/css?f[]=switzer@400,500,600,700&display=swap">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Geist+Mono:wght@400;500;600&display=swap">
```

**Fallback stack:**
```
--font-ui:   'Switzer', -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
--font-mono: 'Geist Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
```

**Escala recomendada:**

| Tamanho | Contexto |
|---|---|
| `clamp(40px, 8.5vw, 110px)` | Hero h1 (cinematográfico) |
| `clamp(28px, 4vw, 44px)` | h2 de seção |
| `clamp(20px, 2.8vw, 30px)` | Welcome / editorial |
| `22 / 18 / 16 / 14 / 13 / 12 / 11 px` | Hierarquia padrão |

**Pesos**: 500 body, 600 subtítulos, 700 títulos/CTAs.
**Letter-spacing**: títulos `-0.02em` a `-0.045em` (mais negativo = maior).
**Números**: `font-variant-numeric: tabular-nums` sempre que for moeda, contagem ou ID.

### 3.3 Espaçamento

Escala 4/8 com tokens semânticos:

```css
--s-1: 4px;  --s-2: 8px;  --s-3: 12px; --s-4: 16px;
--s-5: 20px; --s-6: 24px; --s-7: 32px; --s-8: 40px;
```

Containers padrão:
- Workspace interno: `width: min(100%, 1080px); margin: 0 auto`
- Vitrine completa: `min(100%, 1120px)`
- Galeria mosaic: `min(100%, 1200px)`

### 3.4 Raio

```css
--r-xs: 6px;   /* chips, badges */
--r-sm: 10px;  /* inputs, botões */
--r-md: 12px;  /* cards de produto */
--r-lg: 16px;  /* painéis, hero, cards grandes */
--r-pill: 999px;  /* pills, ícones circulares */
```

### 3.5 Sombra

```css
--e-1: 0 1px 2px oklch(20% 0.04 70 / .04);                /* card passivo */
--e-2: 0 4px 14px oklch(20% 0.04 70 / .08);               /* hover, elevação */
--ring: 0 0 0 3px oklch(46% .14 277 / .18);               /* focus */
```

### 3.6 Motion

```css
--t-fast: 120ms cubic-bezier(.2,.7,.3,1);   /* hover, color */
```

Durações maiores para motion específico:
- Reveal entrada: `1100ms cubic-bezier(.16,.84,.32,1)`
- Title cascade: `1400ms cubic-bezier(.16,.84,.32,1)` com stagger `200/420/640ms`
- Marquee scroll: `36s linear infinite`
- Drawer slide-in: `260ms cubic-bezier(.2,.7,.3,1)`

**Regra**: toda animação respeita `@media (prefers-reduced-motion: reduce)`.

## 4. Padrões de motion

### 4.1 Reveal (entrada de seção via scroll)

```css
.reveal {
  opacity: 0;
  transform: translateY(72px) scale(0.96);
  transition: opacity 900ms cubic-bezier(.16,.84,.32,1),
              transform 1100ms cubic-bezier(.16,.84,.32,1);
  will-change: opacity, transform;
}
.reveal.is-revealed { opacity: 1; transform: translateY(0) scale(1); }
@media (prefers-reduced-motion: reduce) {
  .reveal { opacity: 1; transform: none; transition: none; }
}
```

**Trigger (JS):**
```js
const obs = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-revealed');
      obs.unobserve(entry.target);
    }
  });
}, { threshold: 0.18, rootMargin: '0px 0px -64px 0px' });
document.querySelectorAll('.reveal').forEach((el) => obs.observe(el));
```

Stagger entre items da mesma sequência: `style="transition-delay: 80ms"` por item (60–100ms entre eles).

### 4.2 Title cascade (h1 do hero, blur+scale+translate)

```html
<h1 class="story-hero-title">
  <span>Linha 1</span>
  <span>Linha 2</span>
  <span><em>Palavra-chave</em> linha 3</span>
</h1>
```

```css
.story-hero-title span {
  display: block;
  opacity: 0;
  transform: translateY(110px) scale(0.88);
  filter: blur(14px);
  animation: title-up 1400ms cubic-bezier(.16,.84,.32,1) forwards;
}
.story-hero-title span:nth-child(1) { animation-delay: 200ms; }
.story-hero-title span:nth-child(2) { animation-delay: 420ms; }
.story-hero-title span:nth-child(3) { animation-delay: 640ms; }
.story-hero-title em { font-style: italic; color: var(--sun); }

@keyframes title-up {
  0%   { opacity: 0; transform: translateY(110px) scale(0.88); filter: blur(14px); }
  60%  { opacity: 1; }
  100% { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
}
@media (prefers-reduced-motion: reduce) {
  .story-hero-title span { opacity: 1; transform: none; filter: none; animation: none; }
}
```

### 4.3 Parallax (bounded — nunca livre)

```js
function applyParallax(el, { intensity = 0.14, direction = 'up' } = {}) {
  const parent = el.parentElement;
  if (!parent || matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  const sign = direction === 'up' ? -1 : 1;
  let raf = 0;
  const update = () => {
    const rect = parent.getBoundingClientRect();
    const vh = innerHeight;
    const center = rect.top + rect.height / 2;
    const progress = (center - vh / 2) / (vh / 2 + rect.height / 2);
    const clamped = Math.max(-1, Math.min(1, progress));
    const offset = clamped * parent.offsetHeight * intensity * sign;
    el.style.transform = `translate3d(0, ${offset.toFixed(1)}px, 0)`;
  };
  update();
  addEventListener('scroll', () => { cancelAnimationFrame(raf); raf = requestAnimationFrame(update); }, { passive: true });
  addEventListener('resize', update);
}
```

**Markup:**
```html
<div class="parallax-tile" style="overflow:hidden">
  <div class="parallax-inner" style="height:130%; margin-top:-15%">
    <div class="photo" style="background:url(...) center/cover"></div>
  </div>
</div>
```

`intensity` máximo recomendado: `0.14`. Acima disso a foto sai do bounding em scroll rápido.

### 4.4 Hover lift

```css
.card { transition: transform 120ms cubic-bezier(.2,.7,.3,1), box-shadow 120ms; }
.card:hover { transform: translateY(-3px); box-shadow: var(--e-2); }
.card:hover .photo { transform: scale(1.04); }
```

### 4.5 Marquee horizontal (faixa de tags)

```html
<div class="marquee">
  <div class="marquee-track">
    <span>Tag 1</span><i>✺</i><span>Tag 2</span><i>✺</i>
    <!-- duplicar todas as tags para loop perfeito -->
    <span>Tag 1</span><i>✺</i><span>Tag 2</span><i>✺</i>
  </div>
</div>
```

```css
.marquee { overflow: hidden; }
.marquee-track {
  display: flex; align-items: center; gap: 28px;
  width: max-content;
  animation: marquee 36s linear infinite;
}
@keyframes marquee {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
```

### 4.6 Drawer slide-in (carrinho lateral)

```css
.drawer {
  position: fixed; top: 0; right: 0; bottom: 0;
  width: min(420px, 92vw);
  background: var(--surface);
  animation: slide-in 260ms cubic-bezier(.2,.7,.3,1);
}
.drawer-overlay {
  position: fixed; inset: 0;
  background: oklch(15% .02 240 / .42);
  backdrop-filter: blur(2px);
  animation: fade-in 200ms;
}
@keyframes slide-in { from { transform: translateX(100%); } to { transform: translateX(0); } }
@keyframes fade-in  { from { opacity: 0; } to { opacity: 1; } }
```

## 5. Componentes (HTML pronto)

### 5.1 CTA primário (pill com sombra colorida)

```html
<button class="cta-primary">Comprar ingresso →</button>
```
```css
.cta-primary {
  display: inline-flex; align-items: center; gap: 8px;
  min-height: 48px; padding: 0 22px;
  border: 0; border-radius: 999px;
  background: var(--primary); color: var(--on-primary);
  font-family: 'Switzer', system-ui; font-weight: 700; font-size: 14px;
  box-shadow: 0 12px 26px oklch(46% .14 277 / .30);
  transition: transform 120ms, background 120ms, box-shadow 120ms;
  cursor: pointer;
}
.cta-primary:hover { background: var(--primary-strong); transform: translateY(-1px); }
```

### 5.2 CTA glass (sobre foto escura)

```css
.cta-glass {
  display: inline-flex; align-items: center; gap: 8px;
  min-height: 48px; padding: 0 20px;
  border-radius: 999px;
  background: oklch(98% .005 80 / .14);
  color: var(--on-dark);
  border: 1px solid oklch(98% .005 80 / .26);
  backdrop-filter: blur(10px);
  font-weight: 600; font-size: 13px;
}
```

### 5.3 Card de produto

```html
<article class="product-card">
  <div class="product-art" style="background-image:url(...)">
    <span>Nome do produto</span>
    <b>Mais vendido</b> <!-- badge sun, opcional -->
  </div>
  <div class="product-copy">
    <h3>Combo Família</h3>
    <strong>R$ 169,90</strong>
    <p>2 adultos + 2 crianças até 12 anos.</p>
  </div>
  <button class="rules-link">Regras e condições</button>
  <button class="buy-outline">Comprar</button>
</article>
```
```css
.product-card {
  display: grid;
  grid-template-rows: 140px 1fr auto auto;
  border: 1px solid var(--line);
  background: var(--surface);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 120ms, box-shadow 120ms;
}
.product-card:hover { transform: translateY(-3px); box-shadow: var(--e-2); }
.product-art {
  position: relative;
  display: flex; align-items: flex-end;
  padding: 12px;
  background-size: cover; background-position: center;
  color: white;
}
.product-art::before {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(180deg, transparent 40%, rgba(20,30,40,.7));
}
.product-art span { position: relative; z-index: 1; font-weight: 700; font-size: 14px; }
.product-art b {
  position: absolute; top: 8px; right: 8px; z-index: 1;
  padding: 3px 9px; border-radius: 999px;
  background: var(--sun); color: var(--on-sun);
  font-size: 9px; font-weight: 700; text-transform: uppercase;
}
.product-copy { padding: 12px; display: grid; gap: 4px; }
.product-copy h3 { font-size: 14px; font-weight: 600; margin: 0; }
.product-copy strong {
  color: var(--sun-strong);
  font-family: 'Geist Mono', monospace;
  font-size: 17px; font-weight: 600;
  font-variant-numeric: tabular-nums;
}
.product-copy p { color: var(--ink-soft); font-size: 12px; margin: 0; }
```

### 5.4 Sticky header com glass + cart pill

```html
<header class="story-header">
  <div class="header-inner">
    <a class="brand"><span class="brand-mark">▲</span><strong>Brand</strong></a>
    <nav><a>Item 1</a><a>Item 2</a></nav>
    <button class="cart-pill">🛒 Carrinho <b>3</b></button>
  </div>
</header>
```
```css
.story-header {
  position: sticky; top: 0; z-index: 30;
  background: color-mix(in oklch, var(--surface) 92%, transparent);
  backdrop-filter: saturate(140%) blur(10px);
  border-bottom: 1px solid var(--line);
}
.header-inner {
  width: min(100%, 1120px); margin: 0 auto;
  padding: 12px 24px;
  display: grid; grid-template-columns: auto 1fr auto;
  align-items: center; gap: 20px;
}
.cart-pill {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 9px 16px 9px 14px;
  border: 0; border-radius: 999px;
  background: var(--primary); color: var(--on-primary);
  font-weight: 700; font-size: 13px;
  box-shadow: 0 4px 14px oklch(46% .14 277 / .26);
}
.cart-pill b {
  display: grid; place-items: center;
  min-width: 22px; height: 22px;
  background: var(--sun); color: var(--on-sun);
  border-radius: 999px;
  font-family: 'Geist Mono'; font-weight: 800; font-size: 11px;
  margin-left: 4px;
}
```

### 5.5 Hero full-bleed cinematográfico

```html
<section class="hero">
  <div class="hero-bg" style="background-image:url(...)"></div>
  <div class="hero-shade"></div>
  <div class="hero-inner">
    <div class="hero-rate">★ 4.9 <small>de visitantes</small></div>
    <h1 class="story-hero-title">
      <span>Um dia</span>
      <span>inteiro de</span>
      <span><em>águas</em> quentes</span>
    </h1>
    <p>Compre antecipado, sem fila, com barcode pronto pra catraca.</p>
    <div class="hero-actions">
      <button class="cta-primary">Comprar ingresso →</button>
      <button class="cta-glass">↓ Ingresso modelo</button>
    </div>
  </div>
  <a href="#next" class="hero-scroll">Role para começar <i></i></a>
</section>
```
```css
.hero {
  position: relative; isolation: isolate;
  min-height: clamp(560px, 80vh, 760px);
  overflow: hidden;
  color: var(--on-dark);
}
.hero-bg {
  position: absolute; inset: -10% 0; z-index: -1;
  background-size: cover; background-position: center;
}
.hero-shade {
  position: absolute; inset: 0; z-index: 0;
  background:
    linear-gradient(180deg, oklch(15% .02 240 / .15), oklch(15% .02 240 / .80)),
    linear-gradient(135deg, oklch(40% .12 277 / .35), transparent 60%);
}
.hero-inner {
  position: relative; z-index: 2;
  width: min(100%, 1120px); margin: 0 auto;
  padding: 32px 24px 40px;
  display: grid; align-content: end; gap: 16px;
}
.hero-rate {
  display: inline-flex; align-items: center; gap: 10px;
  width: max-content;
  padding: 6px 14px;
  border-radius: 999px;
  background: oklch(98% .005 80 / .14);
  border: 1px solid oklch(98% .005 80 / .22);
  backdrop-filter: blur(8px);
  color: var(--sun); font-family: 'Geist Mono'; font-weight: 600;
}
.hero-rate small { color: oklch(98% .005 80 / .85); font-size: 12px; }
```

### 5.6 Footer profissional (4 colunas)

```html
<footer class="story-footer">
  <div class="footer-grid">
    <div class="footer-col footer-brand-col">
      <div class="brandmark">
        <span class="brand-mark">▲</span><strong>Brand</strong>
      </div>
      <p>Tagline da marca em uma frase curta.</p>
    </div>
    <div class="footer-col">
      <span class="footer-label">Atendimento</span>
      <a class="footer-link">email@dominio.com</a>
      <a class="footer-link">(17) 0000-0000</a>
    </div>
    <div class="footer-col">
      <span class="footer-label">Endereço</span>
      <p>Endereço completo<br>Cidade · UF · CEP</p>
      <p class="footer-hours">Aberto das 10h às 17h</p>
    </div>
    <div class="footer-col">
      <span class="footer-label">Informações</span>
      <a class="footer-link">Política de trocas</a>
      <a class="footer-link">Regras de meia</a>
      <a class="footer-link">Perguntas frequentes</a>
    </div>
  </div>
  <div class="footer-bottom">
    <small>© 2026 GR Group · Todos os direitos reservados</small>
    <small><a>Termos</a> · <a>Privacidade</a> · <a>Cookies</a></small>
  </div>
</footer>
```
```css
.story-footer {
  padding: 32px 24px 16px;
  border-radius: 16px;
  background: var(--aqua-deep);
  color: oklch(98% .005 80 / .88);
}
.footer-grid {
  display: grid; grid-template-columns: 1.6fr repeat(3, 1fr);
  gap: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid oklch(98% .005 80 / .12);
}
.footer-label {
  display: block; margin-bottom: 4px;
  font-size: 10px; font-weight: 700;
  text-transform: uppercase; letter-spacing: 0.10em;
  color: oklch(98% .005 80 / .56);
}
.footer-link {
  display: inline-block; padding: 2px 0;
  color: oklch(98% .005 80 / .88);
  font-size: 13px; font-weight: 500;
  text-decoration: none;
}
.footer-link:hover { color: var(--on-dark); text-decoration: underline; text-underline-offset: 3px; }
.footer-bottom {
  display: flex; justify-content: space-between;
  flex-wrap: wrap; gap: 12px;
  padding-top: 16px;
}
@media (max-width: 720px) {
  .footer-grid { grid-template-columns: 1fr; gap: 16px; }
  .footer-bottom { flex-direction: column; align-items: flex-start; }
}
```

## 6. Layout patterns (landing page completa)

Ordem ideal de seções pra uma landing GR Group:

1. **Sticky header** (logo + nav central + cart/CTA pill direita)
2. **Hero full-bleed** (foto + rating + título cascade + sub + CTAs + scroll indicator + marquee na base)
3. **Welcome strip** (1 parágrafo editorial centralizado, max-width 880, fonte 20–30px)
4. **Stats trio** (3 números em mono grande, reveal staggered 80ms)
5. **Áreas / Atrações** (4 cards 3:4 com foto + título + tag, hover photo scale)
6. **Como funciona** (3 cards numerados com b mono colorido + título + parágrafo)
7. **Full-bleed strip** (foto 100vw 42vh com overlay + frase impactante)
8. **Galeria mosaic** (6 fotos em grid irregular spans, hover zoom)
9. **CTA bloco** (último convite para conversão)
10. **FAQ accordion** (5 perguntas usando `<details>`)
11. **Footer** (4 colunas como acima)

## 7. Variante email (HTML-safe)

Email NÃO suporta flexbox, grid, custom properties, animation, backdrop-filter na maioria dos clientes. Use:

- `<table>` para layout
- `style=""` inline em todos elementos
- Web-safe fonts ou Google Fonts via `<link>` (Outlook ignora — sempre tem fallback Arial/Georgia)
- Colors em hex
- Larguras fixas em pixels (max 600px)
- Sem JS, sem animação

**Boilerplate email** (use como ponto de partida):

```html
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width">
<title>{{ assunto }}</title>
</head>
<body style="margin:0;padding:0;background:#FBF6E7;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Arial,sans-serif;color:#303A42;">
  <center style="width:100%;background:#FBF6E7;padding:24px 0;">
    <table role="presentation" cellpadding="0" cellspacing="0" border="0" width="600" style="max-width:600px;width:100%;background:#FEFCF4;border-radius:16px;overflow:hidden;">
      <!-- HERO -->
      <tr>
        <td style="background:#1E3A6B;background-image:linear-gradient(135deg,#1E3A6B 0%,#3f51b5 100%);padding:32px 24px;color:#FAF5E6;">
          <p style="margin:0 0 8px;font-size:11px;font-weight:700;letter-spacing:.10em;text-transform:uppercase;opacity:.72;">{{ kicker }}</p>
          <h1 style="margin:0;font-size:30px;line-height:1.05;font-weight:700;letter-spacing:-0.03em;">{{ título }}</h1>
          <p style="margin:12px 0 0;font-size:15px;line-height:1.5;opacity:.85;">{{ subtítulo }}</p>
        </td>
      </tr>
      <!-- BODY -->
      <tr>
        <td style="padding:28px 28px 8px;">
          <p style="margin:0;font-size:15px;line-height:1.55;color:#4A5560;">{{ corpo }}</p>
        </td>
      </tr>
      <!-- CTA -->
      <tr>
        <td align="center" style="padding:20px 28px 28px;">
          <a href="{{ url }}" style="display:inline-block;padding:14px 26px;background:#3f51b5;color:#FAFBFE;font-weight:700;font-size:14px;border-radius:999px;text-decoration:none;">{{ CTA }} →</a>
        </td>
      </tr>
      <!-- DETALHE/RESUMO opcional (preço, código, data) -->
      <tr>
        <td style="padding:0 28px 28px;">
          <table role="presentation" cellpadding="0" cellspacing="0" width="100%" style="border:1px solid #E0D9C5;border-radius:12px;">
            <tr><td style="padding:12px 16px;border-bottom:1px solid #E0D9C5;font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:.08em;color:#869099;">Pedido</td></tr>
            <tr><td style="padding:12px 16px;font-family:Geist Mono,Menlo,monospace;font-size:14px;font-weight:600;color:#303A42;">{{ código }}</td></tr>
            <tr><td style="padding:12px 16px;border-top:1px solid #E0D9C5;font-size:13px;color:#677380;">{{ data }}</td></tr>
            <tr><td style="padding:12px 16px;border-top:1px solid #E0D9C5;font-family:Geist Mono,Menlo,monospace;font-size:20px;font-weight:600;color:#E67E00;">{{ total }}</td></tr>
          </table>
        </td>
      </tr>
      <!-- FOOTER -->
      <tr>
        <td style="background:#1E3A6B;padding:24px 28px;color:rgba(250,245,230,.78);font-size:12px;line-height:1.5;">
          <p style="margin:0 0 4px;font-weight:700;color:#FAF5E6;">Barretos Country Thermas Park</p>
          <p style="margin:0;">Av. Pedro Vicentini, 303 · Barretos/SP · CEP 14785-100</p>
          <p style="margin:8px 0 0;font-size:11px;color:rgba(250,245,230,.55);">© 2026 GR Group · <a href="#" style="color:rgba(250,245,230,.78);">Cancelar inscrição</a></p>
        </td>
      </tr>
    </table>
  </center>
</body>
</html>
```

**Mobile email**: largura é responsiva via `width:100%; max-width:600px` na tabela. Para tipografia mobile, usar `<style>` interno com `@media`:

```html
<style>
  @media (max-width: 600px) {
    h1 { font-size: 24px !important; }
    .cta { display:block !important; width:auto !important; }
  }
</style>
```

## 8. Imagens (Barretos Country)

CDN público do site oficial barretoscountry.com.br hospedado no Wix. Use o helper para gerar URL no tamanho que precisa:

```js
const cdn = (id, w, h, name) =>
  `https://static.wixstatic.com/media/${id}/v1/fill/w_${w},h_${h},al_c,q_85,enc_auto/${name}`;

// Exemplos:
const hero      = cdn('c3cda1_ede2967b3f95467daff335b0321110dc~mv2.jpg', 2000, 1100, 'hero.jpg');
const piscinas  = cdn('dd4b2b_6f153f29198943f1a939f0ec4b51dafa~mv2.jpg', 1200, 800, 'piscinas.jpg');
const fazenda   = cdn('6dce7a_862c8fac0d4644118e0b3d1c78fecefd~mv2.png', 1200, 800, 'fazendinha.png');
const dayuse    = cdn('6dce7a_c11a1b73d824483ab1efce609f5f4ef3~mv2.png', 1200, 800, 'dayuse.png');
const sacoCheio = cdn('c3cda1_a3d9dc669f604b65b8c27b1b6c7d93ef~mv2.jpg', 1200, 800, 'saco-cheio.jpg');
const conscienc = cdn('c3cda1_15fef59bb5bc4d04970d0913359423eb~mv2.jpg', 1200, 800, 'consciencia.jpg');
```

Para email, use o mesmo padrão mas com largura fixa adequada (600 ou 1200 retina). Não use background-image em email — use `<img>` com `width` e `style="display:block"`.

## 9. Anti-patterns (NÃO FAZER)

- Cor: roxo SaaS, ciano neon, dark cyberpunk, gradient text com `background-clip: text`, border-left/right colorido como faixa de destaque
- Fonte: Inter, DM Sans, Plus Jakarta, Fraunces, Playfair, JetBrains Mono (essas são defaults reconhecíveis de AI). Sempre Switzer + Geist Mono.
- Ícones: emoji como ícone estrutural (use Lucide ou SVG inline)
- Layout: cards-dentro-de-cards-dentro-de-cards, padding igual em tudo (sem rítmo), centralizar tudo (esquerda alinhado é mais designed)
- Motion: bounce/elastic easings (datado), animar width/height (use transform), animation só decorativa sem reforço de hierarquia
- Botões: pílulas gigantes em retângulo para links secundários (use texto sublinhado no hover)
- Email: linkar fonte sem fallback Arial/Georgia, usar dark mode invertido, background-image (boqueado em Outlook)

## 10. Checklist final (antes de entregar)

- [ ] Cores vêm dos tokens (não tem hex hardcoded fora deste documento)
- [ ] Switzer + Geist Mono carregados; nenhuma fonte default da blocklist
- [ ] Números em Geist Mono com tabular-nums
- [ ] Toda animação respeita `prefers-reduced-motion`
- [ ] Contraste texto principal ≥ 7:1; secundário ≥ 4.5:1
- [ ] Focus visible em todos interativos (use `--ring`)
- [ ] Touch targets ≥ 44px em mobile
- [ ] Mobile: testar em 375px (iPhone SE) e 414px (iPhone Plus)
- [ ] Email: testar em modo claro e escuro do Gmail/Outlook web
- [ ] Não há roxo, ciano neon, ou gradient text
- [ ] Links secundários são texto, não botões retangulares grandes
- [ ] Hover em cards faz translateY(-3px) + photo scale(1.04)
- [ ] Reveal staggered nos itens de uma mesma sequência (60–100ms entre cada)

## 11. Como usar esta skill por plataforma

**Claude Code**
Coloque a pasta `skills/barretos-design/` no projeto (já está aqui em `C:\Marco\Apps\GR TICKET\skills\barretos-design`) ou copie para `~/.claude/skills/barretos-design/` para uso global. Quando o usuário pedir landing/email/UI da GR Group, abra `SKILL.md` antes de gerar código.

**Codex CLI**
Mantenha este arquivo como `AGENTS.md` na raiz do projeto, ou referencie no system prompt com `@skill barretos-design`. O frontmatter YAML é ignorado, o markdown é lido na íntegra.

**Gemini CLI**
Coloque em `~/.gemini/skills/barretos-design/SKILL.md` e ative com `activate_skill barretos-design`. Gemini lê a description do frontmatter.

**ChatGPT (Custom GPT ou Project)**
Cole o conteúdo completo deste arquivo no campo "Instructions" de um Custom GPT, ou anexe como knowledge file num Projects. Para conversas one-off, cole no início da conversa antes do pedido.

**Como prompt rápido (qualquer LLM):**
> "Use o design system da GR Group conforme `skills/barretos-design/SKILL.md`. Gere [tipo de peça] usando os tokens, componentes e padrões de motion definidos lá. Respeite a checklist da seção 10."

## 12. Atualizações desta skill

Quando o usuário aprovar mudanças no GR Ticket que afetem o sistema visual, atualizar:

1. `DESIGN_SYSTEM.md` na raiz do projeto
2. Este arquivo (`skills/barretos-design/SKILL.md`)
3. Templates em `skills/barretos-design/email-template.html` e `landing-template.html`
4. Versão no rodapé (semântica `MAJOR.MINOR`)

**Versão atual:** 1.0 · Última atualização: maio 2026 · Mantenedor: GR Group.
