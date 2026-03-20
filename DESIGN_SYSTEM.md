# Design System — Template Base para Nutricionistas

> Este documento define **tudo** o que um agente precisa saber para gerar um site completo de nutricionista usando este layout. Não altere a estrutura, os tokens de cor, as fontes ou os padrões de componentes — apenas substitua o conteúdo marcado como [PERSONALIZÁVEL].

---

## 1. VISÃO GERAL DO TEMPLATE

O site é uma **single-page** estática (HTML + CSS + JS), com as seguintes características de design:

- **Estilo:** Editorial premium. Fundo branco com acento em azul bebê. Tipografia com contraste serif/sans.
- **Paleta:** Branco + cinza suave + azul bebê `#A6CBE8`. Hero com fundo escuro `#090b0f`.
- **Sensação:** Clínico, sofisticado, confiável — sem excessos visuais.
- **Público:** Qualquer perfil de paciente (linguagem neutra em gênero).

---

## 2. ARQUIVOS E ESTRUTURA

```
/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── Imagens/
    ├── Imagem Hero.png          ← foto da nutricionista (portrait, fundo limpo)
    ├── Imagem Sobre.jpg         ← foto da nutricionista em contexto clínico
    ├── Educação Alimentar.jpg   ← foto temática (alimentos, cozinha, etc.)
    ├── Imagem CTA final.jpeg    ← foto de ambiente para o fundo do CTA final
    ├── Resultados de Alunos 1.jpg
    ├── Resultados de Alunos 2.jpg
    └── Resultados de Alunos 3.jpg
```

**Regra:** Não mude os nomes dos arquivos CSS e JS. Apenas substitua as imagens na pasta `Imagens/` e edite o `index.html`.

---

## 3. TOKENS DE DESIGN (CSS Variables)

Estes tokens estão definidos no `:root` do `style.css`. **Não altere** — são a identidade visual do template.

### Cores

| Token | Valor | Uso |
|---|---|---|
| `--white` | `#FFFFFF` | Fundo principal, textos em fundo escuro |
| `--bg` | `#FFFFFF` | Fundo padrão das seções |
| `--bg-alt` | `#F4F8FB` | Fundo alternado (seções zebradas) |
| `--footer-bg` | `#12181F` | Fundo do footer |
| `--accent` | `#A6CBE8` | Azul bebê — cor de marca |
| `--accent-mid` | `#78AED4` | Azul médio — hover |
| `--accent-dark` | `#4A90B8` | Azul escuro — eyebrows, ícones, bordas ativas |
| `--accent-alpha` | `rgba(166,203,232,0.18)` | Fundos de ícones e badges |
| `--text` | `#1A1A1A` | Texto principal |
| `--text-sec` | `#5A6272` | Texto secundário / corpo |
| `--text-ter` | `#9AA3B0` | Labels, placeholders, texto terciário |
| `--border` | `#DDE9F2` | Bordas de cards e separadores |
| Hero bg | `#090b0f` | Fundo escuro exclusivo da Hero e Vilão |

### Tipografia

| Token | Fonte | Uso |
|---|---|---|
| `--headline` | `Cormorant Garamond` | **Todos os títulos** (`h1`, `h2`, `h3`, números grandes) |
| `--sans` | `Montserrat` | Corpo, nav, botões, eyebrows, labels |
| `--serif` | `Playfair Display` italic | Apenas a `<em>` do logo e citações de depoimento |

**Regra crítica:** Cormorant Garamond é maior que fontes comuns — use `clamp()` com valores maiores do que o habitual.

### Escala Tipográfica

| Elemento / Classe | Fonte | Tamanho | Peso |
|---|---|---|---|
| `body` | sans | `16px` | 400 |
| `.hero__title` | headline | `clamp(3rem, 5.5vw, 5rem)` | 700 |
| `.section-title` | headline | `clamp(2.2rem, 5vw, 3.4rem)` | 700 |
| `.eyebrow` | sans | `0.67rem` | 700, uppercase, `letter-spacing: 0.22em` |
| `.hero__eyebrow` | sans | `0.67rem` | 700, uppercase, `letter-spacing: 0.22em` |
| `.section-desc` | sans | `1rem` | 400, `line-height: 1.85` |
| `.nav__link` | sans | `0.85rem` | 500 |
| `.btn` | sans | `0.88rem` | 600 |

