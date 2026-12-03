# Status de desenvolvimento — Path

## 1. Objetivo

A Path é uma biblioteca independente, escrita inteiramente em Hurtip, destinada
à manipulação de caminhos de arquivos e diretórios.

Além de fornecer funcionalidades reutilizáveis, seu desenvolvimento tem como
objetivo explorar os recursos atuais da linguagem, identificar limitações e
contribuir para sua evolução a partir de necessidades reais.

## 2. Estado atual

- Versão planejada: `v0.1.0-alpha.1`
- Status: desenvolvimento temporariamente pausado.
- Progresso da implementação: 87,5%.
- Funções implementadas: 7 de 8.
- Casos verificados manualmente: 78 de 78.
- Branch: `feature/initial-implementation`.

## 3. Funcionalidades

| Função           | Estado                  |
| ---------------- | ----------------------- |
| `filename()`     | Implementada e validada |
| `extension()`    | Implementada e validada |
| `stem()`         | Implementada e validada |
| `parent()`       | Implementada e validada |
| `join()`         | Implementada e validada |
| `hasExtension()` | Implementada e validada |
| `isAbsolute()`   | Implementada e validada |
| `normalize()`    | Pendente                |

## 4. Motivo da pausa

Durante o planejamento da função `normalize()`, identificamos limitações
relacionadas à manipulação de arrays na Hurtip.

A implementação atual permite criar arrays, acessar e modificar elementos por
índice e realizar expansão dinâmica. Entretanto, ainda não oferece métodos
específicos para adicionar, remover e consultar elementos de maneira mais
conveniente.

Embora seja possível implementar a normalização utilizando uma pilha lógica com
controle manual de índices, optamos por avaliar a implementação desses recursos
diretamente na linguagem.

Essa decisão busca evitar complexidade desnecessária na biblioteca, melhorar a
legibilidade do código e beneficiar o desenvolvimento de outras bibliotecas no
futuro.

A pausa representa uma decisão de desenvolvimento, e não uma impossibilidade
técnica de continuar a implementação da Path.

## 5. Recursos identificados

### Manipulação de arrays

- [ ] `push()` — adicionar elementos ao final de um array.
- [ ] `pop()` — remover e retornar o último elemento.
- [ ] `remove()` — remover um elemento por índice.
- [ ] `contains()` — verificar a existência de um elemento.

### Manipulação de strings

- [ ] Avaliar a implementação de `string.split()` para facilitar a separação de
      componentes textuais.

Os métodos `push()` e `pop()` possuem prioridade para a implementação de
`normalize()`.

Os demais recursos representam oportunidades de evolução identificadas durante o
desenvolvimento, mas não são necessariamente dependências obrigatórias da Path.

## 6. Próximas etapas

- [ ] Elaborar uma proposta técnica para os métodos de arrays.
- [ ] Avaliar os impactos na arquitetura da Hurtip.
- [ ] Implementar e validar os novos recursos da linguagem.
- [ ] Retomar o desenvolvimento da Path.
- [ ] Implementar `normalize()`.
- [ ] Automatizar os testes da biblioteca.
- [ ] Configurar a integração contínua.
- [ ] Documentar a API.
- [ ] Desenvolver exemplos de utilização.
- [ ] Atualizar o CHANGELOG.
- [ ] Realizar a revisão final.
- [ ] Publicar a versão `v0.1.0-alpha.1`.

## 7. Considerações finais

O desenvolvimento da Path faz parte de uma estratégia de expansão do ecossistema
da Hurtip por meio de bibliotecas independentes.

A identificação de limitações durante a construção dessas bibliotecas permite
orientar a evolução da linguagem com base em necessidades concretas, evitando a
implementação prematura de funcionalidades e a introdução de complexidade
desnecessária no interpretador.

O desenvolvimento será retomado após a avaliação e implementação dos recursos
necessários.
