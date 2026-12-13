# CLAUDE.md — curso de guardrails (Curso 2 da trilha LLM Security, Alura)

Leia antes de qualquer tarefa, nesta ordem:

1. `CONTEXT.md` — o que é o curso, formato das aulas, diretrizes e convenções (vale como CLAUDE.md completo).
2. `EMENTA.md` — enunciado oficial (não reescrever).
3. `PLANO_CURSO.md` — plano das 5 aulas, a aplicação de laboratório proposta, medições já feitas e decisões em aberto.
4. `PPT_CONTEXT.md` e `ROTEIRO_FALADO_CONTEXT.md` — padrão dos slides (Gamma) e do roteiro falado.
5. `~/work/CONTEXTO_AULAS_LLM.md` — referência geral do autor: os outros repositórios (curso 1 em `~/work/llm-security`,
   mestrado em `~/work/cloud-security-llm`), conta do GitHub, decks do Gamma e regras comuns.

## Preferências do autor (valem para todo o material)

- **Exemplos com modelo real no Ollama**, nunca simulador. Todo ataque ou bloqueio citado em slide é medido em
  várias tentativas (`k/N`), com modelo e versão; nunca "sempre funciona" nem "sempre bloqueia".
- **O slide nunca quebra o exercício**: o exemplo do slide é o que o lab mostra (mesmo texto, mesmos números).
  Ao mudar um, avalie o outro; se o código está errado, conserte o código.
- **No máximo 3 bullets por slide**; com 4 ou mais, divida em dois e dê à segunda metade um título próprio.
- **Antes de editar um deck no Gamma**, exporte-o e compare com o arquivo local: o autor edita direto no Gamma.
- Não avance para outra aula sem o autor pedir; em dúvida de escopo, pergunte.

## Estado em 2026-12-13 (passagem de bastão)

Este repositório começou como cópia do `llm-security` e foi limpo: saíram as aulas, as notas e a ementa do
curso 1 e todo o CredSim (continuam no `llm-security`). Commits locais `590b961` e `57a5620` **ainda não
enviados** ao GitHub (`git push` quando o autor pedir).

Decidido pelo autor:
- Primeiro planejar o curso todo (feito: `PLANO_CURSO.md`, aguardando revisão), depois os slides, uma aula por vez.
- A aplicação de laboratório é **nova, só deste curso** (não o CredSim).

Esperando resposta do autor (seção 6 do plano):
1. Domínio da aplicação: seguradora fictícia (proposta) ou crédito, como o CredSim.
2. Se o "curso de jailbreaking e RAG poisoning" citado na ementa existe e quais ataques ele usou.
3. Se a aplicação (com os ataques medidos) pode ser construída antes dos slides da Aula 1.

Ambiente:
- Ollama 0.40.14 em contêiner (`llm-security-guardrails-ollama-1`, porta 11434) com `llama3.2:3b` e
  `llama-guard3:1b`. Nesta máquina o comando é `docker-compose` (com hífen); `docker compose` não existe.
- `experimentos/aula1_regex_x_llamaguard.py` reproduz a tabela da seção 4 do plano (usa a regex do CredSim
  em `~/work/llm-security`).