### Sombras

| Token | Valor |
|---|---|
| `--shadow-sm` | `0 2px 12px rgba(0,0,0,0.07)` |
| `--shadow-md` | `0 6px 28px rgba(0,0,0,0.10)` |
| `--shadow-lg` | `0 14px 48px rgba(0,0,0,0.14)` |

### Raios e Misc

| Token / Uso | Valor |
|---|---|
| `--radius` | `10px` — botões, campos, cards padrão |
| `--nav-h` | `80px` desktop / `66px` mobile |
| `--ease` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| `--dur` | `0.3s` |
| Botões pill | `border-radius: 50px` |
| Cards de imagem (Sobre, Edu) | `border-radius: 16px` |
| Cards de resultado | `border-radius: 12px` |

---

## 4. COMPONENTES — BOTÕES

O template tem 6 variantes de botão. Use a classe correta para cada contexto:

### `.btn--hero`
**Onde:** Na seção Hero, sobre fundo escuro.
**Visual:** Pill transparente com borda em gradiente azul perlado. Texto branco, uppercase.
```html
<a href="#contato" class="btn btn--hero">Agendar consulta</a>
```

### `.btn--pill-light`
**Onde:** Seção Sobre, sobre fundo branco.
**Visual:** Pill com borda gradiente azul, fundo branco, texto escuro, uppercase.
```html
<a href="#contato" class="btn btn--pill-light">Agendar consulta</a>
```

### `.btn--blue-pill`
**Onde:** CTA final (WhatsApp), sobre fundo escuro com imagem.
**Visual:** Pill azul preenchido (`--accent`), texto escuro, uppercase.
```html
<a href="https://wa.me/55..." class="btn btn--blue-pill" target="_blank" rel="noopener noreferrer">
  <!-- ícone WhatsApp SVG opcional -->
  Agendar pelo WhatsApp
</a>
```

### `.btn--ghost`
**Onde:** Dentro de cards de serviço (atualmente removido do template, disponível se necessário).
**Visual:** Transparente, borda cinza, texto cinza. Hover vira azul.

### `.btn--primary`
**Onde:** Uso geral sobre fundo claro.
**Visual:** Fundo azul bebê, texto escuro.

### `.btn--outline`
**Onde:** Ação secundária sobre fundo claro.
**Visual:** Transparente, borda escura, texto escuro.

---

## 5. ESTRUTURA DE SEÇÕES (ordem fixa)

O site segue esta ordem de seções. **Não reordene** — o fluxo narrativo foi pensado para converter.

```
1.  HEADER         (fixo, sempre visível)
2.  HERO           (fundo escuro, foto direita, texto esquerda)
3.  NÚMEROS        (faixa com 2 stats)
4.  SOBRE          (imagem esquerda, texto direita — fundo branco)
5.  VILÃO          (fundo escuro, citação de impacto + 3 pontos)
6.  COMO FUNCIONA  (4 cards numerados — fundo alt)
7.  PARA QUEM É    (6 cards com ícones — fundo branco)
8.  SERVIÇOS       (6 cards detalhados — fundo alt)
9.  RESULTADOS     (3 fotos de transformação — fundo branco)
10. DEPOIMENTO     (citação em destaque — fundo branco com bordas)
11. EDUCAÇÃO ALI.  (imagem esquerda, texto/mitos direita — fundo alt)
12. FAQ            (accordion — fundo branco)
13. CTA FINAL      (fundo com imagem + overlay escuro, botão WhatsApp)
14. FOOTER         (3 colunas — fundo escuro)
```

---

## 6. SEÇÃO A SEÇÃO — SLOTS DE CONTEÚDO

Para cada seção, os campos **[PERSONALIZÁVEL]** devem ser preenchidos com dados do nutricionista. O resto é fixo.

