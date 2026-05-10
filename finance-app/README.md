# FinanceFlow 💰

Aplicativo de controle financeiro pessoal — PWA pronto para Play Store.

## Funcionalidades

- ✅ Painel com saldo, receitas e despesas do mês
- ✅ Cadastro de transações com categorias e emojis
- ✅ Metas de economia com barra de progresso
- ✅ Orçamento por categoria com alertas visuais
- ✅ Relatórios com 3 gráficos interativos
- ✅ 100% offline via Service Worker
- ✅ Dados armazenados localmente (localStorage)
- ✅ PWA instalável (manifest.json + sw.js)

## Estrutura de arquivos

```
finance-app/
├── index.html          ← App principal
├── manifest.json       ← Configuração PWA / Play Store
├── sw.js               ← Service Worker (offline)
├── PLAY_STORE_DOCS.md  ← Textos e checklist para publicação
└── icons/              ← Ícones (gerar conforme abaixo)
```

## Como usar

### Localmente
Abra `index.html` em qualquer navegador moderno.

### Hospedagem (necessário para PWA e Play Store)
1. Crie conta gratuita em [netlify.com](https://netlify.com)
2. Arraste a pasta `finance-app` para o painel do Netlify
3. Seu app estará em `https://seu-nome.netlify.app`

### Gerar ícones
Acesse [realfavicongenerator.net](https://realfavicongenerator.net) e gere os ícones nos tamanhos:
`72, 96, 128, 144, 152, 192, 384, 512` px → salve na pasta `icons/`

### Publicar na Play Store via PWABuilder
1. Acesse [pwabuilder.com](https://pwabuilder.com)
2. Cole a URL do seu app hospedado
3. Clique em Android → Download
4. Faça upload do `.aab` no Google Play Console

## Tecnologias

- HTML5 / CSS3 / JavaScript (vanilla)
- Chart.js 4.4 (gráficos)
- localStorage (persistência de dados)
- Service Worker (offline)
- Web App Manifest (PWA)

## Licença

MIT — livre para uso pessoal e comercial.
