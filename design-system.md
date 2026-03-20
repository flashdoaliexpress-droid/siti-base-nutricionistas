# Design System — Emanuel Moraes Personal Trainer

> Documento de referência extraído do site institucional (`index.html` + `css/style.css`).

---

## 1. Tokens de Cor

| Token CSS | Valor | Uso |
|---|---|---|
| `--white` | `#FFFFFF` | Texto primário, ícones, bordas de destaque |
| `--black` | `#000000` | (reservado) |
| `--bg` | `#3A000F` | Fundo padrão de todas as seções |
| `--bg-dark` | `#2A0009` | Fundo do footer |
| `--wine` | `#64011E` | Cor de marca (vinho/bordo) |
| `--wine-alpha` | `rgba(255,255,255,0.12)` | Badges e métricas em cards |
| `--gray-border` | `rgba(255,255,255,0.15)` | Bordas de cards, separadores |
| `--gray-text` | `rgba(255,255,255,0.75)` | Texto secundário / corpo |
| `--gray-light` | `rgba(255,255,255,0.50)` | Texto terciário / labels |

### Cor de acento tipográfico

| Token inline | Valor | Uso |
|---|---|---|
| `.hero__title-accent` | `#E8A0B0` | Rosa-nude para destaque no título do Hero |

---

## 2. Tipografia

### Famílias de fonte

| Token CSS | Fonte | Fallback | Uso |
|---|---|---|---|
| `--serif` | `Playfair Display` | `Georgia, serif` | Títulos de seções (`h1`, `h2`, `h3` em cards) |
| `--sans` | `Montserrat` | `system-ui, sans-serif` | Corpo, nav, botões, labels |

### Escala tipográfica

| Elemento / Classe | Fonte | Tamanho | Peso | Observações |
|---|---|---|---|---|
| `body` | sans | `16px` | 400 | `line-height: 1.7` |
| `.hero__title` | serif | `clamp(2.4rem, 6vw, 4rem)` | 900 | `letter-spacing: -0.01em`, `line-height: 1.08` |
| `.section-title` | serif | `clamp(1.75rem, 5vw, 2.8rem)` | 700 | `line-height: 1.18` |
| `.parceria__title` | serif | `clamp(1.75rem, 4vw, 2.6rem)` | 700 | `line-height: 1.2` |
| `.servico-card__title` | serif | `1.15rem` | 700 | `line-height: 1.3` |
| `.plano-card__title` | serif | `1.5rem` | 700 | — |
| `.section-desc` | sans | `1rem` | 400 | `line-height: 1.85`, cor `--gray-text` |
| `.hero__subtitle` | sans | `1rem` | 400 | `line-height: 1.85` |
| `.eyebrow` | sans | `0.7rem` | 700 | `letter-spacing: 0.22em`, uppercase |
| `.hero__eyebrow` | sans | `0.68rem` | 700 | `letter-spacing: 0.25em`, uppercase |
| `.nav__link` | sans | `0.85rem` | 500 | — |
| `.btn` | sans | `0.88rem` | 600 | `letter-spacing: 0.05em` |

### Responsivo (Mobile ≤ 768px)

| Elemento | Tamanho |
|---|---|
| `.hero__title` | `clamp(2rem, 9vw, 2.8rem)` |
| `.hero__subtitle` | `0.95rem` |

### Responsivo (Small Mobile ≤ 420px)

| Elemento | Tamanho |
|---|---|
| `.hero__title` | `2rem` (fixo) |
| `.section-title` | `1.65rem` (fixo) |

---

## 3. Espaçamento e Layout

### Container

```
max-width: 1200px
padding: 0 24px   (mobile: 0 16px)
margin: 0 auto
```

### Nav

```
height (desktop): 104px   → --nav-h
height (mobile):   72px   → --nav-h (sobrescrito)
```

### Seções — padding vertical

| Seção | Desktop | Mobile (≤ 768px) | Small (≤ 420px) |
|---|---|---|---|
| `parceria`, `servicos`, `alunos`, `planos`, `conheca` | `100px 0` | `72px 0` | `56px 0` |
| `sobre` | `margin-top: 64px` | `margin-top: 40px` | — |

