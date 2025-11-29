# Instruções para agentes (GitHub Copilot)

Objetivo: permitir que um agente de codificação entenda rapidamente este projeto estático (página de perfil) e seja produtivo imediatamente.

- Projeto: site estático com `perfil.html`, `styles.css` e a pasta `img/`.
- Não existe pipeline de build, testes ou package manager: tudo é HTML/CSS/JS estático.

Principais arquivos e padrões
- `perfil.html`: única página; contém o markup semântico (`header`, `nav`, `main`, `aside`, `footer`).
  - Navegação usa links âncora para seções: `#sobre`, `#habilidades`, `#projetos`, `#contato`.
  - Configuração do efeito de partículas está embutida no final do arquivo usando o CDN `particles.js`.
  - Fonte importada: Google Font `Orbitron` via link no `<head>`.
- `styles.css`: estilos globais e responsividade. Prefira editar variáveis CSS (quando presentes) para paleta/temas.
- `img/`: fotos e ícones; `favicon.ico` na raiz.

Convenções de edição e conteúdo
- Texto principal do site está em português (pt-BR). Mantenha o idioma ao adicionar conteúdo.
- Arquivos e assets usam nomes em minúsculas e hífen quando necessário (ex.: `eu.png`).
- Ao adicionar imagens, otimize (tamanho) e coloque em `img/` com caminhos relativos no HTML.

Padrões técnicos específicos
- Partículas: editar o objeto `particlesJS(...)` em `perfil.html` para alterar cor, número, velocidade ou comportamento. Exemplo: trocar `color: "#00ffe7"`.
- Fontes: alterar a família no `<link>` do Google Fonts e atualizar `font-family` em `styles.css`.
- Links externos (LinkedIn, GitHub, WhatsApp) estão no `aside`/`contato` — atualizar com cuidado.

Fluxos de desenvolvimento e preview
- Não há build; para pré-visualizar localmente:

  - Com Python (PowerShell):

    ```powershell
    cd 'd:\DevOps\Trilha Dev. Full Stack Jr. 2025\Atividade-04'
    python -m http.server 8000
    # Abra http://localhost:8000/perfil.html
    ```

  - Ou use a extensão Live Server do VS Code (recomendada para iteração rápida).

Regras de edição e commits
- Mantenha o HTML sem frameworks desnecessários — objetivo é página estática simples.
- Mensagens de commit: prefira formato curto e objetivo, ex.: `feat: atualizar seção projetos`, `fix: corrigir link do WhatsApp`.

O que NÃO fazer
- Não adicionar bundlers, frameworks ou dependências complexas sem discutir com o mantenedor — o projeto é propositalmente simples.

Exemplos rápidos (onde alterar)
- Mudar cor das partículas: editar `color: "#00ffe7"` dentro do `particlesJS` em `perfil.html`.
- Atualizar e adicionar seções: seguir o padrão de `section id="..."` já usado e atualizar o menu em `<nav>`.

Perguntas frequentes que o agente pode perguntar
- Deseja manter a página estritamente estática ou podemos adicionar automação (tooling/CI)?
- As imagens devem ser otimizadas para qual resolução/qualidade?

Se precisar, pergunte antes de fazer mudanças significativas.
