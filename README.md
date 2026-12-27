# Texto-V

<p align="left">
  <img src="https://img.shields.io/badge/Linguagem-HTML-0088FF?style=flat-square" alt="Linguagem HTML" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <img src="https://img.shields.io/badge/Release-v1.0.0-0088FF?style=flat-square" alt="Release v1.0.0" />
  <a href="https://edvan.org/projetos/projeto/voz/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Demo-Online-0D1117?style=flat-square" alt="Demonstracao ao Vivo" /></a>
</p>

Ferramenta gratuita de acessibilidade e sintese de voz (Text-to-Speech) no navegador usando Web Speech API, com controle de velocidade e tonalidade sem limite artificial de caracteres.

---

## Funcionalidades

- Leitura em voz alta de textos extensos diretamente no navegador, sem cadastro nem servidor externo.
- Controles deslizantes para ajuste fino de velocidade (0.5x a 2.0x) e tonalidade (pitch).
- Deteccao automatica de vozes em portugues do Brasil disponiveis no sistema operacional.
- Arquivo unico (`index.html`) leve e portatil, precursor conceitual do VozTTS.

---

## Tecnologias

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5** | Interface acessivel de entrada de texto e controles |
| **CSS3** | Layout responsivo e limpo |
| **Web Speech API (JavaScript)** | Sintese vocal nativa do navegador |

---

## Estrutura do Projeto

```text
Texto-V/
├── index.html
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

1. Clone o repositorio ou baixe o pacote ZIP da Release `v1.0.0`:

```bash
git clone https://github.com/Edvan-Pinheiro/Texto-V.git
cd Texto-V
```

2. Abra o arquivo `index.html` diretamente no navegador ou inicie um servidor HTTP local:

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` no navegador.

---

## Demonstracao ao Vivo

- **Aplicacao / Demo:** [https://edvan.org/projetos/projeto/voz/](https://edvan.org/projetos/projeto/voz/)
- **Pagina do Projeto:** [https://edvan.org/projetos/texto-v/](https://edvan.org/projetos/texto-v/)
- **Portfolio Oficial:** [edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [oi.edvan.org](https://oi.edvan.org) · [contato@edvan.org](mailto:contato@edvan.org)