---

### HEADER

```html
<a href="#hero" class="nav__logo" aria-label="[NOME COMPLETO]">
  [PRIMEIRO NOME] <em>[SOBRENOME]</em>
</a>
```
- Links do menu: `#sobre`, `#servicos`, `#resultados`, `#faq`, `#contato`
- Botão CTA do menu: texto livre (ex: "Agendar consulta")

---

### HERO

**Imagem:** `Imagens/Imagem Hero.png` — foto da nutricionista em portrait. A foto deve ter fundo limpo ou semi-limpo pois será posicionada à direita com gradiente cobrindo a transição esquerda.

```html
<p class="hero__eyebrow">[ESPECIALIDADE CURTA — ex: "Nutrição personalizada"]</p>
<h1 class="hero__title">
  [HEADLINE — 3 linhas curtas, impacto emocional]<br>
  [ex: "Alcance seus<br>resultados ideais,<br>sem passar fome."]
</h1>
<p class="hero__subtitle">
  [SUBTÍTULO — 2 a 3 linhas, proposta de valor]
</p>
<a href="#contato" class="btn btn--hero">[TEXTO DO BOTÃO]</a>
```

**Regra:** O título da hero é o momento mais importante do site. Deve ser emocional, direto e criar identificação imediata com o paciente.

---

### NÚMEROS (2 stats)

Escolha exatamente **2 números** que passem credibilidade. Exemplos:

```html
<span class="numero-item__value">500<sup>+</sup></span>
<span class="numero-item__label">Pacientes atendidos</span>

<span class="numero-item__value">8</span>
<span class="numero-item__label">Anos de experiência</span>
```

Outros exemplos de stats: "98% de satisfação", "12 anos", "1.200+ consultas", "3 especializações".

---

### SOBRE

**Imagem:** `Imagens/Imagem Sobre.jpg` — foto da nutricionista em contexto profissional (consultório, cozinha clínica, avental, etc.)

```html
<span class="eyebrow">Sobre mim</span>
<h2 class="section-title">[TÍTULO — ex: "Ciência e cuidado em cada consulta"]</h2>
<p class="section-desc">[PARÁGRAFO 1 — apresentação profissional, anos de experiência, especialidade]</p>
<p class="section-desc">[PARÁGRAFO 2 — abordagem, metodologia, o que torna único]</p>

<!-- Caixa de credenciais -->
<p class="sobre__certs-title">Formação &amp; Credenciais</p>
<ul class="sobre__certs-list">
  <li>[CRN + número de registro]</li>
  <li>[Graduação — Instituição]</li>
  <li>[Pós-graduação 1]</li>
  <li>[Pós-graduação 2 ou certificação]</li>
</ul>

<a href="#contato" class="btn btn--pill-light">[TEXTO DO BOTÃO]</a>
```

---

### VILÃO (seção de impacto filosófico)

Esta seção tem fundo escuro e serve para quebrar padrão — humanizar e desafiar mitos. O tom é mais editorial e provocador.

```html
<p class="vilao__destaque">"[CITAÇÃO DE IMPACTO — entre aspas, máx. 8 palavras]"</p>
<p class="vilao__sub">[EXPLICAÇÃO DA CITAÇÃO — 2 a 3 frases ampliando a ideia]</p>

<!-- 3 pilares filosóficos -->
<div class="vilao__point">
  <h3 class="vilao__point-title">[TÍTULO DO PILAR 1]</h3>
  <p class="vilao__point-text">[DESCRIÇÃO — 2 frases]</p>
</div>
<!-- repetir para pilares 2 e 3 -->
```

**Exemplos de citações:** `"O vilão não existe."` / `"Dieta não é punição."` / `"Resultado sem sofrimento."` / `"Sem proibições. Sem culpa."`

---

### COMO FUNCIONA (4 etapas)

Cards numerados descrevendo o processo do nutricionista. Números de 01 a 04.

