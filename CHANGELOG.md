# Changelog

**Português** | [English](CHANGELOG.en.md)

Todas as alterações relevantes da biblioteca Path serão documentadas neste
arquivo.

O formato é baseado no
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o versionamento
segue o [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [Unreleased]

### Adicionado

- Estrutura inicial da biblioteca Path.
- `filename()` — extração do nome de arquivos.
- `extension()` — extração da extensão de arquivos.
- `stem()` — extração do nome sem a extensão.
- `parent()` — identificação do diretório pai.
- `join()` — composição de caminhos.
- `hasExtension()` — verificação de extensões.
- `isAbsolute()` — identificação de caminhos absolutos.
- Suporte à manipulação textual de caminhos no formato POSIX.
- Conjunto inicial de testes com 78 casos verificados manualmente.
- Documentação sobre o estado de desenvolvimento da biblioteca.

### Alterado

- Refatoração de `join()` para reutilizar `isAbsolute()`, reduzindo a duplicação
  de código.

### Pendente

- Implementação de `normalize()`.
- Automatização dos testes.
- Configuração da integração contínua.
- Documentação completa da API.
- Exemplos de utilização.
- Publicação da primeira versão experimental.

### Desenvolvimento

O desenvolvimento foi temporariamente pausado para priorizar a evolução dos
recursos de manipulação de arrays na Hurtip, especialmente os métodos `push()` e
`pop()`.

Mais informações estão disponíveis na
[documentação de desenvolvimento](docs/development-status.md).
