#  Miniguia de Estudos: Inteligência Artificial Generativa com NotebookLM

> **Projeto desenvolvido para o Desafio de Projeto da DIO**
> Explorando o NotebookLM como ferramenta de aprendizagem ativa em IA Generativa

---

##  Contexto e Objetivos

### Contexto

Com a explosão das ferramentas de IA Generativa nos últimos anos, profissionais de tecnologia precisam compreender não apenas como **usar** essas ferramentas, mas como elas **funcionam** por dentro — e como integrá-las de forma crítica e ética no dia a dia. Este projeto nasce dessa necessidade: criar um caderno de estudos estruturado, usando o próprio NotebookLM da Google como ferramenta de curadoria e síntese do conhecimento.

### Assunto Escolhido

**Inteligência Artificial Generativa: fundamentos, modelos de linguagem (LLMs), engenharia de prompts e impactos éticos.**

### Objetivos de Estudo

- Compreender os fundamentos teóricos dos modelos de linguagem de grande escala (LLMs)
- Entender como funciona o mecanismo de atenção (*Attention*) e a arquitetura Transformer
- Desenvolver habilidades de engenharia de prompts (*Prompt Engineering*) para uso profissional
- Explorar os impactos éticos, sociais e os riscos da IA Generativa
- Criar um repositório de prompts reutilizáveis para revisão contínua

---

##  Curadoria de Fontes

As fontes abaixo foram selecionadas por serem **abertas, gratuitas e de alta credibilidade acadêmica ou técnica**. Todas foram utilizadas como upload no NotebookLM para compor o caderno temático.