```html
<span class="eyebrow">Processo</span>
<h2 class="section-title">[ex: "Como funciona a sua jornada"]</h2>
<p class="section-desc">[descrição geral do processo]</p>

<!-- Para cada step: -->
<div class="step-card__num">01</div>
<h3 class="step-card__title">[Nome da etapa]</h3>
<p class="step-card__desc">[Descrição curta — 1 a 2 frases]</p>
```

---

### PARA QUEM É (6 cards)

Especialidades ou públicos atendidos. Cada card tem ícone SVG + título + texto curto.

```html
<span class="eyebrow">Especialidades</span>
<h2 class="section-title">[ex: "Para quem é o meu trabalho"]</h2>

<!-- Para cada card: -->
<div class="pq-card__icon"><!-- SVG 28x28 --></div>
<h3 class="pq-card__title">[Especialidade]</h3>
<p class="pq-card__text">[Descrição — 1 a 2 frases]</p>
```

**Especialidades comuns:** Emagrecimento, Performance Atlética, Saúde da Mulher, Nutrição Funcional, Gestantes, Doenças Crônicas, Nutrição Infantil, Vegetarianismo/Veganismo.

---

### SERVIÇOS (6 cards)

Serviços oferecidos com 3 bullets cada. **Não inclua botão** — os cards são informativos.

```html
<span class="eyebrow">O que ofereço</span>
<h2 class="section-title">[ex: "Serviços especializados"]</h2>

<!-- Para cada serviço: -->
<div class="servico-card__icon"><!-- SVG 24x24 --></div>
<h3 class="servico-card__title">[Nome do serviço]</h3>
<p class="servico-card__text">[Descrição — 1 a 2 frases]</p>
<ul class="servico-card__bullets">
  <li>[Bullet 1]</li>
  <li>[Bullet 2]</li>
  <li>[Bullet 3]</li>
</ul>
```

---

### RESULTADOS (3 fotos)

Apenas imagens, sem textos, sem "antes e depois" explícito.

```html
<span class="eyebrow">Resultados reais</span>
<h2 class="section-title">[ex: "Transformações dos meus pacientes"]</h2>
<p class="section-desc">[frase de apoio curta]</p>

<img src="Imagens/Resultados de Alunos 1.jpg" alt="Resultado paciente" class="resultado-card__img">
<img src="Imagens/Resultados de Alunos 2.jpg" alt="Resultado paciente" class="resultado-card__img">
<img src="Imagens/Resultados de Alunos 3.jpg" alt="Resultado paciente" class="resultado-card__img">
```

**Regra:** As imagens não devem ter textos sobrepostos. Devem ser fotos reais de pacientes (com autorização) ou fotos lifestyle de qualidade.

---

### DEPOIMENTO (citação única)

Fundo branco com bordas. Apenas o texto da citação — sem nome, sem foto, sem badge de resultado.

```html
<div class="depo-destaque__quote-mark" aria-hidden="true">"</div>
<p class="depo-destaque__text">
  [CITAÇÃO — deve soar autêntica, pessoal, emocional. Máx. 3 frases. Não inclua nome ou dados.]
</p>
```

---

### EDUCAÇÃO ALIMENTAR

**Imagem:** `Imagens/Educação Alimentar.jpg` — foto temática (mesa de alimentos saudáveis, cozinha, hortas, etc.)
Imagem aparece à **esquerda**, texto à **direita**.

```html
<span class="eyebrow">Educação Alimentar</span>
<h2 class="section-title">[ex: "Conhecimento que transforma"]</h2>
<p class="section-desc">[filosofia educacional do nutricionista — 2 frases]</p>

<!-- 3 mitos alimentares -->
<div class="mito">
  <p class="mito__falso"><del>[MITO — ex: "Pão engorda"]</del></p>
  <p class="mito__verdade">[VERDADE — 1 frase desmistificando]</p>
</div>
```

**Exemplos de mitos:** "Pão engorda" / "Tapioca emagrece" / "Comer à noite faz mal" / "Gordura faz mal" / "Carboidrato é vilão" / "Preciso tomar suplemento" / "Fruta tem açúcar demais"

---

### FAQ (6 perguntas)

