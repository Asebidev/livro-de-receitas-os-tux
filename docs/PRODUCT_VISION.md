# Visão do Produto: Livro de Receitas Colaborativo – Os Tux

> Documento que explica para quem o livro existe, que problema ele resolve e o que entra
> na versão 1.0.0. Deve ser revisado junto com `docs/PERSONAS.md` sempre que o público mudar.

## Declaração de visão

**Para** estudantes e famílias com pouco tempo para cozinhar,
**que** precisam de refeições simples, baratas e fáceis de seguir,
**o** Livro de Receitas Colaborativo – Os Tux
**é** um livro digital de receitas, gratuito e aberto, escrito em Markdown e publicado no GitHub,
**que** reúne receitas práticas organizadas por categoria e fáceis de navegar pelo celular ou pelo computador.
**Diferente** de sites de receitas cheios de anúncios ou de cadernos pessoais que ninguém mais consegue ler,
**nosso livro** é escrito em conjunto, segue um padrão único de receita e passa por revisão de pelo menos
3 pessoas antes de cada publicação.

## Público-alvo

O livro foi pensado para as personas descritas em [`PERSONAS.md`](PERSONAS.md):

| Persona | Quem é | O que procura no livro |
|---|---|---|
| **Jason** | 21 anos, estudante universitário, cozinha à noite e pelo celular | Receitas simples, econômicas e rápidas, de até 20 minutos |
| **Zelda** | 38 anos, motorista e mãe de dois filhos | Receitas práticas e acessíveis que agradem a família toda |

## Problema

- Falta de tempo para cozinhar durante a semana.
- Ingredientes caros e receitas com muitas etapas.
- Dificuldade de encontrar receitas variadas que agradem a todos.
- Receitas espalhadas em vários lugares, sem padrão e difíceis de achar de novo.

## Proposta de valor

- **Organização:** receitas separadas em categorias, com um menu principal (`menu.md`) que leva a todas elas.
- **Padrão único:** toda receita tem título, Ingredientes, Modo de Preparo e links de retorno.
- **Navegação simples:** de qualquer receita é possível voltar à categoria ou ao menu principal.
- **Qualidade revisada:** cada receita entra por Pull Request, com pelo menos 3 aprovações,
  seguindo a Definition of Done de [`DOD_DOR.md`](DOD_DOR.md).
- **Aberto a contribuições:** outras equipes podem enviar receitas por fork e Pull Request,
  seguindo o [`CONTRIBUTING.md`](../CONTRIBUTING.md).

## Escopo da versão 1.0.0

**O que entra:**

- Cinco categorias: Saladas, Carnes, Sopas, Massas e Sobremesas.
- Receitas escritas pela equipe e receitas recebidas de outras equipes da turma.
- Menu principal de navegação (`menu.md`) e `README.md` com a apresentação do projeto.
- Documentos de produto e de qualidade: personas, DoR/DoD e esta visão.
- Templates de Issue e Pull Request (`.github/`) e o registro das revisões externas (`docs/revisao-externa.md`).

**O que fica de fora nesta versão:**

- Site próprio, aplicativo ou busca por ingrediente: o livro é lido direto no GitHub.
- Fotos, vídeos e informações nutricionais.
- Avaliações ou comentários de leitores nas receitas.

## Indicadores de sucesso

- Todas as receitas listadas no `menu.md` abrem sem erro 404 no GitHub.
- Todas as receitas seguem o template definido no repositório.
- Todos os Pull Requests mesclados têm pelo menos 3 aprovações.
- O livro recebe e integra contribuições de outras equipes.
- Cada versão publicada tem tag, Release e registro no `CHANGELOG.md`.

## Próximos passos (depois da v1.0.0)

- Informar o tempo de preparo abaixo do título de cada receita, para atender Jason.
- Criar uma seção de receitas rápidas, de até 20 minutos.
- Indicar o rendimento em porções, para ajudar Zelda a cozinhar para a família.
- Validar as personas com leitores reais e atualizar este documento.
