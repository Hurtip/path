# Path

**Português** | [English](README.en.md)

Uma biblioteca leve para manipulação de caminhos de arquivos e diretórios,
escrita inteiramente em Hurtip.

## Sobre

A Path foi desenvolvida para fornecer funcionalidades reutilizáveis de
manipulação textual de caminhos, sem depender de implementações nativas em C ou
C++.

O projeto também contribui para a evolução da Hurtip, identificando necessidades
reais da linguagem durante o desenvolvimento de bibliotecas independentes.

## Estado do projeto

- **Status:** desenvolvimento experimental temporariamente pausado.
- **Versão planejada:** `v0.1.0-alpha.1`.
- **Progresso da implementação:** 87,5%.
- **Funções implementadas:** 7 de 8.
- **Casos verificados manualmente:** 78 de 78.

O desenvolvimento foi temporariamente pausado para priorizar a evolução dos
recursos de manipulação de arrays na Hurtip.

Consulte a [documentação de desenvolvimento](docs/development-status.md) para
mais informações.

## Funcionalidades

| Função           | Descrição                              | Estado       |
| ---------------- | -------------------------------------- | ------------ |
| `filename()`     | Extrai o nome do arquivo               | Implementada |
| `extension()`    | Extrai a extensão do arquivo           | Implementada |
| `stem()`         | Extrai o nome sem a extensão           | Implementada |
| `parent()`       | Retorna o caminho do diretório pai     | Implementada |
| `join()`         | Combina dois caminhos                  | Implementada |
| `hasExtension()` | Verifica a extensão de um arquivo      | Implementada |
| `isAbsolute()`   | Verifica se um caminho é absoluto      | Implementada |
| `normalize()`    | Normaliza os componentes de um caminho | Planejada    |

## Exemplo de utilização

```hurtip
load "src/path.hurtip"

view(path.filename("/home/user/foto.png"))
view(path.extension("foto.png"))
view(path.stem("foto.png"))
view(path.parent("/home/user/foto.png"))
view(path.join("/home/user", "Downloads"))
view(path.hasExtension("foto.png", "png"))
view(path.isAbsolute("/home/user"))
```

## Compatibilidade

A implementação inicial utiliza os recursos disponíveis na linguagem Hurtip e
adota o formato de caminhos POSIX.

A biblioteca realiza operações exclusivamente textuais, sem acessar ou modificar
diretamente o sistema de arquivos.

## Estrutura do projeto

```text
path/
├── docs/
│   └── development-status.md
├── examples/
├── src/
│   └── path.hurtip
├── tests/
│   └── path_test.hurtip
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Documentação

- [Wiki oficial da Path](https://github.com/Hurtip/path/wiki)
- [Estado de desenvolvimento](docs/development-status.md)
- [Histórico de alterações](CHANGELOG.md)
- [Repositório oficial da Hurtip](https://github.com/Hurtip/Hurtip)

## Contribuições

Contribuições, sugestões, relatos de problemas e propostas de melhorias são
bem-vindos.

A Path faz parte do desenvolvimento do ecossistema de bibliotecas da Hurtip.

## Licença

Distribuído sob a licença [MIT](LICENSE).
