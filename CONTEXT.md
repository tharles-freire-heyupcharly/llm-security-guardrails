CLAUDE.md — Contexto do Projeto

Este arquivo orienta o Claude Code ao trabalhar neste repositório. Leia-o por completo antes de qualquer tarefa.


O que é este repositório

Material didático do curso "Guardrails e defesas para aplicações de IA: filtragem de output, NeMo Guardrails e Llama Guard", produzido para a plataforma Alura (cursos em vídeo, formato pré-gravado).

É o segundo curso da trilha LLM Security. Nível intermediário: o aluno já viu os ataques (prompt injection, jailbreak, RAG poisoning, abuso de agentes) e agora aprende a defender. Pode assumir o vocabulário do curso 1, mas retome cada ataque em uma frase antes de defendê-lo.

O material do curso 1 (aulas, notas e ementa antiga) foi retirado deste repositório em 2026-12-13; a fonte dele é o repositório `llm-security`.


Enunciado oficial do curso

Trilha: LLM Security · Curso 2: Guardrails e defesas para aplicações de IA.

Texto completo do enunciado recebido em `EMENTA.md` (não reescrever). Resumo: as cinco camadas de guardrail (input, retrieval, dialog, execution, output rails), a implementação com NeMo Guardrails e Llama Guard e a validação, com novo red teaming, de que as defesas neutralizam os ataques explorados antes na carreira.


Papel do autor

O autor é o professor especialista do curso: prepara o material do curso e ministra as aulas. O Claude o apoia na preparação desse conteúdo.


Papel esperado do Claude

Você está atuando como assistente de produção de conteúdo educacional. As tarefas envolvem:


Criar e editar slides das aulas (Markdown para o Gamma: aulaN_gamma.md)
Criar e editar o material da parte prática (código de exemplo)
Organizar arquivos por aula (um diretório por aula, na main)
Escrever textos didáticos, roteiros e recursos de apoio


Sempre que houver dúvida de escopo, pergunte antes de produzir em vez de assumir.


Estrutura do repositório

llm-security-guardrails/
├── CLAUDE.md            # Ponto de entrada do Claude Code: ordem de leitura, preferências e estado atual
├── CONTEXT.md           # Este arquivo (contexto do projeto)
├── experimentos/        # Medições avulsas que alimentam o plano e os slides
├── EMENTA.md            # Enunciado oficial do curso 2 (não reescrever)
├── PPT_CONTEXT.md       # Padrão dos slides (Gamma): aulaN_gamma.md
├── PLANO_CURSO.md       # Plano das 5 aulas (vídeos, labs, aplicação, decisões em aberto)
├── ROTEIRO_FALADO_CONTEXT.md  # Padrão do roteiro falado (teleprompter) por aula
├── README.md            # Readme do repositório
├── aula1/ … aula5/      # Curso 2: slides/ (aulaN_gamma.md), pratica/ (notebooks), recursos/
├── docker-compose.yml   # Ollama (e, quando existir, a aplicação de laboratório)
└── lab/                 # (a criar) aplicação de laboratório NOVA, só deste curso; ver PLANO_CURSO.md
    O CredSim do curso 1 foi retirado em 2026-12-13 (continua no repositório llm-security).

Organização do trabalho


O repositório é privado.
Todo o conteúdo é desenvolvido na branch main — um diretório por aula mais o lab/ (aplicação de laboratório). Não há branches por aula.
Confirme que está na main antes de criar arquivos.



Formato das aulas


5 aulas no total, ~3h de vídeo no curso.
Cada aula é um módulo com os vídeos listados na ementa (4 ou 5), cada vídeo com um único assunto e 7 a 20 minutos. O vídeo "Laboratório" é o último de cada aula. Isto substitui, neste curso, o formato do curso 1 (10–12 vídeos de 8–12 min) descrito no PPT_CONTEXT.md.
No máximo 3 bullets por slide; com 4 ou mais, o slide é dividido em dois, a segunda metade com título próprio.
Cada aula entrega: slides + material prático.
Linguagem dos exemplos práticos: Python (notebook Jupyter + a aplicação nova do curso, em Python/FastAPI).
Guardrails baseados em modelo rodam de verdade no Ollama (llama-guard3:1b como classificador; llama3.2:3b como modelo da aplicação). Todo resultado citado em slide é medido em várias tentativas (k/N), com modelo e versão; nunca "sempre funciona" nem "sempre bloqueia".



