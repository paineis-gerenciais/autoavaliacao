# Autoavaliação

Versão com a logo Motriz, pronta para GitHub Pages usando **Deploy from a branch**.

## Estrutura correta do repositório

```text
repositório/
├── index.html
├── .nojekyll
└── README.md
```

## Como publicar

1. Envie `index.html`, `.nojekyll` e `README.md` para a raiz do repositório.
2. Apague a pasta `.github/workflows`, se existir.
3. Vá em `Settings → Pages`.
4. Em `Build and deployment`, selecione:
   - `Source`: Deploy from a branch
   - `Branch`: main
   - `Folder`: / root
5. Clique em `Save`.