Accordion. Sempre 6 perguntas, cobrir dúvidas pré-consulta.

```html
<span class="eyebrow">Dúvidas</span>
<h2 class="section-title">[ex: "Perguntas frequentes"]</h2>

<!-- Para cada pergunta: -->
<button class="faq-item__btn" aria-expanded="false">
  [PERGUNTA]
  <!-- SVG da seta — não alterar -->
</button>
<div class="faq-item__answer">
  <p>[RESPOSTA — 2 a 4 frases, tom tranquilizador]</p>
</div>
```

**Perguntas recomendadas:** "Preciso de pedido médico?", "Em quanto tempo verei resultados?", "Atende online?", "Vou ter que passar fome?", "Quais convênios aceita?", "Como funciona o suporte entre consultas?"

---

### CTA FINAL

**Imagem:** `Imagens/Imagem CTA final.jpeg` — qualquer foto de ambiente (consultório, mesa de alimentos, cidade, natureza). Será coberta por overlay escuro.

```html
<span class="eyebrow">[ex: "Vamos conversar"]</span>
<h2 class="section-title">[HEADLINE — ex: "Pronto para transformar<br>a sua saúde?"]</h2>
<p class="section-desc">[Frase de encorajamento — 1 a 2 linhas]</p>
<a href="https://wa.me/55[DDD][NUMERO]?text=[MENSAGEM_URL_ENCODED]" class="btn btn--blue-pill" target="_blank" rel="noopener noreferrer">
  <!-- ícone WhatsApp SVG -->
  Agendar pelo WhatsApp
</a>
```

**Formato do link WhatsApp:** `https://wa.me/5511999999999?text=Ol%C3%A1%2C%20gostaria%20de%20agendar%20uma%20consulta!`

---

### FOOTER (3 colunas)

```html
<!-- Coluna 1: identidade -->
<p class="footer__logo">[PRIMEIRO NOME] <em>[SOBRENOME]</em></p>
<p class="footer__bio">[BIO CURTA — 2 frases, tom profissional]</p>
<!-- links de redes sociais (Instagram obrigatório, demais opcionais) -->

<!-- Coluna 2: Navegação — links internos das seções -->

<!-- Coluna 3: Contato -->
<a href="tel:+55...">[TELEFONE FORMATADO]</a>
<a href="mailto:...">[EMAIL]</a>
<li>[CIDADE, ESTADO]</li>
<li>[HORÁRIO DE ATENDIMENTO]</li>

<!-- Copyright -->
<p>© [ANO] [NOME COMPLETO] · CRN[REGIÃO] [NÚMERO] · Todos os direitos reservados</p>
```

---

## 7. GRID E LAYOUT

### Container

```
max-width: 1200px
padding: 0 28px   (mobile: 0 18px)
margin: 0 auto
```

### Seções com duas colunas (Sobre e Educação Alimentar)

| Seção | Coluna 1 | Coluna 2 | Gap |
|---|---|---|---|
| Sobre | `44%` (imagem) | `1fr` (texto) | `80px` |
| Educação Alimentar | `42%` (imagem) | `1fr` (texto) | `80px` |

### Grids de cards

| Seção | Desktop | Tablet ≤1024px | Mobile ≤768px |
|---|---|---|---|
| Como Funciona | `repeat(4, 1fr)` | `repeat(2, 1fr)` | `1fr` |
| Para Quem É | `repeat(3, 1fr)` | `repeat(3, 1fr)` | `repeat(2, 1fr)` |
| Serviços | `repeat(3, 1fr)` | `repeat(3, 1fr)` | `1fr` |
| Resultados | `repeat(3, 1fr)` | `repeat(3, 1fr)` | `1fr` |

### Padding vertical das seções

| Breakpoint | Seções padrão |
|---|---|
| Desktop | `108px 0` |
| Tablet ≤768px | `72px 0` |
| Mobile ≤420px | `56px 0` |

---

## 8. HERO — LAYOUT EDITORIAL

O hero tem comportamento diferente em desktop e mobile.