### Section Header

```
text-align: center
margin-bottom: 56px   (small: 36px)
```

---

## 4. Grid / Layouts de Seção

| Seção | Colunas (desktop) | Colunas (tablet ≤1024px) | Colunas (mobile ≤768px) |
|---|---|---|---|
| **Sobre** (imagem + texto) | `46% 1fr` | idem | `1fr` (empilhado) |
| **Contato** (imagem + texto) | `46% 1fr` | idem | `1fr` (empilhado) |
| **Parceria** (texto + foto) | `1fr 420px` | `1fr 320px` | `1fr` (foto acima) |
| **Serviços** (cards) | `repeat(3, 1fr)` | `repeat(2, 1fr)` | `1fr` |
| **Alunos** (galeria) | `repeat(3, 1fr)` | idem | `repeat(2, 1fr)` (small: `1fr`) |
| **Planos** (cards) | `repeat(2, 1fr)` | idem | `1fr` |
| **Footer** | `1fr 1fr 1fr` | idem | `1fr` (empilhado) |

---

## 5. Botões

### Variantes

| Classe | Fundo | Texto | Borda | Uso |
|---|---|---|---|---|
| `.btn--primary` | `--white` | `--wine` | `--white` | CTA principal (Hero, Plano destaque) |
| `.btn--outline` | transparente | `--white` | `--white` | CTA secundário (Sobre, Plano) |
| `.btn--ghost` | transparente | `--white` | `--gray-border` | CTA terciário interno (cards de serviço) |
| `.btn--whatsapp` | `--white` | `--wine` | `--white` | CTA de contato final, tamanho maior |

### Especificações base (`.btn`)

```
padding: 15px 36px
border-radius: 8px   (--radius)
font-size: 0.88rem
font-weight: 600
letter-spacing: 0.05em
border: 2px solid transparent
```

### `.btn--whatsapp`

```
padding: 18px 40px
font-size: 1rem
```

### Modificador de largura

```
.btn--full → width: 100%, justify-content: center
```

### Interação (hover geral)

```
transform: translateY(-2px)
box-shadow: --shadow-lg (primário e whatsapp)
```

### Ícone de seta (`.btn__arrow`)

```
16×16px, margem via gap: 10px
hover: translateX(4px)
```

---

## 6. Cards

### Card de Serviço (`.servico-card`)

```
background: rgba(255,255,255,0.07)
border: 1px solid --gray-border
border-radius: 10px
padding: 32px 24px 26px
hover: border-color rgba(255,255,255,0.4), translateY(-5px), shadow-md
```

Elementos internos:
- **Ícone**: `44×44px`, cor `--white`
- **Título**: `.servico-card__title` — serif, 1.15rem, 700
- **Texto**: `.servico-card__text` — 0.9rem, cor `--gray-text`, `line-height: 1.75`
- **Bullets**: `0.82rem`, `--gray-text`, bullet `4×4px` branco
- **Badge de métrica**: `0.72rem`, uppercase, `background: --wine-alpha`, `border-radius: 100px`

### Card de Plano (`.plano-card`)

```
background: rgba(255,255,255,0.07)
border: 1px solid --gray-border
border-radius: 12px
padding: 40px 36px
hover: border-color rgba(255,255,255,0.4), translateY(-5px), shadow-md
```

Variante destaque (`.plano-card--destaque`):
```
border-color: rgba(255,255,255,0.35)
background: rgba(255,255,255,0.11)
```

Linha de preço (`.plano-price`):
```
background: rgba(255,255,255,0.07)
border: 1px solid --gray-border
border-radius: 8px
padding: 12px 16px
```

---

## 7. Componentes de Navegação

### Header

```
position: fixed
height: --nav-h (104px desktop / 72px mobile)
background: --bg
border-bottom: 1px solid transparent
scrolled: border-color --gray-border, box-shadow 0 2px 16px rgba(0,0,0,0.3)
```

