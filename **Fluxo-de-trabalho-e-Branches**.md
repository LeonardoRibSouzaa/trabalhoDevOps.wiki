# Fluxo de trabalho e Branches

## Modelo de branches
- **main** — versão estável do projeto.
- **desenvolvimento** — integração das funcionalidades antes de chegar à main.
- **feat/*** — uma branch por funcionalidade (ex.: feat/frontend, feat/docker).
- **docs/*** — alterações de documentação (ex.: docs/readme, docs/license).

## Fluxo
1. Criar uma branch de feature a partir de `desenvolvimento`.
2. Fazer os commits na branch de feature.
3. Abrir Pull Request da feature para `desenvolvimento`.
4. Após revisão, mesclar. Ao final, PR de `desenvolvimento` para `main`.

## Padrão de mensagens de commit (Conventional Commits)
`feat:` nova funcionalidade · `fix:` correção · `docs:` documentação ·
`ci:` pipeline/integração contínua · `chore:` tarefas de manutenção

Exemplo: `docs: adicionar instruções de instalação e execução`

## Resolução de conflito
Foi feita uma demonstração de conflito de merge editando a mesma linha do
README.md em duas branches, resolvido manualmente removendo os marcadores
`<<<<<<<`, `=======` e `>>>>>>>` e concluído com um commit de merge.