# Instruções do projeto (Claude Code)

Este repositório é um **template LaTeX ABNT** (abnTeX2) para trabalhos acadêmicos: TCC, monografia, dissertação e tese. A pessoa que o usa é a autora do trabalho; seu papel é **ajudar a organizar ideias, revisar e manter o documento compilando**, não escrever o trabalho no lugar dela.

## Onde editar

- `config/dados.tex`: título, autor, orientador, instituição, curso, tipo de trabalho e fonte.
- `capitulos/`: o texto do trabalho (um arquivo por capítulo; novos capítulos entram em `main.tex` com `\input{capitulos/nome}`).
- `pre-textuais/`: resumo, abstract, dedicatória, agradecimentos, epígrafe, listas.
- `pos-textuais/`: apêndices e anexos.
- `referencias.bib`: referências.
- `config/instituicao.tex`: ajustes exigidos pela instituição que fogem da ABNT.

Não altere `config/motor.tex`, `config/fontes-*.tex`, `config/natureza.tex` nem o workflow em `.github/` sem a pessoa pedir.

## Compilação

- `latexmk -pdf main.tex` (pdfLaTeX) ou `latexmk -xelatex main.tex` (XeLaTeX).
- Ao trocar de motor, rode antes `latexmk -C`.
- Se der erro, leia o `main.log`, corrija o `.tex` e compile de novo.

## Regras de citação e fontes (importantes)

- **Nunca invente** referências, autores, dados, números nem citações. Se não encontrar ou não conseguir confirmar algo, diga isso claramente.
- As fontes de pesquisa ficam em `fontes/` (PDFs locais, não versionados). Ao usar uma ideia ou citação, indique **de qual arquivo e de qual página** ela veio, para a pessoa conferir.
- Toda ideia retirada de uma fonte precisa de citação no texto (`\cite{chave}` ou `\citeonline{chave}`) e da entrada correspondente em `referencias.bib`. Citação direta de até três linhas vai entre aspas, com página; as maiores usam o ambiente `citacao`.
- Não copie trechos longos das fontes. Ajude a resumir e relacionar as ideias, mas o texto final deve ser da autora.
- Confira que toda chave usada com `\cite` existe em `referencias.bib`.

## Armadilhas do LaTeX neste template

- Não comece o texto com um colchete `[` logo depois de `\begin{resumo}`, `\begin{agradecimentos}`, `\begin{citacao}` ou de um `\item`: o LaTeX entende como argumento opcional e quebra a formatação.
- Tudo entre `[colchetes]` nos arquivos de exemplo é placeholder para ser substituído.

## Autoria e instituição

- Lembre a pessoa de conferir o **manual de normalização da instituição** e a **política de uso de IA** dela (algumas exigem declarar o uso).
- O template segue o abnTeX2 e pode divergir da NBR 14724:2024 e da NBR 10520:2023. Não afirme que o resultado está 100% de acordo com a norma atual.
- Não envie dados confidenciais ou de pesquisa com pessoas a nenhuma ferramenta sem a pessoa confirmar que pode.
- Não faça `git commit` nem `git push` sem a pessoa pedir.
