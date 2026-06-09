# Site Interativo — Dia dos Namorados 💕

## Contexto

Bruno quer surpreender a namorada com um site interativo e divertido para o Dia dos Namorados.
O site funciona como um "jogo de perguntas" que vai guiando ela, de forma lúdica e romântica,
até chegar em uma sugestão de programa para o casal. A variável principal é se o carro estará
pronto ou não — o que define quais opções estarão disponíveis.

---

## Opções disponíveis

**Com carro (Guarabira / Pirpirituba / Belém PB):**
- Shopping Cidade Luz — Guarabira PB
- Cantinho Doce — Guarabira PB
- Parrilos Hamburgueria — Guarabira PB
- Casa da Pamonha — Pirpirituba PB
- Espetinho de Dell — Pirpirituba PB
- Restaurante Toa Toa — Belém PB

**Sem carro (Serra da Raiz / Sertãozinho / Em casa):**
- Pizzaria Sabor da Serra — Serra da Raiz PB
- Pit Stop — Sertãozinho PB
- Date em casa: hamburguer artesanal + vinho / lasanha + vinho / churrasco + vinho

---

## Stack

- **Single HTML file** — sem build, abre direto no celular ou hospeda no GitHub Pages
- Vanilla JS para o fluxo de estados
- Tailwind CSS via CDN
- Google Fonts: `Playfair Display` (títulos) + `Lato` (textos)
- `canvas-confetti` via CDN para o efeito de festa

---

## Fluxo de Perguntas (State Machine)

```
[INTRO]
   ↓
[P1] O carro ficou pronto? 🚗
   ├─ SIM → [P2A] Que tipo de programa você quer?
   │            ├─ 🛍️ Passeio/Shopping  → [RESULTADO: Shopping Cidade Luz]
   │            ├─ 🍬 Algo docinho      → [RESULTADO: Cantinho Doce]
   │            ├─ 🍔 Hamburguer        → [RESULTADO: Parrilos Hamburgueria]
   │            ├─ 🌽 Comida típica     → [P3A] Pamonha ou espeto?
   │            │       ├─ Pamonha      → [RESULTADO: Casa da Pamonha]
   │            │       └─ Espeto       → [RESULTADO: Espetinho de Dell]
   │            └─ 🍽️ Jantar especial   → [RESULTADO: Restaurante Toa Toa]
   │
   └─ NÃO → [P2B] Sair pertinho ou ficar em casa?
                ├─ 🛵 Sair pertinho → [P3B] Pizza ou lanche?
                │       ├─ 🍕 Pizza  → [RESULTADO: Pizzaria Sabor da Serra]
                │       └─ 🍔 Lanche → [RESULTADO: Pit Stop]
                └─ 🏠 Ficar em casa → [P3C] O que te dá mais vontade?
                        ├─ 🍔 Hamburguer artesanal + vinho
                        ├─ 🍝 Lasanha + vinho
                        └─ 🔥 Churrasco + vinho
                        → [RESULTADO: Date em Casa]
```

---

## Milestones

### ✅ M1 — Estrutura Base e Design System
> Criar o HTML base com o visual romântico funcionando

- Arquivo único `index.html`
- Paleta: rosas, vinho, bege claro, dourado suave
- Fontes: `Playfair Display` (títulos) + `Lato` (textos)
- Card central com animação de entrada (fade + slide up)
- Botões com hover animado
- Background com corações flutuantes animados (CSS puro)
- Layout 100% responsivo (mobile-first)

---

### ✅ M2 — Engine de Perguntas (State Machine)
> Toda a lógica de navegação entre telas

- Objeto JS com todos os estados (intro, perguntas, resultados)
- Função `goTo(stateId)` que renderiza o estado atual
- Função `goBack()` com histórico de navegação
- Botão "Voltar" em cada tela (exceto intro)
- Barra de progresso com coraçõezinhos (♥ preenchido / ♡ vazio)
- Transição animada entre telas (slide horizontal)

---

### ✅ M3 — Telas de Perguntas com Personalidade
> Cada pergunta com texto carinhoso e opções divertidas

- **Tela Intro:** coração pulsando + mensagem pessoal do Bruno
- **P1 (Carro):** pergunta com humor leve
- **P2A / P2B:** ícones grandes + texto curto para cada opção
- **P3x:** refinamento com 2–3 opções
- Todas as telas com animação de entrada suave

---

### ✅ M4 — Telas de Resultado
> Cada resultado é uma "revelação" especial

Cada tela de resultado contém:
- Emoji temático grande
- Nome do lugar em destaque (Playfair Display)
- Cidade / localização
- Descrição curta e animada
- Mensagem romântica do Bruno (em destaque, estilo citação)
- Botão **"Esse é o nosso rolê! 🎉"** → dispara confetti
- Botão **"Quero ver outra opção"** → volta para a pergunta anterior

---

### ✅ M5 — Polimento e Detalhes Especiais
> Fazer o site parecer feito com muito amor

- **Easter egg:** 3 cliques no coração da intro → mensagem secreta do Bruno
- Confetti com cores românticas (rosa, vinho, dourado)
- Meta OG tags (título + descrição ao compartilhar o link)
- Favicon de coração (emoji SVG inline)
- Botão "Compartilhar" → copia o link ou abre WhatsApp

---

## Arquivos

```
mozico/
└── index.html   ← tudo em um único arquivo (HTML + CSS + JS)
```

---

## Como Testar

1. Abrir `index.html` direto no navegador (sem servidor)
2. Percorrer todos os caminhos do fluxo — nenhum beco sem saída
3. Testar no celular (Chrome mobile) — layout responsivo
4. Verificar animações e transições em cada etapa
5. Confirmar que o botão "Voltar" funciona em todos os estados
6. Testar o easter egg (3 cliques no coração da intro)
7. Verificar confetti no resultado final