### Links de nav

```
font-size: 0.85rem, font-weight: 500
underline animada: height 1.5px, transition width
hover/active: cor rgba(255,255,255,0.7) + underline 100%
```

### CTA de nav (`.nav__link--cta`)

```
background: --white
color: --wine
padding: 9px 20px
border-radius: 8px
font-size: 0.82rem
```

### Hamburguer (mobile)

```
36×36px, 3 barras (22×2px)
aria-expanded="true": anima para ×
```

### Menu mobile (`.nav__menu`)

```
position: fixed, abaixo do header
flex-direction: column
animação: opacity + translateY(-6px → 0)
.is-open: visível com pointer-events: auto
```

---

## 8. Hero

```
min-height: calc(100svh - --nav-h)
background: foto full-cover + overlay gradiente
overlay desktop: 110deg, preto 80% → 55% → 22%
overlay mobile: to top, preto 90% → 60% → 15%
```

### Scroll indicator

```
position: absolute, bottom: 28px, center
animação: hero-bounce (translateY 0→8px, 2.4s)
```

---

## 9. Sombras

| Token | Valor | Uso |
|---|---|---|
| `--shadow-md` | `0 6px 24px rgba(0,0,0,0.35)` | Hover de cards |
| `--shadow-lg` | `0 14px 44px rgba(0,0,0,0.45)` | Hover de botões primários, vídeo |

---

## 10. Bordas e Raios

| Token / Uso | Valor |
|---|---|
| `--radius` | `8px` (botões, campos, nav CTA) |
| Cards de serviço | `10px` |
| Cards de plano | `12px` |
| Foto da parceira | `12px` |
| Vídeo | `16px` |
| Badges / tags pill | `100px` |
| Galeria de alunos | `8px` |

---

## 11. Animações e Transições

| Token | Valor |
|---|---|
| `--ease` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| `--dur` | `0.3s` |

Propriedades animadas por padrão: `background`, `border-color`, `color`, `transform`, `box-shadow`, `opacity`, `width`.

**Scroll animations:** via biblioteca AOS (`data-aos="fade-up"`, `data-aos="fade-left"`, `data-aos="fade-right"`, `duration: 900ms`).

**Acessibilidade:** `@media (prefers-reduced-motion: reduce)` → todas as animações e transições reduzidas a `0.01ms`.

---

## 12. Componentes de Conteúdo

### Caixa de credenciais (`.sobre__certs`)

```
background: rgba(255,255,255,0.08)
border: 1px solid --gray-border
border-radius: 8px
padding: 24px 28px
```

### Tag de parceria (`.parceria__tag`)

```
pill (border-radius: 100px)
background: rgba(255,255,255,0.1)
border: 1px solid --gray-border
padding: 6px 14px
font-size: 0.72rem, uppercase, letter-spacing: 0.12em
```

### Diferenciais (`.diferencial`)

```
flex row, gap: 8px
ícone checkmark 17×17px
font-size: 0.88rem, font-weight: 600
```

---

## 13. Footer

### Footer top (3 colunas)

```
grid: 1fr 1fr 1fr, gap: 48px
padding: 64px 24px 52px
border-bottom: 1px solid rgba(255,255,255,0.08)
```

### Footer bottom

```
background: rgba(0,0,0,0.3)
font-size: 0.76rem
cor: rgba(255,255,255,0.35)
```

---

## 14. Acessibilidade

- `:focus-visible` → `outline: 2px solid --white`, `outline-offset: 3px`, `border-radius: 3px`
- Todos os ícones decorativos têm `aria-hidden="true"`
- Nav possui `role="navigation"` e `aria-label`
- Imagens possuem `alt` descritivo
- Hamburguer usa `aria-expanded` e `aria-label`

---

## 15. Fontes externas e dependências

| Recurso | Origem |
|---|---|
| Playfair Display, Montserrat | Google Fonts |
| AOS (Animate On Scroll) | `unpkg.com/aos@2.3.4` |
| Imagem hero | `preload` para LCP |
