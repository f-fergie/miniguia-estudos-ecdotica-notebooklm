# Caderno Temático de Estudos: Introdução à Ecdótica e Crítica Textual

> **Projeto prático desenvolvido para o desafio da DIO:** *Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM*.

---

## 📌 Contexto e Objetivos

### Contexto
A **Ecdótica** (ou Crítica Textual) é a disciplina filológica responsável pela reconstrução, restituição e edição de textos antigos e medievais a partir do estudo analítico de seus manuscritos e testemunhos sobreviventes. Por lidar com termos complexos, terminologia latina, conceitos paleográficos e genealogia de cópias (estemática), ela se beneficia enormemente do uso de IA para síntese, busca contextual e organização de conceitos.

### Objetivos de Estudo
1. Compreender os conceitos fundamentais da Ecdótica (como *variantes*, *emendatio*, *stemma codicum* e *recensio*).
2. Entender as etapas do método crítico-textual aplicadas a manuscritos antigos.
3. Avaliar o desempenho do **NotebookLM** como um assistente de estudos para disciplinas humanísticas complexas.

---

## 📚 Curadoria de Fontes

Para alimentar o Caderno Temático no **NotebookLM**, foram selecionadas de 3 a 5 fontes de domínio público e materiais de referência em PDF e artigos acadêmicos sobre Ecdótica:

1. **Artigo / Texto Base:** *Princípios de Crítica Textual e Ecdótica* (PDF explicativo sobre os métodos de Lachmann).
2. **Capítulo Acadêmico:** *A Transmissão de Textos Antigos e a Construção do Stemma Codicum*.
3. **Glossário Filológico:** *Terminologia Latina e Conceitos Básicos de Paleografia e Codicologia*.
4. **Estudo de Caso:** *Análise de Variantes Lectio Difficilior vs. Lectio Brevior*.

---

## 🛠️ Engenharia de Prompts e Troubleshooting ("Cicatrizes")

Durante os testes no NotebookLM, foram executadas diferentes abordagens de prompts para extrair o melhor conhecimento das fontes. Abaixo estão os registros de testes e aprendizados:

### Teste 1: Conceitualização de Termos Latinos
* **Prompt Inicial:** *"O que é lectio difficilior?"*
* **Resultado:** Resposta muito literal e sem o contexto prático de aplicação em manuscritos.
* **Prompt Refinado:** *"Com base nos documentos enviados, explique o conceito de 'Lectio Difficilior potior' no contexto da escolha de variantes em ecdótica. Dê um exemplo prático de como o crítico decide entre duas leituras de um manuscrito."*
* **Resultado Refinado:** O NotebookLM trouxe a regra metodológica exata, explicando por que a leitura mais difícil costuma ser a original mantida pelos copistas.

### Teste 2: Estruturação das Etapas do Método
* **Prompt Executado:** *"Monte um passo a passo em tópicos cobrindo desde a recensio até a emendatio, explicando o papel de cada fase na edição crítica de um texto."*
* **Troubleshooting/Dificuldade:** A IA misturou conceitos de paleografia (leitura da escrita) com codicologia (material do suporte).
* **Solução:** Adicionou-se uma instrução de restrição: *"Diferencie claramente a análise do suporte físico (codicologia) da análise do conteúdo textual (ecdótica) na sua explicação."*

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumo Estruturado do Assunto

A Ecdótica busca aproximar o texto impresso moderno do que teria sido o texto original (*autógrafo*) escrito pelo autor. O processo de edição crítica divide-se em três grandes fases:

* **1. Recensio (Recensamento):** Levantamento, catalogação e comparação (*collatio*) de todos os manuscritos existentes de uma obra.
* **2. Examinatio (Exame):** Avaliação de cada variante textual para determinar quais são erros de cópia e quais podem ser originais. Aqui constrói-se a árvore genealógica dos manuscritos (**Stemma Codicum**).
* **3. Emendatio (Emenda):** Correção do texto onde todos os manuscritos falham, utilizando a conjectura do crítico (*emendatio ope ingenii*) ou outros testemunhos (*emendatio ope codicum*).

---

### 2. Glossário de Conceitos Aprendidos

| Termo | Definição Ecdótica |
| :--- | :--- |
| **Autógrafo** | O manuscrito original escrito pelo próprio autor (raramente sobrevivente). |
| **Testemunho (Testes)** | Qualquer cópia, tradução ou citação que serve de prova para a reconstrução do texto. |
| **Collatio (Colação)** | O confronto palavra por palavra entre os vários manuscritos para identificar diferenças. |
| **Variante** | Cada divergência ou diferença de leitura encontrada entre dois ou mais manuscritos. |
| **Stemma Codicum** | O "diagrama familiar" ou árvore genealógica que mostra a relação de filiação entre os manuscritos. |
| **Lectio Difficilior** | Princípio segundo o qual a leitura mais difícil costuma ser a autêntica, pois os copistas tendem a simplificar o texto. |
| **Aparelho Crítico** | As notas de rodapé de uma edição crítica onde o editor registra todas as variantes rejeitadas. |

---

### 3. Prompts Reutilizáveis para Revisões Futuras

Sinta-se à vontade para copiar e colar estes prompts no seu assistente de IA ao estudar ecdótica:

* 🟢 **Para Glossário:** *"Atue como um filólogo e gere uma tabela comparativa explicando a diferença entre Recensio, Collatio e Emendatio."*
* 🟢 **Para Resolução de Dúvidas:** *"Análise a variante X e Y com base nos princípios de Lectio Difficilior e Lectio Brevior. Qual delas é metodologicamente mais aceitável e por quê?"*
* 🟢 **Para Quiz de Fixação:** *"Crie 5 perguntas de múltipla escolha sobre regras de crítica textual de Lachmann com gabarito comentado ao final."*

---

## 🚀 Como Executar/Replicar
1. Acesse o [NotebookLM](https://notebooklm.google.com/).
2. Crie um novo caderno e faça o upload das fontes selecionadas no tópico **Curadoria de Fontes**.
3. Utilize a lista de **Prompts Reutilizáveis** para explorar o conhecimento do caderno.
