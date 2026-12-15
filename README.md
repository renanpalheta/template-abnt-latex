<div align="center">

# 🎓 Template ABNT em LaTeX

### Documentação acadêmica como código: versionada, reproduzível e compilada por pipeline

![LaTeX](https://img.shields.io/badge/LaTeX-pdfLaTeX%20%7C%20XeLaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![ABNT](https://img.shields.io/badge/ABNT-abnTeX2-1f6feb?style=for-the-badge)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-2ea44f?style=for-the-badge)

[![Build](https://github.com/renanpalheta/template-abnt-latex/actions/workflows/compilar.yml/badge.svg)](https://github.com/renanpalheta/template-abnt-latex/actions/workflows/compilar.yml)

**[🚀 Usar este template](https://github.com/renanpalheta/template-abnt-latex/generate)** &nbsp;•&nbsp;
**[☁️ Abrir no Overleaf](https://www.overleaf.com/docs?snip_uri=https://github.com/renanpalheta/template-abnt-latex/archive/refs/heads/main.zip)** &nbsp;•&nbsp;
**[🐛 Reportar problema](https://github.com/renanpalheta/template-abnt-latex/issues)**

</div>

---

> [!WARNING]
> **Leia antes de usar.** Este template usa a classe **abnTeX2**, que implementa as normas ABNT conforme as edições em vigor quando foi escrita (por exemplo, a NBR 14724:2011). A ABNT publicou revisões depois disso, como a **NBR 14724:2024** (trabalhos acadêmicos) e a **NBR 10520:2023** (citações), que o abnTeX2 **ainda não contempla**. O resultado pode, portanto, divergir da norma atual. Além disso, muitas instituições têm exigências próprias.
> 👉 **Confira sempre o manual de normalização da sua instituição** e ajuste `config/instituicao.tex` quando necessário.

> [!NOTE]
> **Escopo:** TCC, monografia, dissertação e tese. **Artigos científicos não estão cobertos**: seguem outra norma (NBR 6022) e outra estrutura (sem capa, folha de rosto nem sumário), e muitas revistas exigem o próprio modelo.

## 🧭 Navegação rápida

| | | |
|---|---|---|
| [✨ Por que usar](#por-que) | [🚀 Começando](#comecando) | [🧩 Passo a passo](#passo-a-passo) |
| [🔀 Qual motor escolher](#motor) | [🛠️ Instalação](#instalacao) | [⚙️ Compilação e CI/CD](#cicd) |
| [🧑‍💻 VSCode](#vscode) | [🩺 Problemas comuns](#problemas) | [🤝 Contribuindo](#contribuindo) |
| [🤖 Claude Code](#claude-code) | | |

<a id="por-que"></a>
## ✨ Por que usar

Você preenche **um arquivo** com os dados do trabalho, escreve os capítulos e o pipeline entrega o PDF: capa, folha de rosto, folha de aprovação, sumário, listas, citações e referências já formatados.

| | Recurso | O que entrega |
|---|---|---|
| 🎓 | **Todos os tipos de trabalho** | TCC, monografia, dissertação e tese, com a folha de rosto ajustada automaticamente |
| 🔀 | **Dois motores** | pdfLaTeX e XeLaTeX com o mesmo conteúdo; você só troca o comando |
| 🏛️ | **Camada por instituição** | `config/instituicao.tex` e `config/instituicoes/` para o que foge da ABNT |
| 📚 | **Referências em BibTeX** | exporta do Zotero e as citações saem no padrão ABNT |
| 🔁 | **CI/CD pronto** | GitHub Actions compila o PDF com os dois motores a cada push |
| 📦 | **Estrutura modular** | um arquivo por seção, fácil de versionar e revisar com Git |

### 🗺️ Como funciona o pipeline

```mermaid
flowchart LR
    A["📝 config/dados.tex<br/>+ capitulos/"] --> B["🔧 latexmk"]
    R["📚 referencias.bib"] --> B
    B --> C{"🔀 Motor"}
    C -->|pdfLaTeX| D["📄 main.pdf"]
    C -->|XeLaTeX| D
    G["⚙️ GitHub Actions"] -.->|compila a cada push| B
    D --> H["📦 Artefato para download"]
```

## 🗂️ Estrutura

```
.
├── main.tex                      # arquivo principal (só reúne as partes)
├── config/
│   ├── dados.tex                 # 👉 EDITE: título, autor, instituição, tipo, fonte
│   ├── instituicao.tex           # ajustes específicos da sua instituição (opcional)
│   ├── instituicoes/             # modelos por instituição (contribuições da comunidade)
│   ├── natureza.tex              # texto da folha de rosto por tipo de trabalho
│   ├── motor.tex                 # escolhe as fontes conforme o motor (não edite)
│   ├── fontes-pdflatex.tex       # fontes para pdfLaTeX (TeX Gyre)
│   └── fontes-xelatex.tex        # fontes para XeLaTeX (Times/Arial ou TeX Gyre)
├── pre-textuais/                 # capa, folha de rosto, ficha, aprovação, dedicatória,
│                                 # agradecimentos, epígrafe, resumo, abstract, listas
├── capitulos/                    # 👉 EDITE: o texto do trabalho
├── pos-textuais/                 # apêndices e anexos
├── referencias.bib               # 👉 EDITE: suas referências
├── figuras/                      # imagens
├── anexos/                       # PDFs que serão incluídos como anexo
├── fontes/                       # 👉 seus PDFs de pesquisa (ficam só na sua máquina)
├── CLAUDE.md                     # regras para quem usa o Claude Code no projeto
└── .github/workflows/            # pipeline que compila o PDF
```

<a id="comecando"></a>
## 🚀 Começando

<details open>
<summary><b>☁️ Opção 1: Overleaf (sem instalar nada)</b></summary>

1. Baixe este repositório como `.zip` (**Code → Download ZIP**).
2. No [Overleaf](https://www.overleaf.com/), vá em **New Project → Upload Project** e envie o `.zip`.
3. Em **Menu → Compiler**, escolha **pdfLaTeX** ou **XeLaTeX**.
4. O documento principal deve ser `main.tex`.

</details>

<details>
<summary><b>💻 Opção 2: no seu computador</b></summary>

1. Instale uma distribuição LaTeX ([veja a instalação](#instalacao)).
2. Clone o repositório (ou use o botão **Use this template**):
   ```bash
   git clone https://github.com/renanpalheta/template-abnt-latex.git
   cd template-abnt-latex
   ```
3. Compile:
   ```bash
   latexmk -pdf main.tex
   ```

</details>

<details>
<summary><b>🐙 Opção 3: crie o seu repositório a partir do template</b></summary>

Clique em **[Use this template](https://github.com/renanpalheta/template-abnt-latex/generate)**. Você ganha um repositório novo e limpo, já com o pipeline que compila o seu PDF a cada commit.

</details>

<a id="passo-a-passo"></a>
## 🧩 Passo a passo

### 1️⃣ Preencha `config/dados.tex`

| Campo | O que colocar |
|---|---|
| `\tipoDoTrabalho` | `tcc`, `monografia`, `dissertacao` ou `tese` |
| `\fonteABNT` | `times` ou `arial` |
| `\titulo`, `\autor`, `\orientador`, `\coorientador` | Dados do trabalho (o coorientador é opcional) |
| `\local`, `\data` | Cidade e ano |
| `\instituicao` | Nome completo na capa (use `\par` para quebrar linha) |
| `\instituicaoCurta` | Nome curto usado no texto da folha de rosto |
| `\curso` | Curso ou programa de pós-graduação |
| `\grau` | Título pretendido (ex.: *Bacharel em Engenharia da Computação*) |

O texto da folha de rosto muda sozinho conforme `\tipoDoTrabalho`. Se a sua instituição pede outra redação, edite `config/natureza.tex`.

### 2️⃣ Escreva

- **Capítulos:** edite os arquivos de `capitulos/` e acrescente novos em `main.tex` com `\input{capitulos/nome}`.
- **Pré-textuais:** edite os de `pre-textuais/`. Os opcionais (dedicatória, agradecimentos, epígrafe, listas) saem comentando a linha `\input` em `main.tex`.
- **Exemplos prontos** de citação longa, figura, tabela (padrão IBGE), equação e alíneas estão em `capitulos/02-referencial-teorico.tex`.

> [!TIP]
> Nunca comece o texto com um colchete `[` logo depois de `\begin{resumo}`, `\begin{agradecimentos}` ou de um `\item`. O LaTeX entende como argumento opcional e a formatação quebra.

### 3️⃣ Referências e citações

O LaTeX não lê PDFs para gerar citações. As referências vêm do arquivo `referencias.bib`:

1. Organize seus artigos e livros no **Zotero** (ou Mendeley) e exporte a coleção em **BibTeX** para `referencias.bib`.
2. No texto, cite pela chave da entrada:

| Comando | Resultado |
|---|---|
| `\cite{gil2017}` | (GIL, 2017) |
| `\citeonline{gil2017}` | Gil (2017) |
| `\cite[p.~10]{gil2017}` | (GIL, 2017, p. 10) |

3. Só entram em "Referências" as obras que você citou.

**PDFs como anexo ou ficha catalográfica:** use `\includepdf` (exemplos comentados em `pos-textuais/anexos.tex` e `pre-textuais/ficha-catalografica.tex`). Se a sua instituição não exige ficha catalográfica, siga a instrução em `pre-textuais/folha-rosto.tex`.

### 4️⃣ Ajuste para a sua instituição

Use `config/instituicao.tex` para margens, espaçamento, recuos e capa personalizada. Ele é carregado por último e sobrescreve os padrões.

<a id="claude-code"></a>
## 🤖 Escrevendo com o Claude Code (opcional)

Se você usa o [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), pode abri-lo na pasta do projeto e trabalhar as ideias do trabalho pelo terminal. O arquivo `CLAUDE.md` da raiz já explica ao Claude Code como o projeto funciona.

```bash
cd template-abnt-latex
claude
```

### 🔄 Das fontes ao documento

```mermaid
flowchart LR
    A["📚 PDFs em fontes/<br/>(só na sua máquina)"] --> B["🤖 Claude Code<br/>lê, resume e localiza trechos"]
    B --> C["✍️ Você escreve em capitulos/"]
    C --> D["🔖 citação + referencias.bib"]
    D --> E["🔧 latexmk"]
    E --> F["📄 main.pdf"]
```

1. **Guarde** os PDFs de pesquisa na pasta `fontes/` (veja o [`fontes/README.md`](fontes/README.md)). O `.gitignore` impede que eles vão para o GitHub.
2. **Peça ajuda** ao Claude Code para resumir um artigo, achar um trecho ou relacionar as fontes ao seu tema.
3. **Escreva** a ideia ou citação no capítulo em `capitulos/` e registre a obra em `referencias.bib`.
4. **Cite** com `\cite{chave}` ou `\citeonline{chave}` e **gere** o documento com `latexmk -pdf main.tex`.

> [!IMPORTANT]
> **Cuidados ao usar IA no seu trabalho**
> - 🔎 **Confira tudo no PDF.** Trechos, números e citações resumidos pela IA precisam ser verificados na fonte, e nenhuma referência deve entrar sem que você a tenha encontrado.
> - 📝 **A autoria é sua.** Toda ideia de uma fonte precisa de citação. Parafrasear sem citar é plágio.
> - 🏛️ **Veja a política da sua instituição** sobre uso de IA em trabalhos acadêmicos: algumas exigem declarar o uso ou limitam o que pode ser gerado.
> - 🔒 **Dados sensíveis:** se o trabalho tiver dados confidenciais ou de pesquisa com pessoas, confirme que podem ser enviados a uma ferramenta de IA.
> - 🔑 **Conta própria:** cada pessoa usa o seu acesso ao Claude Code; este template não inclui isso.

<a id="motor"></a>
## 🔀 Qual motor escolher?

| Situação | Motor |
|---|---|
| Vai usar o Overleaf ou quer o caminho mais simples | **pdfLaTeX** |
| A instituição aceita Times ou Arial e você não quer instalar fontes | **pdfLaTeX** (usa TeX Gyre, equivalentes livres) |
| A instituição exige uma fonte específica, ou você precisa de Times New Roman/Arial originais | **XeLaTeX** |

Com XeLaTeX, o template usa Times New Roman ou Arial se estiverem instalados e, caso contrário, cai para TeX Gyre Termes/Heros. **Você não edita nenhum `.tex` para trocar de motor**: só muda o comando (ou o compilador no Overleaf).

> [!IMPORTANT]
> Ao trocar de motor, apague os arquivos auxiliares antes de recompilar: `latexmk -C`.

<a id="instalacao"></a>
## 🛠️ Instalação local

Você precisa de uma distribuição LaTeX com **abnTeX2**, **latexmk** e **BibTeX**. Para XeLaTeX, também as fontes (Times New Roman/Arial ou TeX Gyre).

<details>
<summary><b>🍎 macOS</b></summary>

```bash
brew install --cask mactex        # completo (~5 GB), recomendado
```

Alternativa leve (BasicTeX): `brew install --cask basictex` e depois `sudo tlmgr install <pacote>` para o que faltar (por exemplo `abntex2`, `latexmk`, `iftex`, `etoolbox`, `fontspec`, `tex-gyre`, `babel-portuges`, `hyphen-portuguese`, `pdfpages`, `microtype`, `lastpage`, `booktabs`).

Times New Roman e Arial já vêm no macOS.

</details>

<details>
<summary><b>🐧 Linux (Debian / Ubuntu)</b></summary>

```bash
sudo apt update
sudo apt install -y texlive-xetex texlive-publishers texlive-lang-portuguese \
  texlive-latex-extra texlive-fonts-recommended texlive-bibtex-extra \
  tex-gyre latexmk
```

> No Debian/Ubuntu o `tlmgr` fica desativado: instale os pacotes sempre pelo `apt`.

Opcional, para Times New Roman e Arial originais no XeLaTeX: `sudo apt install ttf-mscorefonts-installer && sudo fc-cache -fv`.

</details>

<details>
<summary><b>🎩 Linux (Fedora)</b></summary>

```bash
sudo dnf install -y texlive-scheme-medium texlive-abntex2 latexmk
```

</details>

<details>
<summary><b>🏹 Linux (Arch / Manjaro)</b></summary>

```bash
sudo pacman -S texlive-most texlive-langportuguese texlive-publishers
```

</details>

<details>
<summary><b>🪟 Windows</b></summary>

- **Opção A (recomendada): WSL2 com Ubuntu.** `wsl --install -d Ubuntu` (PowerShell como administrador), reinicie e siga as instruções de Debian/Ubuntu. No VSCode, use a extensão **Remote - WSL**.
- **Opção B: MiKTeX.** Baixe em <https://miktex.org/download>, instale e, em **Settings → General**, marque *Always install missing packages on the fly*. O MiKTeX instala o abnTeX2 sozinho na primeira compilação. Também é preciso ter **Perl** para o `latexmk`.

</details>

<a id="cicd"></a>
## ⚙️ Compilação e CI/CD

```bash
latexmk -pdf     main.tex     # pdfLaTeX
latexmk -xelatex main.tex     # XeLaTeX
latexmk -c                    # limpa auxiliares (mantém o PDF)
latexmk -C                    # limpa tudo, inclusive o PDF
```

O `latexmk` roda quantas passadas forem necessárias (sumário, referências cruzadas e bibliografia). O resultado é o `main.pdf`.

**Pipeline no GitHub:** o workflow `.github/workflows/compilar.yml` compila o documento com **pdfLaTeX e XeLaTeX** a cada push e pull request. Para baixar o PDF gerado: **Actions → execução mais recente → Artifacts**.

<a id="vscode"></a>
## 🧑‍💻 VSCode com LaTeX Workshop

<details>
<summary><b>Ver configuração recomendada</b></summary>

Instale a extensão **LaTeX Workshop** (`James-Yu.latex-workshop`) e adicione ao `settings.json`:

```json
{
  "latex-workshop.latex.tools": [
    {
      "name": "latexmk-pdflatex",
      "command": "latexmk",
      "args": ["-pdf", "-synctex=1", "-interaction=nonstopmode", "-file-line-error", "%DOC%"]
    },
    {
      "name": "latexmk-xelatex",
      "command": "latexmk",
      "args": ["-xelatex", "-synctex=1", "-interaction=nonstopmode", "-file-line-error", "%DOC%"]
    }
  ],
  "latex-workshop.latex.recipes": [
    { "name": "latexmk (pdfLaTeX)", "tools": ["latexmk-pdflatex"] },
    { "name": "latexmk (XeLaTeX)", "tools": ["latexmk-xelatex"] }
  ],
  "latex-workshop.latex.recipe.default": "first",
  "latex-workshop.latex.autoBuild.run": "onSave",
  "latex-workshop.view.pdf.viewer": "tab"
}
```

Para trocar de motor, use **TeX → Build with recipe**. Atalhos: `Cmd/Ctrl+Alt+B` compila e `Cmd/Ctrl+Alt+V` abre o PDF.

</details>

<a id="problemas"></a>
## 🩺 Problemas comuns

<details>
<summary><b>Ver a tabela de erros e soluções</b></summary>

| Mensagem | Causa e solução |
|---|---|
| `File 'abntex2.cls' not found` | abnTeX2 não instalado. Instale `texlive-publishers` (Linux), `tlmgr install abntex2` (macOS BasicTeX) ou deixe o MiKTeX instalar. |
| `File 'tgtermes.sty' not found` | Faltam as fontes TeX Gyre. Instale `tex-gyre` (Linux) ou `tlmgr install tex-gyre`. |
| `tlmgr: user mode not initialized` (Debian/Ubuntu) | O `tlmgr` não funciona com TeX Live do `apt`. Instale os pacotes pelo `apt`. |
| Citações aparecem como `(?)` | Compile de novo, ou use `latexmk`, que roda o BibTeX automaticamente. Confira se a chave existe em `referencias.bib`. |
| Sumário vazio | Compile 2 ou 3 vezes (o `latexmk` já faz isso). |
| Erro estranho depois de trocar de motor | Rode `latexmk -C` e compile de novo. |
| Título de página errado ou lista desalinhada | Não comece o texto com `[` logo após `\begin{resumo}`, `\begin{agradecimentos}` ou `\item`. |
| Avisos `brazil is deprecated` e `\uppercase` | Vêm do próprio abnTeX2 em versões novas do TeX Live. Não afetam o PDF. |

</details>

<a id="contribuindo"></a>
## 🤝 Contribuindo

Contribuições são bem-vindas, principalmente **modelos por instituição**:

- [ ] Faça um fork e crie uma branch
- [ ] Para uma nova instituição, adicione `config/instituicoes/<sigla>.tex` com o que difere da ABNT e explique, no PR, como ativá-lo
- [ ] Confirme que compila com **pdfLaTeX e XeLaTeX** (o pipeline faz isso nos pull requests)
- [ ] Abra o pull request citando a norma ou o manual da instituição, quando houver

### 🔭 Ideias para o futuro

- [ ] Adequação à **NBR 14724:2024** e à **NBR 10520:2023**
- [ ] Modelos de instituições em `config/instituicoes/`
- [ ] Modelo separado para artigos científicos

## 👤 Autor

<div align="center">

**Renan Palheta**

[![GitHub](https://img.shields.io/badge/GitHub-renanpalheta-181717?style=flat&logo=github)](https://github.com/renanpalheta)

Se este template ajudou você, deixe uma ⭐ no repositório!

</div>

## 📜 Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
