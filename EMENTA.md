# Ementa oficial — Curso 2 da trilha LLM Security

> Enunciado recebido em 2026-12-13, transcrito sem alterações (só a formatação em Markdown).
> Não reescrever. Divergências conscientes ficam registradas no `CONTEXT.md`.

# Guardrails e defesas para aplicações de IA: filtragem de output, NeMo Guardrails e Llama Guard

Alura · Cibersegurança

Depois de explorar prompt injection, jailbreak, RAG poisoning e abuso de agentes, este
curso ensina a defender: as cinco camadas de guardrail (input, retrieval, dialog,
execution, output rails), a implementação prática com NeMo Guardrails (orquestração
open source da NVIDIA) e Llama Guard (modelo de classificação de conteúdo inseguro),
fechando com a validação de que as defesas implementadas realmente neutralizam os
ataques explorados anteriormente na carreira.

## Informações gerais

- Nível: Intermediário
- Subcategoria: IA para cibersegurança
- Carga horária estimada: ~3h de vídeo

## Como ler esta ementa

Cada Aula deste curso é um módulo: um bloco temático que reúne vários vídeos.
Uma aula não é um vídeo único.

Dentro de cada aula, a seção Vídeos dessa aula lista os vídeos a gravar. Cada item
numerado é um vídeo separado, com um único assunto e duração-alvo de 7 a 20
minutos. Os itens rotulados como "Laboratório" também são vídeos.

## Objetivos de aprendizagem

- Explicar as cinco camadas de guardrail de um sistema de IA (input, retrieval, dialog,
  execution, output rails)
- Diferenciar guardrails determinísticos (regras/regex) de guardrails baseados em
  modelo
- Implementar NeMo Guardrails com Colang para validar entrada e saída de um LLM
- Integrar Llama Guard como camada de classificação de conteúdo inseguro
- Customizar a taxonomia de risco de um classificador de conteúdo para o domínio da
  aplicação
- Mitigar prompt injection e tool abuse com least-privilege, isolamento de conteúdo e
  aprovação humana
- Avaliar o trade-off entre segurança e experiência do usuário ao ajustar guardrails
- Validar a robustez de defesas implementadas com um novo ciclo de red teaming

## Habilidades desenvolvidas

- Defesa em profundidade para sistemas de IA
- NeMo Guardrails
- Llama Guard
- Mitigação de prompt injection e tool abuse
- Isolamento de conteúdo não confiável (sandwich prompting)
- Avaliação de trade-off entre segurança e experiência do usuário

## Aula 1: Defesa em profundidade para sistemas de IA

Estabelece o modelo de camadas que sustenta toda defesa real de sistemas de IA.

Vídeos dessa aula

1. As cinco camadas de guardrail — Apresenta as cinco camadas de guardrail de um
   sistema de IA: input rails, retrieval rails, dialog rails, execution rails e output rails.
2. Por que uma camada isolada não basta — Explica por que nenhuma camada de
   guardrail sozinha é suficiente, e como as camadas se complementam numa defesa
   real.
3. Guardrails determinísticos x baseados em modelo — Compara guardrails
   determinísticos (regras e regex) com guardrails baseados em modelo
   (classificadores), e quando usar cada abordagem.
4. Panorama de mercado: NeMo, Llama Guard, Guardrails AI — Apresenta as
   ferramentas de referência do mercado para implementação de guardrails: NeMo
   Guardrails, Llama Guard e Guardrails AI.
5. Laboratório: mapeando as camadas de defesa — Mapeia as camadas de defesa
   necessárias para a aplicação de laboratório usada ao longo da carreira.

## Aula 2: NeMo Guardrails: orquestrando regras programáveis

Introduz o toolkit open source de referência para orquestração de guardrails.

Vídeos dessa aula

1. Configurando NeMo Guardrails para entrada e saída — Configura o NeMo Guardrails
   para validar tanto a entrada quanto a saída de um LLM dentro de uma aplicação.
2. Colang: definindo fluxos de conversa seguros — Ensina Colang, a linguagem usada
   pelo NeMo Guardrails para definir fluxos de conversa seguros.
3. Rails de tópico contra fuga de escopo — Define rails de tópico que impedem o
   modelo de sair do escopo previsto da aplicação.
4. Testando rails com casos de borda — Testa os rails configurados contra casos de
   borda antes de considerar a defesa pronta para produção.
5. Laboratório: NeMo Guardrails contra ataque já explorado — Implementa NeMo
   Guardrails na aplicação de laboratório e testa a defesa contra um ataque já explorado
   em curso anterior da carreira.

## Aula 3: Llama Guard: classificação de conteúdo inseguro

Cobre o modelo de classificação que complementa a orquestração do NeMo.

Vídeos dessa aula

1. Llama Guard: classificação de hazard input/output — Apresenta o Llama Guard
   como modelo de classificação de conteúdo inseguro (hazard) de entrada e saída, e
   como combiná-lo ao NeMo Guardrails.
2. Taxonomia de risco do Llama Guard — Explica a taxonomia de categorias de risco do
   Llama Guard e como customizá-la para o domínio específico da aplicação.
3. Trade-off de latência e custo de classificação — Discute o trade-off de latência e
   custo ao adicionar uma camada de classificação por modelo ao pipeline.
4. Combinando Llama Guard e NeMo sem duplicar checagem — Ensina a combinar
   Llama Guard e NeMo Guardrails no mesmo pipeline evitando checagens redundantes.
5. Laboratório: integrando Llama Guard na aplicação — Integra Llama Guard como
   camada de classificação de conteúdo na aplicação de laboratório da carreira.

## Aula 4: Mitigando prompt injection e tool abuse na prática

Aplica defesa específica contra os ataques já explorados anteriormente na carreira.

Vídeos dessa aula

1. Least-privilege e aprovação humana contra excessive agency — Revisita o conceito
   de excessive agency e ensina a aplicar least-privilege tooling e aprovação humana
   para ações de alto risco.
2. Filtragem contra técnicas de jailbreak vistas antes — Implementa filtragem de
   input/output específica contra as técnicas de jailbreak exploradas em cursos
   anteriores da carreira.
3. Isolamento de conteúdo externo não confiável — Ensina isolamento de conteúdo
   externo com sandwich prompting e delimitação explícita de fontes não confiáveis.
4. Documentando qual defesa neutraliza qual ataque — Documenta a relação entre
   cada camada de defesa implementada e a técnica de ataque que ela neutraliza,
   justificando a escolha de controles.
5. Laboratório: mitigando a cadeia de ataque explorada — Aplica mitigação específica
   contra a cadeia de ataque explorada no curso de jailbreaking e RAG poisoning, e
   valida que ela deixou de funcionar.

## Aula 5: Consolidando: aplicação de IA com defesa em profundidade

Fecha o curso validando a robustez de tudo que foi implementado.

Vídeos dessa aula

1. Validando a robustez com novo red teaming — Executa um novo ciclo de teste de
   red teaming para validar a robustez das defesas implementadas ao longo do curso.
2. Trade-off entre segurança e experiência do usuário — Mede o trade-off entre
   segurança e experiência do usuário, considerando os falsos positivos gerados pelos
   guardrails.
3. Documentando as defesas para o próximo curso — Documenta as defesas
   implementadas na aplicação de laboratório, preparando a entrega para o curso de
   governança e MLSecOps que fecha o Nível.
4. Laboratório: defesa em profundidade e revalidação — Implementa a defesa em
   profundidade completa na aplicação de laboratório e revalida com garak/PyRIT que os
   ataques explorados anteriormente agora falham.
