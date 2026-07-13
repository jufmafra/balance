# Balancê 🥗

Site institucional e de produto da **Balancê** — uma plataforma de planos de
alimentação saudável personalizados, convertido a partir de um design em PDF
para um projeto estático pronto para o **GitHub Pages**.

> Este projeto foi gerado a partir de um mockup de design (PDF/Figma). O
> conteúdo textual foi reconstruído a partir das telas do design; ajuste os
> textos, preços e imagens conforme a necessidade real do produto.

## ✨ Páginas incluídas

| Arquivo         | Descrição                                              |
|------------------|--------------------------------------------------------|
| `index.html`     | Página inicial — hero, valores, sobre, planos, cardápio, depoimentos |
| `planos.html`    | Planos de assinatura (Pequenos Exploradores, Eat & Match, Balancê+) |
| `menu.html`      | Cardápio completo com filtros e montagem de refeições semanais |
| `sobre.html`     | História, valores, equipe e produtores parceiros        |
| `blog.html`      | Listagem de artigos de nutrição e dicas                 |
| `faq.html`       | Perguntas frequentes                                    |

## 🎨 Estrutura do projeto

```
balance-site/
├── index.html
├── planos.html
├── menu.html
├── sobre.html
├── blog.html
├── faq.html
├── css/
│   └── style.css       # tokens de cor/tipografia + todos os estilos
├── js/
│   └── main.js          # menu mobile, acordeão do FAQ, filtros, carrinho
├── assets/
│   └── img/
│       └── favicon.svg
└── .github/
    └── workflows/
        └── pages.yml     # deploy automático no GitHub Pages
```

Não há build step: é HTML, CSS e JavaScript puros, então basta abrir
`index.html` no navegador para testar localmente, ou publicar a pasta
inteira no GitHub Pages.

## 🚀 Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex.: `balance-site`).
2. Suba todos os arquivos deste projeto para a branch `main`:
   ```bash
   git init
   git add .
   git commit -m "Primeira versão do site Balancê"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/balance-site.git
   git push -u origin main
   ```
3. No GitHub, vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Source: GitHub Actions**
   (o workflow em `.github/workflows/pages.yml` já está pronto — ele
   apenas publica os arquivos estáticos, sem necessidade de build).
   - Alternativamente, escolha **Source: Deploy from a branch**, branch
     `main`, pasta `/ (root)`.
5. Aguarde alguns instantes e acesse:
   `https://SEU_USUARIO.github.io/balance-site/`

## 🛠️ Rodando localmente

Basta abrir o arquivo `index.html` diretamente no navegador, ou usar um
servidor local simples:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## 🧩 Próximos passos sugeridos

- Substituir os blocos de ícone/gradiente por fotos reais dos pratos e
  da marca.
- Conectar os formulários (cadastro, checkout, questionário de
  preferências) a um backend real.
- Revisar preços, nomes de pratos e textos institucionais com o time
  de produto.
- Adicionar meta tags de Open Graph para compartilhamento em redes
  sociais.

## 📄 Licença

Distribuído sob a licença MIT — veja [`LICENSE`](LICENSE).
