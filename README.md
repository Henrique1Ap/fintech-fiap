# Fintech — Visão geral | FIAP Fase 4

Implementação front-end responsiva da tela Visão geral do protótipo Fintech.

## Como executar

Abra `index.html` no navegador ou, no VS Code, use a extensão Live Server.
O arquivo `css/style.css` já foi compilado com Tailwind CSS 4.1.10. Não é necessário instalar dependências para visualizar a página. Não há dependências de CDN nem imagens externas.

## Como editar o Tailwind

Com Node.js instalado, abra o terminal na pasta do projeto:

```bash
npm install
npm run dev
```

Altere as classes em `index.html` ou as variáveis de tema em `css/input.css`.
Para gerar o CSS final, execute `npm run build`.

## Estrutura

- `index.html`: estrutura semântica e classes utilitárias Tailwind.
- `css/input.css`: entrada do compilador, identidade visual e estilos de progresso.
- `css/style.css`: folha de estilos compilada, pronta para execução.
- `package.json`: dependências e comandos de compilação.
- `.gitignore`: impede o versionamento de `node_modules`.

## Boas práticas

- HTML semântico, idioma pt-BR, viewport responsiva e hierarquia de títulos.
- Flexbox para layout principal e organização de elementos; Grid para indicadores.
- Layout adaptado a uma, duas ou três colunas conforme a largura da tela.
- Elementos `progress` com rótulos associados e valores coerentes (68%, 72%, 45%).
- Foco de teclado visível e link para pular ao conteúdo principal.
- Paleta do protótipo: #CCD5AE, #E9EDC9, #FEFAE0, #FAEDCD e #D4A373, com tons complementares para contraste.

## Escopo acadêmico

Os valores financeiros são ilustrativos, reproduzidos do Figma. Esta entrega é exclusivamente a tela Visão geral; as demais opções do menu são referências visuais sem navegação. Não existe conexão com banco Oracle, autenticação, transferência real ou operação financeira. A barra de progresso foi preenchida conforme o percentual indicado no protótipo, para melhorar a leitura.

## Verificação

HTML e CSS renderizados no Chromium em 1440, 820, 390 e 320 pixels, sem transbordamento horizontal. O CSS foi compilado com Tailwind CSS 4.1.10.

## Entrega FIAP

Repositório público: https://github.com/Henrique1Ap/fintech-fiap

Versão V3: efeitos de hover e cursor-pointer nos itens do menu. O PDF com o link público acompanha o ZIP de entrega.
