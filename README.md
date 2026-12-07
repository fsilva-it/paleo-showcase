# PALEO

**Leitura de livros de registro civil: do PDF do assento aos campos estruturados, com exportação validada no formato oficial.**

## O problema

Escreventes digitavam à mão os dados de livros de nascimento, casamento, óbito e Livro E — horas por documento, com risco de erro de transcrição em ato que não admite errata fácil.

## O pipeline

1. Recebe o PDF (ou imagem) do livro
2. Segmenta os assentos automaticamente
3. Extrai os campos **com evidência** — página e posição de cada valor
4. Revisor humano confere campo a campo na interface
5. Exporta XML no formato exato do sistema oficial (DOC-Windows/DeMaria), **validado no XSD e testado com importação real**
6. Conferência automática de divergências bloqueia a exportação até aprovação

## Números

- **4 módulos:** Nascimento, Casamento, Óbito e Livro E
- **600+ testes automatizados**
- **91% de cobertura de código**

## Stack

TypeScript · React · PostgreSQL/RLS

## Capturas

![Revisão de página com documento e campos lado a lado](images/revisao.png)

## Veja mais

- [Página do projeto](https://fernandosousa.dev/projetos/paleo/) — telas da demonstração com dados fictícios
- Portfólio: [fernandosousa.dev](https://fernandosousa.dev)

---

*Demonstração com dados fictícios. Nenhum dado real de pessoas é usado em teste, captura ou repositório.*
