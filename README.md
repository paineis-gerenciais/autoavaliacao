# Autoavaliação

Dashboard HTML estático pronto para GitHub Pages usando **Deploy from a branch**.

## Estrutura correta do repositório

```text
repositório/
├── index.html
├── .nojekyll
└── README.md
```

Não use GitHub Actions para esta versão. Não envie arquivo ZIP direto para o repositório.

## Como publicar

1. Envie `index.html`, `.nojekyll` e `README.md` para a raiz do repositório.
2. Vá em `Settings → Pages`.
3. Em `Build and deployment`, selecione:
   - `Source`: Deploy from a branch
   - `Branch`: main
   - `Folder`: / root
4. Clique em `Save`.
5. Aguarde a publicação e acesse o link exibido em `Settings → Pages`.
