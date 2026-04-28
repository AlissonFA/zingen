<h1 align="center">🎤 Zingen — Karaokê</h1>

<p align="center">
  <a href="#-o-projeto">O Projeto</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-layout">Layout</a>
</p>

<p align="center">
  <img src="./assets/images/preview.png" width="100%">
</p>

---

## 💻 O Projeto

O **Zingen** é uma landing page para um aplicativo de karaokê, desenvolvida como projeto prático do curso da Rocketseat com foco em **responsividade**. A página adapta completamente seu layout entre mobile e desktop — do Grid assimétrico das features até a tipografia e espaçamentos — partindo de uma base mobile-first.

Os principais destaques do desenvolvimento incluem:

1. **Mobile-first com breakpoint único:** Todo o CSS é construído para mobile como base, com um único breakpoint em `80em` sobrescrevendo variáveis CSS globais (fontes, espaçamentos) e ativando layouts específicos de desktop.
2. **Importação condicional de CSS:** O arquivo `features.css` — que define o Grid assimétrico de 5 cards — é importado via `@import url(./features.css) (width >= 80rem)`, ou seja, não carrega nem existe no mobile.
3. **Custom Properties responsivas:** Tamanhos de fonte (`--font-size-h1` vai de `2.5rem` para `4rem`), espaçamentos (`--padding-block-extralarge` de `3rem` para `5rem`) e container (`--max-width` de `375px` para `80rem`) são todos redefinidos no breakpoint via `:root`.
4. **Elementos condicionais com `.desktop-only`:** Imagens decorativas, a imagem da seção about e as telas dos cards de features são ocultadas no mobile com `display: none` e reativadas com `display: initial` no desktop.
5. **Grid layout avançado em features:** No desktop, os 5 cards usam `grid-template-columns` e `grid-template-rows` com posicionamento explícito por `grid-column` e `grid-row`, criando um layout assimétrico fiel ao Figma — inexistente no mobile.

---

## 🚀 Tecnologias

* **HTML5:** Estrutura semântica com uso de `<section>`, `<header>`, `<nav>`, `<footer>` e elemento customizado `<zin-pricing>` para destacar preços.
* **CSS3:** Responsividade mobile-first com Custom Properties redefinidas no breakpoint, `@import` condicional por media query, Grid Layout, Flexbox, Nested CSS e `background-clip: text` para gradientes em texto.
* **Git & GitHub:** Versionamento e deploy da aplicação.
* **Figma**

---

## 🔖 Layout

Você pode visualizar e interagir com o projeto através dos links abaixo:

* 📲 **[Acesse o layout original do projeto aqui](https://www.figma.com/community/file/1371886246180677672)**
* 👉 **[Acesse o site funcionando aqui](https://alissonfa.github.io/zingen)**

**Para rodar no seu computador (Local):**
1. Faça o download ou clone o repositório.
2. Certifique-se de que a estrutura de pastas está correta.
3. Dê um duplo clique no arquivo `index.html` ou abra através da extensão *Live Server* no seu editor de código.

---

Feito com 💜 por **[AlissonFA](https://www.linkedin.com/in/alissonfa/)**