# Uber — Protótipo (Rides)

Protótipo navegável do app **Uber (Rides)**, implementado em **HTML, CSS e JavaScript puro** (sem frameworks e sem build) a partir do design `PROJETO_UBER.fig`.

![Design original](docs/design-preview.png)

## Telas

| Tela | Descrição |
| --- | --- |
| 01 — Home | Busca "Where to?", recentes, sugestões, "Ways to save" e card promocional |
| 06 — Agendar | Modal "Schedule a trip" (abre pela pílula **Now** da Home) |
| 03 — Busca | Campos de embarque/destino com filtro de endereços em tempo real |
| 04 — Paradas | Múltiplas paradas (até 5) sobre o mapa |
| 05 — Embarque | Escolha da zona de pick-up |
| 02 — Corrida | UberX, UberX Share e Connect, com pagamento e confirmação |
| 07 — Viagens | "My Trips" com abas All / Personal / Work |

Fluxo principal: **Home → Where to? → escolher endereço → Paradas → Done → Embarque → Confirm pick-up → Corrida → Confirm**.
Pela barra inferior: **Home** e **Activity** (Viagens).

### Prints

<p>
  <img src="docs/screens/01-home.png" width="170"> <img src="docs/screens/03-busca.png" width="170"> <img src="docs/screens/04-paradas.png" width="170"> <img src="docs/screens/05-embarque.png" width="170">
  <img src="docs/screens/02-corrida.png" width="170"> <img src="docs/screens/06-agendar.png" width="170"> <img src="docs/screens/07-viagens.png" width="170">
</p>

## Como rodar

Não precisa de instalação: abra o `index.html` no navegador.

Ou, com um servidor local:

```bash
npm start            # http://localhost:3000
# ou
python3 -m http.server 3000
```

## Estrutura

```
.
├── index.html
├── css/
│   ├── tokens.css       # cores, tipografia e medidas do Figma
│   ├── base.css         # reset, moldura do dispositivo, transições
│   ├── components.css   # botões, nav, sheet, toast...
│   └── screens.css      # estilos de cada tela
├── js/
│   ├── data.js          # dados mockados
│   ├── utils.js         # ícones SVG, toast, estado global, agendamento
│   ├── router.js        # pilha de telas + barra de navegação
│   ├── screens/         # uma tela por arquivo (render + mount)
│   └── app.js           # boot e ações globais
├── assets/img/          # imagens exportadas do Figma (otimizadas)
└── docs/                # preview do design e prints do protótipo
```

### Como adicionar uma tela

1. Crie `js/screens/minha-tela.js` registrando `Uber.screens.minhaTela = { render(), mount(el) }`.
2. Inclua o script no `index.html`.
3. Navegue com `Uber.router.push("minhaTela")` (ou `data-action="go" data-to="minhaTela"` no HTML).

## Decisões de implementação

- **Design tokens** (`css/tokens.css`) extraídos do arquivo: preto/branco, cinzas, azul `#276ef1`, verde `#32bb78`, navy `#050c4d`, fonte **Inter**.
- **Responsivo:** em telas ≤ 480px ocupa a viewport inteira; no desktop aparece na moldura de 440×925 do Figma.
- **Sem módulos ES** de propósito, para funcionar ao abrir o arquivo direto (`file://`).
- Acessibilidade básica: botões reais, `aria-*` em abas/radios/diálogo, foco visível, `Escape` fecha o modal e `prefers-reduced-motion` respeitado.

### Diferenças em relação ao Figma

- Ilustrações vetoriais complexas ("Hero") foram substituídas por composições simples com as imagens do projeto.
- Adicionados apenas elementos de navegação que o fluxo exige: botão **Back** na Busca/Paradas e botão **Done** na tela de Paradas.
- Typos do design corrigidos: "stopes" → "stops", "plances" → "places", "de cost" → "the cost".
- Endereços repetidos no Figma foram substituídos por dados variados de Lagos.
- O mapa é uma imagem estática do projeto.

## Publicar no GitHub

```bash
git remote add origin https://github.com/SEU_USUARIO/uber-app.git
git branch -M main
git push -u origin main
```
