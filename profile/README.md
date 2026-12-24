<div align="center">

<img src="https://raw.githubusercontent.com/estevam5s/alloy-language/main/icone.png" alt="Alloy" width="104" />

# Alloy

**Uma linguagem de programação em Python puro, sem nenhuma dependência externa.** Lexer, parser, analisador estático e interpretador próprios, 98 módulos de biblioteca padrão, frameworks para web, painéis, desktop e celular, e mais de 7.100 testes rodando em Linux, macOS e Windows.

[![Site](https://img.shields.io/badge/Site-alloy.estevamsouza.com.br-1863DE?style=for-the-badge&labelColor=1f2937)](https://alloy.estevamsouza.com.br)
[![PyPI](https://img.shields.io/badge/PyPI-alloy--language-3775A9?style=for-the-badge)](https://pypi.org/project/alloy-language/)
[![Código](https://img.shields.io/badge/C%C3%B3digo-estevam5s%2FAlloy-181717?style=for-the-badge)](https://github.com/estevam5s/alloy)
[![Docs](https://img.shields.io/badge/Docs-em_Markdown-3a6475?style=for-the-badge)](https://github.com/dataforge-df/docs)

[Um programa](#um-programa-inteiro) · [Em números](#em-números) · [Instalar](#instalar) · [A linguagem](#a-linguagem) · [Frameworks](#frameworks) · [Arquitetura](#arquitetura) · [Zero dependência](#zero-dependência-de-verdade) · [Repositórios](#repositórios)

</div>

---

### Um programa inteiro

```alloy
adopt Arcane.Vitrine as V
adopt Arcane.Database as Banco

db := Banco.connect("vendas.db")

mark @V.cache(validade := 120)
action receita_por_mes():
    yield Banco.aggregate(db, "vendas", {"receita": ["sum", "valor"]},
                          group_by := "mes", order_by := "mes")

action painel():
    V.titulo("Vendas")
    V.metrica("Receita", "R$ 850.000", variacao := 18.0)
    V.grafico_barras(receita_por_mes(), x := "mes", y := "receita")
    V.frame(receita_por_mes())

V.rodar(painel, porta := 8501)
```

Isso é a aplicação inteira: banco, agregação em cache e painel no navegador com gráfico em SVG. Sem HTML, sem
JavaScript, sem build e sem `pip install` de nada além da própria linguagem.

### Em números

| | |
|---|---|
| **81** palavras reservadas, mais 32 contextuais | **231** funções embutidas, sem `adopt` |
| **98** módulos e **2.485** símbolos na biblioteca padrão | **71** comandos na CLI, em 7 grupos |
| **219** códigos de erro, cada um com `alloy explain` | **7.100+** testes em 7 ambientes da CI (Python 3.10 a 3.13) |
| **926** exercícios que se conferem com `assert` | **mais de 900** páginas de documentação, **3.904** trechos que rodam |
| **56** capítulos no livro, cada bloco executado no PDF | **177** snippets do VS Code, servidor de linguagem e depurador |
| **~170 mil** linhas de Python no núcleo e na biblioteca | **6×** mais rápida que o Python num laço numérico de 10 milhões |

### Instalar

```bash
curl -fsSL https://alloy.estevamsouza.com.br/instalar.sh | sh    # macOS e Linux
iwr -useb https://alloy.estevamsouza.com.br/instalar.ps1 | iex   # Windows
pip install alloy-language                                           # qualquer sistema com Python 3.10+
```

| Onde | Como |
|---|---|
| macOS (Intel e Apple Silicon) | instalador `curl`, `pip`, executável único |
| Linux (x86-64 e ARM64, glibc e musl) | instalador `curl`, `pip`, `.deb`, PKGBUILD, executável único; roda até sem Python instalado |
| Windows 10 e 11 | PowerShell, `pip`, Inno Setup, winget, Scoop, Chocolatey, executável único |
| Docker | imagem multi-estágio com usuário sem privilégio |
| Navegador | o interpretador inteiro no Pyodide: é o botão Executar de cada exemplo do site |
| Arduino UNO, UNO R4, Mega, ESP32 | `Arcane.IoT` pela serial, com Firmata próprio |
| Android | `alloy mobile apk` gera um APK assinado com WebView, sem Gradle |

### A linguagem

| Conceito | Alloy |
|---|---|
| `=` / `const` / `print` | `:=` / `steady` / `out` |
| `if` / `elif` / `else` | `given` / `orif` / `otherwise` |
| `for`, `while` | `cycle … from … to`, `cycle … in`, `persist` |
| `def` / `return`, gerador | `action` / `yield`, `stream action` com `emit` |
| `class` / `new`, dataclass, interface | `blueprint` / `spawn`, `record`, `trait` |
| `import` / `export` | `adopt` / `relay` (`adopt Python.numpy as np` traz qualquer biblioteca do Python) |
| `try` / `catch` / `finally`, `throw` | `monitor` / `handle` / `ensure`, `trigger` |
| `true` / `false` / `null` | `yes` / `no` / `void` |
| `Decimal("19.99")` | `19.99d` |

O analisador estático **atravessa arquivos**: chamar uma ação que não existe ou com o número errado de argumentos é
acusado antes de rodar, mesmo quando o módulo vem de outro `.al`.

### Frameworks

| Framework | Para | Em uma linha |
|---|---|---|
| **Kiln** | web | rotas, templates, middleware, HTTPS, HTTP/2, HTTP/3, upload, SSE e WebSocket, com testes sem socket |
| **Vitrine** | painéis e apps de dados | 213 componentes e 27 tipos de gráfico em SVG, sem JavaScript de terceiros |
| **Bigorna** | aplicações de mesa | telas, menus, atalhos e diálogos sobre Tk |
| **Brasa** | celular | PWA instalável com abas, lista tocável e recursos do aparelho |
| **Crucible** | testes | suítes, matchers, fixtures, dublês, banco isolado por teste e benchmark |

### Arquitetura

```mermaid
flowchart LR
  SRC[".al"] --> LX["Lexer"] --> PS["Parser<br/>recursivo descendente"] --> AST["AST tipada"]
  AST --> AN["Analisador estático<br/>entre arquivos"]
  AN --> IN["Interpretador"]
  IN --> STD["Biblioteca padrão<br/>98 módulos em Python puro"]
  IN --> PYB["Ponte com Python<br/>adopt Python.*"]
  STD --> FW["Kiln · Vitrine · Bigorna · Brasa · Crucible"]
```

### Zero dependência de verdade

Nada no núcleo importa fora da biblioteca padrão do Python. Isso inclui os drivers de PostgreSQL, MySQL, MariaDB,
MongoDB e Redis (um arquivo por protocolo, sobre socket), o Parquet com os metadados em Thrift, o `.xlsx`, o
ChaCha20-Poly1305, o WebSocket, HTTP/2 com HPACK, QUIC e HTTP/3, MQTT e os gráficos, que são SVG gerado no servidor.
O custo foi escrevê-los; o ganho é que a instalação funciona numa máquina sem compilador e a versão de um driver
nunca briga com a de outro pacote.

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white)
![Pyodide](https://img.shields.io/badge/Pyodide-3776AB?style=flat-square&logo=webassembly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

### Repositórios

#### Organização

| Repositório | O que tem | Acesso |
|---|---|---|
| [docs](https://github.com/dataforge-df/docs) | Documentação oficial do Alloy: instalação, tutorial, referência da linguagem, biblioteca padrão, framework web Kiln, Vitrine, banco de dados, testes, arquitetura do interpretador, estabilidade e roadmap. | público |
| [estevam5s/alloy-language](https://github.com/estevam5s/alloy-language) | a extensão do VS Code: servidor de linguagem, depurador, testes e snippets | público |

| Repositório | O que tem | Acesso |
|---|---|---|
| [estevam5s/alloy](https://github.com/estevam5s/alloy) | o código da linguagem: núcleo, biblioteca padrão, CLI, frameworks, exercícios, livro e instaladores | privado por enquanto |

Licença MIT.

### Contato

[alloy.estevamsouza.com.br](https://alloy.estevamsouza.com.br) · [PyPI](https://pypi.org/project/alloy-language/) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Alloy</sub>