### Desktop
- Foto posicionada `absolute` à direita, ocupando `60%` da largura
- Gradiente da esquerda para a direita: `#090b0f 32% → transparente 100%`
- Texto à esquerda no z-index 2, `max-width: 520px`

### Mobile (≤768px)
- Foto ocupa `100%` da largura
- Gradiente de baixo para cima: `rgba(9,11,15,0.96) 0% → transparente 100%`
- Texto posicionado na base, `align-items: flex-end`
- Imagem **não deve ser cortada** — use `object-fit: cover`, `object-position: top center`

---

## 9. ANIMAÇÕES

Todas as entradas de conteúdo usam a biblioteca **AOS (Animate on Scroll)** versão `2.3.4`.

```html
<!-- No <head> -->
<link rel="stylesheet" href="https://unpkg.com/aos@2.3.4/dist/aos.css">

<!-- Antes do </body> -->
<script src="https://unpkg.com/aos@2.3.4/dist/aos.js"></script>
<script src="js/main.js"></script>
```

### Padrão de uso

```html
data-aos="fade-up"              <!-- padrão para elementos centrais -->
data-aos="fade-right"           <!-- imagens à esquerda -->
data-aos="fade-left"            <!-- textos à direita (quando imagem está na esquerda) -->
data-aos-delay="0"              <!-- primeiro item do grupo -->
data-aos-delay="100"            <!-- segundo item -->
data-aos-delay="200"            <!-- terceiro item -->
```

Configuração no JS:
```javascript
AOS.init({ duration: 800, once: true, offset: 60 });
```

---

## 10. DEPENDÊNCIAS EXTERNAS

```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600;1,700&family=Montserrat:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,700;1,700&display=swap" rel="stylesheet">

<!-- AOS CSS -->
<link rel="stylesheet" href="https://unpkg.com/aos@2.3.4/dist/aos.css">

<!-- AOS JS (antes de main.js) -->
<script src="https://unpkg.com/aos@2.3.4/dist/aos.js"></script>
```

---

## 11. REGRAS EDITORIAIS DE COPY

Siga estas regras ao escrever o conteúdo para qualquer nutricionista:

1. **Linguagem neutra** — sem "você está linda", "mulheres", "ela". Use formas que funcionem para qualquer gênero.
2. **Tom:** Confiante mas acessível. Científico mas humano. Nunca intimidador.
3. **Sem exageros:** Evite "revolucionário", "incrível", "fórmula secreta".
4. **Proibições reais:** Não escreva "emagreça X kg em Y dias". Segue as regras do CFN.
5. **Depoimento:** Deve soar real. Fale sobre mudança de relação com a comida, não sobre número de kg.
6. **Citação do Vilão:** Deve ser um mito alimentar popular para criar identificação imediata.
7. **CTA:** Sempre direto para WhatsApp com mensagem pré-preenchida.

---

## 12. CHECKLIST PARA GERAR UM NOVO SITE

Ao receber dados de um nutricionista, preencha na ordem:

- [ ] Nome completo → logo (header e footer)
- [ ] Especialidade principal → eyebrow da hero
- [ ] Headline da hero (3 linhas emocionais)
- [ ] Subtítulo da hero (proposta de valor)
- [ ] 2 números/stats de credibilidade
- [ ] Bio para seção Sobre (2 parágrafos)
- [ ] Credenciais: CRN, graduação, pós(s)
- [ ] Citação do Vilão + 3 pilares filosóficos
- [ ] 4 etapas do processo
- [ ] 6 especialidades/públicos atendidos
- [ ] 6 serviços com bullets
- [ ] Depoimento (1 citação autêntica)
- [ ] 3 mitos alimentares relevantes para a especialidade
- [ ] 6 perguntas de FAQ com respostas
- [ ] Texto do CTA final
- [ ] Número de WhatsApp + mensagem pré-preenchida
- [ ] Email, telefone, cidade, horário de atendimento
- [ ] Ano + número do CRN para o copyright
- [ ] Link do Instagram
- [ ] 5 imagens na pasta `Imagens/` nos nomes corretos
