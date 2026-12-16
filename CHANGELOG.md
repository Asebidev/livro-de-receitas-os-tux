# Changelog

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato segue o padrão Keep a Changelog (https://keepachangelog.com/pt-BR/)
e o projeto adota o Versionamento Semântico (https://semver.org/lang/pt-BR/).

## [Unreleased]

## [1.0.0] - 2026-12-16

### Added

- Estrutura inicial do livro, com `README.md`, `CONTRIBUTING.md` e `menu.md` como menu principal de navegação.
- Categorias Saladas, Carnes, Sopas, Massas e Sobremesas.
- Receitas de Saladas criadas pela equipe: Salada Tropical (#4), Salada Presunto Parmesão (#57) e Salada Sunomono (#55).
- Receitas de Carnes criadas pela equipe: Galinha da Angola Ensopada (#8), Bife Acebolado (#23), Strogonoff de Frango (#31) e Carne de Cnidário (#48).
- Receitas de Sopas criadas pela equipe: Sopa Cremosa de Coração (#11) e Sopa de Macaco (#29).
- Receitas de Massas criadas pela equipe: Quiche Rústica de Batata e Queijo (#6) e Pão com Pão (#28).
- Receitas de Sobremesas criadas pela equipe: Pudim de Leite (#2), Canjica do Igor (#16), Torta de Maçã (#14), Sorbet Arco-Íris (#21), Monster com Leite versão caseira (#18), Bolo de Fubá Simples (#46), Bolo de Chocolate (#53) e Bolo de Cenoura (#59).
- Receita externa Macarrão Alho e Óleo, enviada por @fredszn, da equipe Commit Quente (#64).
- Receita externa Lámen, enviada por @ThalysonWh, da equipe Commit Quente (#68).
- Receita externa Sopa de Morcego, enviada por @Hiagu, da equipe PacocaScript (#66).
- Receita externa Bife Wellington, enviada por @kellviny, da equipe Commit Quente (#75).
- Receita externa Vitamina de Ovo com Banana, enviada por @ElryanGomes, da equipe Os Panela (#62).
- Receita externa Salada de Grão-de-Bico, enviada por @Felipe-Silva7, da equipe Os Panela (#82).
- Proto-personas do público do livro em `docs/PERSONAS.md` (#36).
- Acordos de qualidade da equipe (Definition of Ready e Definition of Done) em `docs/DOD_DOR.md` (#49).
- Visão do produto em `docs/PRODUCT_VISION.md` (#85).
- Templates de Issue (Nova Receita) e de Pull Request na pasta `.github/` (#70).
- Relatório da revisão das contribuições externas em `docs/revisao-externa.md` (#73, #77, #80).

### Changed

- `CONTRIBUTING.md` agora informa quais tipos de receita não são aceitos no livro (#51).

### Fixed

- Removidos os arquivos `.gitkeep` das pastas de categoria que já tinham receitas (#25).
- Corrigida a posição do Lámen no `menu.md`, que aparecia em Saladas e agora está em Massas (#85).
- Adicionado o botão "Voltar à Categoria" na receita de Lámen (#85).

### Removed

- Removida uma receita de salada que não seguia as regras de conteúdo do livro (#61).

[Unreleased]: https://github.com/Asebidev/livro-de-receitas-os-tux/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Asebidev/livro-de-receitas-os-tux/releases/tag/v1.0.0
