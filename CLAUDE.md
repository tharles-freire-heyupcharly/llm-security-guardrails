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

## Estado em 2026-12-13

Este repositório começou como cópia do `llm-security` e foi limpo (aulas, notas, ementa do curso 1 e CredSim
continuam no `llm-security`). Tudo até `ff2f20f` já está no GitHub.

Decidido pelo autor (2026-12-13):
- A aplicação de laboratório é **nova, só deste curso**: **seguradora fictícia**, nome provisório **SeguraLab**.
- O "curso de jailbreaking e RAG poisoning" da ementa não existe para este curso: a aplicação traz os próprios ataques.
- **Slides da Aula 1 antes da aplicação.** Rascunho em `aula1/slides/aula1_gamma.md`, aguardando revisão do autor;
  os slides do laboratório (vídeo 5) têm k/N marcados como PENDENTE até o SeguraLab existir.

Em aberto: confirmar o nome SeguraLab; Colang 1.0 ou 2.x (Aula 2); tema do Gamma (`templates/tema-alura-gamma.md`
não está no repositório).

Ambiente:
- Ollama 0.40.14 em contêiner (`llm-security-guardrails-ollama-1`, porta 11434) com `llama3.2:3b` e
  `llama-guard3:1b`. Nesta máquina o comando é `docker-compose` (com hífen); `docker compose` não existe.
- `experimentos/aula1_regex_x_llamaguard_seguradora.py` reproduz a tabela da seção 4 do plano (e do vídeo 3).
  O `aula1_regex_x_llamaguard.py` é a medição anterior, com os pedidos de crédito e a regex do CredSim.