| # | Título | Tipo | Link |
|---|--------|------|------|
| 1 | **Attention Is All You Need** (Vaswani et al., 2017) | Artigo Científico (PDF) | [arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762) |
| 2 | **A Survey of Large Language Models** (Zhao et al., 2023) | Artigo de Survey (PDF) | [arxiv.org/abs/2303.18223](https://arxiv.org/abs/2303.18223) |
| 3 | **Prompt Engineering Guide** — DAIR.AI | Guia Online (Web/PDF) | [promptingguide.ai](https://www.promptingguide.ai/) |
| 4 | **Sparks of Artificial General Intelligence** (Microsoft Research, 2023) | Artigo Científico (PDF) | [arxiv.org/abs/2303.12712](https://arxiv.org/abs/2303.12712) |
| 5 | **Ethics of Artificial Intelligence and Robotics** — Stanford Encyclopedia of Philosophy | Artigo Acadêmico (Web) | [plato.stanford.edu/entries/ethics-ai](https://plato.stanford.edu/entries/ethics-ai/) |

### Critérios de Seleção

- ✅ Acesso gratuito e aberto
- ✅ Publicação de fonte confiável (ArXiv, Stanford, iniciativas acadêmicas abertas)
- ✅ Cobertura equilibrada: técnica + ética + prática
- ✅ Compatível com upload no NotebookLM (PDF ou texto)

---

##  Engenharia de Prompts e "Cicatrizes"

Esta seção documenta o processo de elaboração das perguntas no NotebookLM, incluindo variações testadas, respostas obtidas, referências usadas pela IA e as dificuldades encontradas.

---

### Prompt 1 — Compreendendo a Arquitetura Transformer

**Objetivo:** Entender, de forma didática, como funciona o mecanismo de atenção (*self-attention*).

**Versão 1 (fraca):**
```
O que é um Transformer?
```
**Problema:** A resposta foi genérica demais, misturando conceitos sem profundidade. A IA não fez referência explícita às fontes carregadas.

**Versão 2 (melhorada):**
```
Com base no artigo "Attention Is All You Need", explique o mecanismo 
de self-attention em linguagem acessível para um desenvolvedor 
que conhece Python mas nunca estudou deep learning.
```
**Resultado:** Muito melhor. O NotebookLM citou a fonte corretamente e trouxe a explicação em passos: (1) geração de vetores Query, Key e Value; (2) cálculo do score de atenção via produto escalar; (3) softmax para normalização; (4) soma ponderada dos valores. Incluiu referências às páginas 3-4 do artigo original.

**Versão 3 (com analogia — a melhor):**
```
Com base no artigo "Attention Is All You Need", explique o mecanismo 
de self-attention usando uma analogia do cotidiano. Depois, 
mostre como isso se diferencia de uma RNN tradicional.
```
**Resultado:** Excelente. A IA criou a analogia de um "leitor que destaca partes de um texto conforme o contexto da pergunta que está respondendo". A comparação com RNNs foi clara e citou limitações de memória sequencial.

**Lição aprendida:** Adicionar **contexto do público-alvo** e **pedido de analogia** aumentou radicalmente a qualidade da resposta.

---

### Prompt 2 — Diferenças entre LLMs

**Objetivo:** Comparar GPT, BERT e T5 para entender quando usar cada modelo.

**Versão 1 (fraca):**
```
Quais são os principais LLMs existentes?
```
**Problema:** A resposta listou modelos sem critério de comparação. Não foi útil para tomada de decisão prática.

**Versão 2 (estruturada):**
```
Com base no survey de LLMs carregado, crie uma tabela comparativa 
entre GPT (decoder-only), BERT (encoder-only) e T5 (encoder-decoder), 
destacando: arquitetura, tarefa principal, e quando usar cada um.
```
**Resultado:** O NotebookLM gerou uma tabela bem estruturada com as três colunas solicitadas. Referenciou a seção 2.1 do survey. Porém, misturou GPT-2 e GPT-3 em alguns pontos.

**Troubleshooting:** Refinei com:
```
Na tabela anterior, separe GPT-2 de GPT-3 e adicione uma linha 
para modelos de instrução como InstructGPT e ChatGPT.
```
**Resultado final:** Tabela completa e correta, com nota sobre fine-tuning via RLHF para modelos de instrução.

---

### Prompt 3 — Engenharia de Prompts

**Objetivo:** Extrair técnicas práticas de prompt engineering das fontes.

**Versão testada:**
```
Com base no Guia de Prompt Engineering da DAIR.AI, liste as 5 técnicas 
mais importantes de prompting, com um exemplo prático de cada uma 
aplicado ao contexto de desenvolvimento de software.
```
**Resultado:** Muito bom. As 5 técnicas foram apresentadas com exemplos reais:
1. **Zero-shot prompting** — pedir diretamente sem exemplos
2. **Few-shot prompting** — incluir 2-3 exemplos no prompt
3. **Chain-of-Thought (CoT)** — pedir raciocínio passo a passo
4. **ReAct** — combinar raciocínio e ação em loops
5. **Self-Consistency** — gerar múltiplas respostas e escolher a mais frequente

**Dificuldade encontrada:** O NotebookLM às vezes "inventava" exemplos não presentes nas fontes. Resolvi adicionando ao prompt: *"Use apenas exemplos que estejam explicitamente presentes nas fontes carregadas"*.

---

### Prompt 4 — Ética em IA

**Objetivo:** Mapear os principais riscos éticos dos LLMs.

**Versão final (após 2 iterações):**
```
Com base no artigo da Stanford Encyclopedia of Philosophy sobre Ética em IA 
e no artigo "Sparks of AGI", identifique os 3 principais riscos éticos 
dos LLMs e para cada risco: (1) explique o problema, (2) cite um exemplo 
real ou hipotético das fontes, e (3) sugira uma mitigação.
```
**Resultado:** Estrutura perfeita. Os 3 riscos mapeados foram:
1. **Viés algorítmico** — modelos herdam preconceitos dos dados de treino
2. **Alucinações e desinformação** — geração de conteúdo falso com confiança
3. **Concentração de poder** — poucos atores controlando modelos poderosos

**Cicatriz importante:** Na primeira tentativa, pedi apenas "liste os riscos éticos" e recebi uma lista superficial com 8 itens sem profundidade. A estrutura numerada com sub-perguntas (1, 2, 3) foi o que fez a diferença.

---

##  Miniguia de Estudo — Entrega Final

---

###  Resumos Estruturados

#### 1. Arquitetura Transformer

O Transformer, proposto por Vaswani et al. (2017), revolucionou o processamento de linguagem natural ao eliminar a recorrência das RNNs. Sua inovação central é o **mecanismo de self-attention**, que permite ao modelo relacionar qualquer par de tokens em uma sequência independentemente da distância entre eles.

**Componentes principais:**
- **Encoder:** processa a sequência de entrada e cria representações contextuais
- **Decoder:** gera a sequência de saída token a token, atendendo ao encoder
- **Multi-Head Attention:** executa o mecanismo de atenção em paralelo com múltiplas "cabeças", capturando diferentes tipos de relações
- **Feed-Forward Networks:** camadas densas aplicadas posição a posição após a atenção
- **Positional Encoding:** injeta informação sobre a posição dos tokens, já que o modelo não tem recorrência

**Fórmula central da atenção:**
```
Attention(Q, K, V) = softmax(QK^T / √d_k) · V
```

#### 2. Modelos de Linguagem de Grande Escala (LLMs)

LLMs são modelos de linguagem treinados em grandes corpora de texto com bilhões de parâmetros. Eles exibem **capacidades emergentes** — habilidades que não foram explicitamente programadas, mas surgem da escala do treinamento.

**Tipos de arquitetura:**

| Tipo | Exemplo | Melhor para |
|------|---------|-------------|
| Encoder-only | BERT, RoBERTa | Classificação, NER, busca semântica |
| Decoder-only | GPT, LLaMA | Geração de texto, chatbots, código |
| Encoder-Decoder | T5, BART | Tradução, sumarização, Q&A |

**Pipeline de treinamento moderno:**
1. Pré-treinamento em grande corpus (predição do próximo token)
2. Fine-tuning supervisionado em tarefas específicas
3. RLHF (*Reinforcement Learning from Human Feedback*) para alinhamento

#### 3. Engenharia de Prompts

Prompt Engineering é a disciplina de elaborar entradas (*prompts*) para LLMs de forma a obter outputs de alta qualidade e relevância.

**Técnicas essenciais:**

| Técnica | Quando usar | Exemplo |
|---------|-------------|---------|
| Zero-shot | Tarefas simples e diretas | "Classifique o sentimento: 'Amei o produto!'" |
| Few-shot | Tarefas com padrão específico | Incluir 3 exemplos de entrada→saída antes da pergunta |
| Chain-of-Thought | Problemas lógicos e matemáticos | "Pense passo a passo antes de responder" |
| Self-Consistency | Alta precisão necessária | Gerar 5 respostas, escolher a mais frequente |
| ReAct | Agentes com ferramentas | Combinar `Thought → Action → Observation` em loop |

**Anatomia de um bom prompt:**
```
[CONTEXTO] Você é um especialista em Python com 10 anos de experiência.
[TAREFA] Revise o código abaixo e identifique problemas de performance.
[FORMATO] Liste os problemas em ordem de prioridade com explicação.
[RESTRIÇÃO] Foque apenas em problemas de O(n²) ou pior.
[CÓDIGO] {cole o código aqui}
```

#### 4. Ética e Riscos em IA Generativa

**Principais riscos identificados:**

**Viés Algorítmico**
LLMs treinados em dados da internet herdam os vieses presentes na sociedade — racismo, sexismo, estereótipos. Modelos podem reproduzir e amplificar esses vieses em escala massiva.

*Mitigação:* Curadoria cuidadosa dos dados de treino, testes de viés antes do deployment, mecanismos de feedback contínuo dos usuários.

**Alucinações**
Modelos geram texto com alta confiança mesmo quando o conteúdo é factualmente errado. Isso é especialmente perigoso em contextos médicos, jurídicos e jornalísticos.

*Mitigação:* RAG (*Retrieval-Augmented Generation*), instruções explícitas para o modelo indicar incerteza, verificação humana de outputs críticos.

**Concentração de Poder e Acesso**
O desenvolvimento de LLMs de fronteira está concentrado em poucas empresas com recursos bilionários. Isso cria dependências estruturais e dificulta o acesso equitativo à tecnologia.

*Mitigação:* Investimento em modelos open-source (LLaMA, Mistral, Gemma), regulamentação pública, iniciativas de IA para bem social.

---

###  Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **LLM** | *Large Language Model* — modelo de linguagem com bilhões de parâmetros, treinado em grandes corpora de texto |
| **Transformer** | Arquitetura de rede neural baseada em mecanismos de atenção, sem recorrência, proposta em 2017 |
| **Self-Attention** | Mecanismo que permite a cada token de uma sequência "prestar atenção" em todos os outros tokens simultaneamente |
| **Token** | Unidade mínima de processamento de texto em LLMs (pode ser uma palavra, sílaba ou subpalavra) |
| **Embedding** | Representação vetorial densa de um token em espaço contínuo de alta dimensão |
| **Fine-tuning** | Processo de ajustar um modelo pré-treinado para uma tarefa específica com dados rotulados |
| **RLHF** | *Reinforcement Learning from Human Feedback* — técnica para alinhar LLMs com preferências humanas |
| **Prompt** | Instrução ou entrada fornecida a um LLM para guiar sua geração de texto |
| **Few-shot Prompting** | Técnica de fornecer exemplos no prompt para guiar o comportamento do modelo |
| **Chain-of-Thought** | Técnica que induz o modelo a raciocinar passo a passo antes de dar a resposta final |
| **RAG** | *Retrieval-Augmented Generation* — combina busca em base de conhecimento com geração de texto |
| **Alucinação** | Fenômeno em que um LLM gera informações falsas com aparência de verdade e alta confiança |
| **Temperatura** | Parâmetro que controla a aleatoriedade das respostas de um LLM (0 = determinístico, 2 = muito criativo) |
| **Context Window** | Quantidade máxima de tokens que um LLM pode processar em uma única chamada |
| **AGI** | *Artificial General Intelligence* — IA hipotética com capacidade cognitiva equivalente ou superior à humana em todos os domínios |
| **Emergência** | Capacidades inesperadas que surgem em LLMs conforme a escala de parâmetros aumenta |
| **Viés Algorítmico** | Preconceitos sistemáticos presentes nos outputs de um modelo, herdados dos dados de treinamento |
| **Encoder** | Parte do Transformer que processa e codifica a sequência de entrada em representações contextuais |
| **Decoder** | Parte do Transformer que gera a sequência de saída token a token |
| **Multi-Head Attention** | Versão do self-attention que executa múltiplas atenções em paralelo para capturar diferentes padrões |

---

###  Prompts Reutilizáveis para Revisão Futura

A seguir, uma coleção de prompts estruturados que podem ser usados para revisão, aprofundamento ou geração de exercícios sobre os temas estudados.

---

#### Revisão Conceitual

```
Com base nas fontes carregadas, explique [CONCEITO] como se eu tivesse 
acabado de ler sobre ele pela primeira vez. Use uma analogia do mundo real 
e termine com 3 perguntas que eu deveria ser capaz de responder 
após entender bem esse conceito.
```

---

#### Comparação de Abordagens

```
Compare [ABORDAGEM A] e [ABORDAGEM B] nas seguintes dimensões:
1. Funcionamento técnico
2. Casos de uso ideais
3. Limitações conhecidas
4. Quando escolher cada uma

Use apenas informações presentes nas fontes carregadas.
```

---

#### Geração de Exercícios

```
Com base nas fontes sobre [TEMA], crie 5 questões de múltipla escolha 
no estilo de prova de certificação, com 4 alternativas cada.
Após as questões, forneça o gabarito comentado com a justificativa 
de por que cada alternativa correta e incorreta.
```

---

#### Aplicação Prática

```
Descreva um cenário do mundo real onde [CONCEITO/TÉCNICA] seria 
aplicado em uma empresa de [SETOR]. Inclua:
- O problema de negócio
- Como a solução técnica funciona
- Métricas de sucesso
- Riscos e como mitigá-los
```

---

#### Síntese Crítica

```
Quais são os pontos em que as fontes carregadas concordam sobre [TEMA]? 
E onde há divergência ou lacunas de conhecimento? 
Que perguntas ainda ficam em aberto após ler todo o material?
```

---

#### Criação de Glossário Incremental

```
Identifique nas fontes carregadas os 10 termos técnicos mais importantes 
sobre [TEMA] que ainda não aparecem no meu glossário atual: [LISTE OS TERMOS JÁ CONHECIDOS].
Para cada novo termo, forneça: definição em uma frase, contexto de uso 
e uma analogia simples.
```

---

#### Simulação de Entrevista Técnica

```
Me faça 5 perguntas de entrevista técnica sobre [TEMA], do nível 
[júnior/pleno/sênior], baseadas no conteúdo das fontes carregadas.
Após eu responder cada uma, avalie minha resposta e sugira melhorias.
```

---

## 🛠️ Como Reproduzir Este Projeto

1. Acesse [notebooklm.google.com](https://notebooklm.google.com)
2. Crie um novo notebook
3. Faça upload das 5 fontes listadas na seção de curadoria (PDFs do ArXiv + links das fontes web)
4. Use os prompts da seção de Engenharia de Prompts para explorar o material
5. Documente suas descobertas e dificuldades (suas próprias "cicatrizes"!)
6. Use os Prompts Reutilizáveis para revisão contínua

---

## 📊 Reflexões Finais

### O que o NotebookLM faz bem
- Manter as respostas ancoradas nas fontes carregadas (evita alucinações)
- Citar com precisão de página e trecho
- Sintetizar múltiplas fontes em uma resposta coerente
- Gerar áudios e resumos automáticos para estudo em formato diferente

### Limitações encontradas
- Às vezes "inventava" exemplos não presentes nas fontes — resolvido com instrução explícita no prompt
- Dificuldade com perguntas muito abertas — resolvido com estrutura clara e sub-perguntas
- Limite de tokens por sessão pode exigir dividir perguntas complexas

### Aprendizado Meta
O maior aprendizado deste projeto não foi sobre IA Generativa em si, mas sobre **como aprender com IA**: a qualidade da sua pergunta determina a qualidade da resposta. Prompt Engineering não é só uma habilidade técnica — é uma forma de pensar com clareza.

---

## 🔗 Recursos Adicionais

- [NotebookLM](https://notebooklm.google.com) — ferramenta utilizada neste projeto
- [ArXiv](https://arxiv.org) — repositório de artigos científicos abertos
- [Prompt Engineering Guide](https://www.promptingguide.ai) — guia completo e gratuito
- [Hugging Face](https://huggingface.co) — modelos e datasets open-source
- [Papers With Code](https://paperswithcode.com) — artigos com implementações abertas

---

*Projeto desenvolvido como parte do Desafio de Projeto da [DIO](https://www.dio.me) — Bootcamp de IA.*

*Autor: João Gustavo Lessa | [GitHub](https://github.com/ZzJoaoGustazZ)*
