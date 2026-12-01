# Como contribuir

Este documento descreve como o trabalho é organizado neste repositório: fluxo, nomes de branch, mensagens de commit, pull requests e uso de issues.

## Fluxo de trabalho

1. Toda atividade começa com uma **issue** (tarefa, bug ou dúvida).
2. Crie uma **branch** a partir da `main` atualizada.
3. Faça **commits pequenos**, um por mudança lógica.
4. Abra um **pull request** ligado à issue.
5. O PR passa por **revisão** e pelos checks do pipeline.
6. Integração com **squash merge**. A branch é apagada após o merge.

A `main` é protegida: nada entra nela sem pull request.

## Branches

Formato: `prefixo/<nº-da-issue>-descricao-curta`

| Prefixo  | Uso                                     |
| -------- | --------------------------------------- |
| `feat/`  | Nova funcionalidade no sistema-alvo     |
| `fix/`   | Correção de defeito                     |
| `test/`  | Automação de testes                     |
| `docs/`  | Documentação de QA                      |
| `ci/`    | Pipeline e GitHub Actions               |
| `chore/` | Configuração e estrutura do repositório |

Exemplos:

- `test/12-login-api`
- `docs/3-analise-de-risco`
- `ci/18-pipeline-pr`

## Mensagens de commit

Padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/):

```
tipo(escopo): descrição
```

| Tipo       | Quando usar                                 |
| ---------- | ------------------------------------------- |
| `feat`     | Nova funcionalidade                         |
| `fix`      | Correção de defeito                         |
| `test`     | Criação ou ajuste de testes                 |
| `docs`     | Documentação                                |
| `ci`       | Pipeline                                    |
| `chore`    | Configuração, estrutura, dependências       |
| `refactor` | Mudança de código sem alterar comportamento |

Escopos: `api`, `db`, `e2e`, `perf`, `qa`, `ci`.

Regras:

- Descrição no imperativo, em minúscula, sem ponto final.
- Até cerca de 72 caracteres.
- Um commit por mudança lógica.

| ✅ Bom                                                       | ❌ Evitar                |
| ------------------------------------------------------------ | ------------------------ |
| `test(api): cobre bloqueio de login após 5 tentativas`       | `testes`                 |
| `docs(qa): adiciona matriz de risco`                         | `Atualizei os arquivos.` |
| `fix(e2e): aguarda carregamento da carteira antes do clique` | `fix`                    |

## Pull requests

- Um PR por entrega, ligado à issue com `Closes #N`.
- Preencha o template: o que mudou, por quê, como validar e evidência.
- Antes do merge: checks verdes e todas as conversas de revisão resolvidas.
- Sempre **squash merge**.

## Issues e labels

Use os templates **Bug** ou **Tarefa** ao abrir uma issue.

| Label       | Significado                                     |
| ----------- | ----------------------------------------------- |
| `bug`       | Defeito encontrado                              |
| `tarefa`    | Atividade planejada do roteiro                  |
| `docs`      | Entrega de documentação                         |
| `duvida-po` | Dúvida de requisito para o Product Owner        |
| `sev:*`     | Severidade: impacto técnico do defeito          |
| `prio:*`    | Prioridade: urgência de correção para o negócio |

### Severidade × prioridade

São avaliadas de forma independente:

| Combinação                         | Exemplo no InsureHub                                         |
| ---------------------------------- | ------------------------------------------------------------ |
| Severidade alta, prioridade alta   | Prêmio calculado errado na cotação de Auto                   |
| Severidade alta, prioridade baixa  | Erro 500 ao buscar com 60 caracteres especiais, cenário raro |
| Severidade baixa, prioridade alta  | Nome da seguradora escrito errado na Home                    |
| Severidade baixa, prioridade baixa | Desalinhamento de ícone no rodapé do accordion               |

## Padrões de teste

A definir na Etapa 4 (estratégia de teste): nomenclatura dos testes, tags, organização das suítes e estratégia de massa de dados.
