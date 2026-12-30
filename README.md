# Texto-V

<p align="center">
  <img src="./docs/assets/banner_hero_1600x900.png" alt="Texto-V - Leitor de Texto para Audio na Web Speech API" width="100%" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Linguagem-HTML5%20%2B%20JS-1ABC9C?style=flat-square" alt="Linguagem HTML5 e JS" />
  <img src="https://img.shields.io/badge/API-Web%20Speech%20API-2C3E50?style=flat-square" alt="Web Speech API" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <a href="https://edvan.org/projetos/texto-v/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Projeto-edvan.org-1ABC9C?style=flat-square" alt="Pagina no edvan.org" /></a>
</p>

Leitor vocal client-side em arquivo HTML unico (`index.html`), desenvolvido com **Web Speech API** nativa do navegador (`window.speechSynthesis` e `SpeechSynthesisUtterance`), sem backend, sem cadastro e sem limite fixo de caracteres.

---

## O que o projeto entrega

- **Execucao 100% local no navegador:** o texto digitado ou colado permanece apenas na sessao local do usuario, sem envio para servidores externos.
- **Divisao inteligente em blocos:** textos extensos sao segmentados automaticamente por frases naturais em blocos de ate 200 caracteres, evitando interrupcoes silenciosas comuns em falas longas no Chromium.
- **Controles completos de reproducao:** botoes **Reproduzir**, **Pausar** / **Retomar**, **Parar** e **Limpar**, com cancelamento limpo da fila anterior antes de cada nova leitura.
- **Ajuste fino em tempo real:** selecao dinamica de vozes (priorizando `pt-BR` e `pt` com fallback para `pt-BR`), controles de **Tonalidade** (`0.5` a `2.0`, padrao `1.0`) e **Velocidade** (`0.5x` a `2.0x`, padrao `1.0x`) e contadores de caracteres, palavras e blocos.
- **Feedback acessivel e transparente:** validacao inline com `role="status"` no lugar de alertas bloqueantes e deteccao automatica quando o sistema operacional nao possui vozes TTS instaladas, ativando acompanhamento visual sincronizado por blocos.
- **Exemplos prontos e layout responsivo:** atalhos **Frase rapida** e **Texto longo**, alto contraste WCAG AAA no botao principal (`#062B24` sobre `#1ABC9C`) e interface adaptada para desktop e telas mobile.

> **Nota sobre a vitrine no edvan.org:** o aplicativo original em arquivo unico roda diretamente em [`/projetos/projeto/voz/`](https://edvan.org/projetos/projeto/voz/), enquanto [`/projetos/texto-v/`](https://edvan.org/projetos/texto-v/) apresenta a pagina de demonstracao do portfolio.

---

## Capturas Reais da Aplicacao

| Tela inicial (Desktop) | Leitura por blocos em uso | Controles customizados e pausa | Versao mobile responsiva |
| :---: | :---: | :---: | :---: |
| ![Tela inicial desktop](./docs/prints/01_tela_inicial.png) | ![Em uso desktop](./docs/prints/02_em_uso.png) | ![Recursos e pausa desktop](./docs/prints/03_recursos.png) | ![Mobile 390x844](./docs/prints/04_mobile.png) |

---

## Tecnologias e Estrutura

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5 semantico** | Estrutura acessivel com `label`, `output` e `role="status"` |
| **CSS3** | Tema escuro em azul ardosia (`#2C3E50` / `#34495E`) com acento turquesa (`#1ABC9C`) e responsividade |
| **Web Speech API (ES5/JS)** | Sintese de fala local, selecao de vozes, fragmentacao em blocos e controle de estado |

```text
Texto-V/
├── docs/
│   ├── assets/
│   │   ├── banner_hero_1600x900.png
│   │   ├── icone_512.png
│   │   ├── promo_1x1.png
│   │   └── promo_9x16.png
│   └── prints/
│       ├── 01_tela_inicial.png
│       ├── 02_em_uso.png
│       ├── 03_recursos.png
│       └── 04_mobile.png
├── index.html
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

1. Clone o repositorio:

```bash
git clone https://github.com/Edvan-Pinheiro/Texto-V.git
cd Texto-V
```

2. Abra o arquivo `index.html` diretamente no navegador ou suba um servidor HTTP estatico local:

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` em navegadores modernos (Chrome, Edge, Firefox ou Safari com vozes do sistema instaladas para audio falado).

---

## Demonstracao e Portfolio

- **Pagina do Projeto:** [https://edvan.org/projetos/texto-v/](https://edvan.org/projetos/texto-v/)
- **Aplicacao Web Speech Live:** [https://edvan.org/projetos/projeto/voz/](https://edvan.org/projetos/projeto/voz/)
- **Portfolio Oficial:** [https://edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [contato@edvan.org](mailto:contato@edvan.org)
