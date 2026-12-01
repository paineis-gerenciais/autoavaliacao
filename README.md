# Autoavaliação

Pronta para GitHub Pages usando **Deploy from a branch**.

## Estrutura correta do repositório

```text
repositório/
├── index.html
├── logo-esquerda.png
├── logo-direita.png
├── favicon.svg
├── favicon-32.png
├── .nojekyll
└── README.md
```

## Logos e ícone

- As duas logos do cabeçalho (tela, impressão e PDF) são carregadas dos
  arquivos `logo-esquerda.png` (Corpo de Bombeiros Militar de Mato Grosso)
  e `logo-direita.png` (Fundação Dom Cabral), na raiz do repositório. Para
  trocar a marca, basta substituir esses dois arquivos, mantendo os mesmos
  nomes. Não é preciso mexer no HTML. Se um dos arquivos não existir, o
  espaço da logo fica em branco e o painel continua funcionando.
- `favicon.svg` e `favicon-32.png` são o ícone dos Painéis Gerenciais na aba
  do navegador, copiado do repositório `padroes` (`marca/favicon.svg` e
  `marca/png/favicon-32.png`).

## Como publicar

1. Envie `index.html`, as logos, os ícones, `.nojekyll` e `README.md` para a raiz do repositório.
2. Apague a pasta `.github/workflows`, se existir.
3. Vá em `Settings → Pages`.
4. Em `Build and deployment`, selecione:
   - `Source`: Deploy from a branch
   - `Branch`: main
   - `Folder`: / root
5. Clique em `Save`.
