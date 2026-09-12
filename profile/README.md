<h1 align="center">DataForge</h1>

<p align="center">
  Uma linguagem de programação interpretada, de propósito geral,
  <br>escrita em Python <strong>sem uma única dependência externa</strong>.
</p>

<p align="center">
  <a href="https://dataforge-lang.vercel.app">Site</a> ·
  <a href="https://dataforge-lang.vercel.app/docs">Documentação</a> ·
  <a href="https://github.com/dataforge-df/docs">Docs em Markdown</a> ·
  <a href="https://github.com/estevam5s/DataForge">Código</a>
</p>

---

```dataforge
adopt Arcane.Vitrine as V
adopt Arcane.Database as Banco

db := Banco.connect("vendas.db")

mark @V.cache(validade := 120)
action receita_por_mes():
    yield Banco.aggregate(db, "vendas", {"receita": ["sum", "valor"]},
                          group_by := "mes", order_by := "mes")

action painel():
    V.titulo("Vendas", icone := "📊")
    V.metrica("Receita", "R$ 850.000", variacao := 18.0)
    V.grafico_barras(receita_por_mes(), x := "mes", y := "receita")
    V.frame(receita_por_mes())

V.rodar(painel, porta := 8501)
```

Isso é a aplicação inteira: banco, agregação em cache, painel no
navegador com gráfico em SVG. Sem HTML, sem JavaScript, sem build,
sem `pip install` de nada.

---

## Instalar

```bash
curl -fsSL https://dataforge-lang.vercel.app/instalar.sh | sh   # macOS e Linux
iwr -useb https://dataforge-lang.vercel.app/instalar.ps1 | iex  # Windows
docker run --rm -it estevan5s/dataforge repl                    # Docker
```

Ele cria uma venv em `~/.dataforge` — não toca no Python do sistema e
não pede `sudo`. Há também `.deb`, PKGBUILD para Arch e instalador para
Windows em [/download](https://dataforge-lang.vercel.app/download).

---

## O que ela tem

| | |
|---|---|
| **A linguagem** | lexer, parser recursivo descendente, AST tipada, analisador estático e interpretador próprios. 81 palavras reservadas, e nenhuma vem de outra linguagem |
| **A biblioteca** | 38 módulos, 1325 símbolos — web, banco, dados, ML, Parquet, planilha, criptografia, concorrência |
| **As ferramentas** | 43 comandos: `check`, `test --cobertura`, `fmt`, `lint`, `debug`, `lsp`, `profile`, gerenciador de pacotes, conversor de Python |
| **Os frameworks** | **Kiln** (sites e APIs, com upload, SSE e WebSocket) e **Vitrine** (painéis — um programa de cima para baixo vira uma página web) |
| **A verificação** | 2037 testes, 227 exercícios que se conferem com `assert`, 44 programas de exemplo, 636 blocos de documentação que compilam |

O analisador estático **atravessa arquivos**: `P.naoExiste()` e
`P.criar(1, 2, 3)` são acusados antes de rodar, mesmo quando `P` vem de
outro `.df`. É a checagem que mais importa em sistema grande — num
arquivo de 40 linhas o erro aparece na primeira execução; num de 200
arquivos, aparecia em produção.

---

## Zero dependência, de verdade

Nada em `dataforge/` importa fora da biblioteca padrão do Python. Isso
inclui:

- os drivers de PostgreSQL, MySQL, MariaDB, MongoDB e Redis — um arquivo
  por protocolo, sobre socket
- o Parquet, com os metadados em Thrift escritos à mão
- o `.xlsx`, que é um ZIP com XML dentro
- o ChaCha20-Poly1305 (RFC 8439)
- o WebSocket (RFC 6455)
- os gráficos, que são SVG escrito no servidor

O custo foi escrevê-los. O que se ganha é que `pip install dataforge`
funciona numa máquina sem compilador, e a versão de um driver nunca
briga com a de outro pacote.

E quando a biblioteca não alcança, `adopt Python.numpy as np` alcança
qualquer biblioteca do Python — sem conversão: um `ndarray` continua um
`ndarray`.

---

## Repositórios

| Repositório | O quê |
|---|---|
| [**docs**](https://github.com/dataforge-df/docs) | a documentação em Markdown: instalação, tutorial, referência, biblioteca, Kiln, Vitrine, banco de dados, testes, arquitetura e roadmap |

O código da linguagem vive em
[estevam5s/DataForge](https://github.com/estevam5s/DataForge).

---

## Licença

MIT.
