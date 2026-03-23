# Projeto React + Penpot

## Estrutura

```
src/
├── assets/
│   ├── icons/       ← SVGs exportados do Penpot
│   ├── images/      ← PNGs/JPEGs exportados do Penpot
│   └── fonts/       ← Fontes usadas no design
├── components/      ← Um .jsx + .css por componente
├── pages/           ← Páginas da aplicação
└── styles/
    ├── tokens.css   ← ⭐ DESIGN TOKENS (cores, tipografia, espaçamentos)
    └── global.css   ← Estilos globais

design/
└── *.penpot         ← Arquivo de design versionado
```

## Como atualizar o design no código

1. No Penpot, selecione um elemento
2. Clique na aba **Inspect** no painel direito
3. Copie os valores de CSS
4. Cole em `src/styles/tokens.css` (tokens globais)
   ou no CSS do componente específico

## Como exportar assets do Penpot

1. Selecione o elemento (ícone, imagem)
2. Painel direito > **Design > Export**
3. Escolha o formato:
   - **SVG** para ícones → `src/assets/icons/`
   - **PNG/WebP** para imagens → `src/assets/images/`
4. Commit: `git add . && git commit -m "Update assets from Penpot"`

## Comandos

```bash
npm install
npm run dev      # desenvolvimento em http://localhost:5173
npm run build    # gera pasta dist/ para produção
```