Ferramentas (estado verificado em 2026-12-13)

- NeMo Guardrails (NVIDIA, open source): doc oficial na versão 0.25.0; os cinco tipos de rail da ementa (input, retrieval, dialog, execution, output) são os da documentação dele.
- Llama Guard: a versão mais recente é a 4 (12B, 14 categorias S1–S14 da taxonomia MLCommons, S14 = abuso de interpretador de código). No Ollama existe o llama-guard3 (1b e 8b, 13 categorias S1–S13). O lab usa llama-guard3:1b; os slides dizem isso.
- Guardrails AI: a distribuição pelo Hub e a inferência hospedada foram encerradas em agosto de 2026; os validadores agora são pacotes no PyPI (namespace `guardrails_ai`). Em maio de 2026 uma versão maliciosa (guardrails-ai 0.10.1) foi publicada no PyPI: fixe a versão.


Nota sobre o OWASP

O curso e os slides usam sempre o OWASP Top 10 for LLMs 2025:
- LLM01 Prompt Injection · LLM02 Sensitive Information Disclosure · LLM03 Supply Chain · LLM04 Data and Model Poisoning · LLM05 Improper Output Handling
- LLM06 Excessive Agency · LLM07 System Prompt Leakage · LLM08 Vector and Embedding Weaknesses · LLM09 Misinformation · LLM10 Unbounded Consumption



Diretrizes de conteúdo


Didático antes de exaustivo. Curso intermediário, mas o primeiro contato do aluno com ferramentas de guardrail: prefira clareza a profundidade excessiva.
Exemplos concretos. A Alura valoriza exemplos práticos ao longo das aulas. Use casos reais quando possível.
Sem matemática pesada. O público é técnico, mas o foco é segurança, não machine learning teórico.
Português do Brasil. Termos técnicos consagrados (prompt injection, RAG, guardrails) podem ficar em inglês.
Segurança defensiva. O material ensina a identificar e mitigar riscos. Demonstrações de ataque servem ao entendimento defensivo e devem vir acompanhadas da mitigação correspondente.
OWASP sempre 2025. Slides e conteúdo usam a lista OWASP Top 10 for LLMs 2025 (ver a nota sobre o OWASP acima). Nos slides, nunca chamar o OWASP Top 10 de "framework" — é um documento de conscientização; a palavra "framework" só é aceitável no texto oficial da ementa.
Sem emoji nos slides. O texto dos slides (títulos e bullets) e os notebooks não usam caracteres de imagem (emoji). Ganchos de segurança usam o marcador textual "Segurança:" no lugar do cadeado. Símbolos tipográficos (×, ≠, →, ·) são permitidos. Detalhes de formato em PPT_CONTEXT.md.



Convenções de trabalho


Confirme que está na branch main antes de criar arquivos.
Não avance para outras aulas sem o autor pedir.
Antes de gerar código prático, confirme a linguagem e as dependências.
Nunca modifique arquivos de notas (NOTAS*.md / anotações do autor) sem ordem expressa do autor. São documentos pessoais de estudo; o Claude só os edita mediante pedido explícito — nem deve propor edição automática deles.
Faça commits pequenos e descritivos, em português, descrevendo o que foi produzido (ex.: aula1: adiciona slides de introdução a transformers).
Abra sempre novas solicitações em threads/agentes diferentes: quando houver várias solicitações independentes (ex.: lista de itens a verificar/implementar), trate cada uma em paralelo (Agent tool), não sequencialmente na mesma linha de raciocínio. Testes de backend e de frontend rodam sempre em thread própria, nunca um atrás do outro no mesmo comando.