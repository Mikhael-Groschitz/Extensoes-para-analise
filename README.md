# Extensões para Análise

Pacote de extensões do VS Code voltado para análise, reunindo ferramentas de linting, análise estática e produtividade para as stacks utilizadas durante o desenvolvimento: **Python, JavaScript/TypeScript, React, PHP e SQL**.

## O que está incluso

### Análise de qualidade e linting
- **SonarLint** — detecção de bugs, code smells e vulnerabilidades em tempo real
- **ESLint** — linting para JavaScript/TypeScript
- **Ruff** — linter e formatter para Python
- **Prettier** — formatação de código consistente
- **Markdownlint** — linting de arquivos Markdown

### Python
- Python, Pylance, Debugpy
- Jupyter (notebooks, keymap, renderers)
- VSC Python Indent

### JavaScript / TypeScript / React
- ES7+ React/Redux Snippets
- Simple React Snippets
- React Developer Tools
- Tailwind CSS IntelliSense
- Path e NPM IntelliSense

### PHP
- Intelephense
- Pacote Devsense (Intelli-PHP, PHP Tools, Composer, Profiler)
- Xdebug

### SQL
- SQLTools

### Produtividade e utilidades gerais
- GitLens, Git History
- Error Lens, Todo Tree, Comment Anchors
- Code Spell Checker
- Live Share, Live Server
- Change Case, Sort Lines/JSON, Toggle Quotes

### Temas e ícones (Selecione quais dos temas prefere ou caso tenha algum gosto pessoal que não esta incluso na lista, sinta-se a vontade para desabilitar os temas inclusos nesse pacote)
- **Catppuccin** — tema de cores (paleta pastel, várias variações: Latte, Frappé, Macchiato, Mocha)
- **Dracula Official** — tema de cores escuro
- **Material Palenight Theme** — tema de cores
- **VSCode Icons** — ícones de arquivos e pastas no explorer

## Instalação

### Opção 1 — via arquivo `.vsix`
1. No Terminal do VS Code, rode 'npx @vscode/vsce package'
2. Digite 'y' para aceitar os avisos que acabar acusando por falta de certos campos, isso não impede de gerar o arquivo .vsix
3. No VS Code, abra a aba **Extensions** (`Ctrl+Shift+X`)
4. Clique nos `...` no canto superior e selecione **Install from VSIX...**
5. Selecione o arquivo gerado

### Opção 2 — via linha de comando

1. No Terminal do VS Code, rode 'npx @vscode/vsce package'
2. Digite 'y' para aceitar os avisos que acabar acusando por falta de certos campos, isso não impede de gerar o arquivo .vsix
3. Abra o terminal e navegue até a pasta onde o arquivo `.vsix` foi salvo:
```bash
   cd caminho/para/a/pasta
```
4. Execute o comando de instalação:
```bash
   code --install-extension extensoes-para-analise-x.x.x.vsix
```

## Manutenção

Para sugerir a inclusão ou remoção de uma extensão, entre em contato ou edite o campo `extensionPack` no `package.json` e gere uma nova versão com:

```bash
npx @vscode/vsce package
```

---

**Dúvidas ou sugestões?** Fale com o responsável pelo pacote.