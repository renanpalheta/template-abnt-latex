# 📚 fontes/

Coloque aqui os **PDFs de pesquisa** do seu trabalho (artigos, livros, normas, relatórios). Esta pasta é só para consulta: nada do que está nela entra no PDF final.

## ⚠️ Os PDFs não vão para o GitHub

O `.gitignore` do projeto ignora tudo o que estiver em `fontes/`, exceto este arquivo. Isso evita publicar material de terceiros (direitos autorais) e arquivos muito grandes. Seus PDFs ficam só na sua máquina.

## 🗂️ Sugestão de organização

Nomeie os arquivos de forma que você os reconheça depois:

```
fontes/
├── silva-2020-metodos-de-pesquisa.pdf
├── gil-2017-projetos-de-pesquisa.pdf
└── abnt-nbr-14724.pdf
```

## 🔄 Do PDF ao documento

1. **Guarde** o PDF aqui.
2. **Cadastre a obra** no Zotero (ou Mendeley) e exporte para `referencias.bib`, ou escreva a entrada à mão. Confira autor, ano, título e páginas.
3. **Use a ideia ou a citação** no capítulo em `capitulos/`, sempre com `\cite{chave}` ou `\citeonline{chave}` (e a página, quando for citação direta).
4. **Gere o documento** com `latexmk -pdf main.tex`.

## 🤖 Usando o Claude Code com as fontes

Se você usa o Claude Code, abra o terminal na pasta do projeto (`claude`) e peça coisas como:

- *"Resuma o artigo `fontes/silva-2020-metodos-de-pesquisa.pdf` e diga quais partes se relacionam com o meu capítulo de metodologia."*
- *"Procure no PDF trechos sobre [tema] e me diga em que página estão."*
- *"Confira se todas as chaves usadas com `\cite` em `capitulos/` existem em `referencias.bib`."*

> **Sempre confira no PDF** qualquer trecho, número ou citação antes de usar no texto, e não aceite referência que você não consiga encontrar. Parafrasear sem citar é plágio: toda ideia de uma fonte precisa da citação correspondente.
