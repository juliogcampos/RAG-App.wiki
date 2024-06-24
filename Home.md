# RAG App

## Breve Descrição

- O RAG App é uma aplicação de IA generativa que implementa a técnica de RAG (Retrieval-Augmented Generation) para adicionar dados privados a um LLM. Permite realizar pesquisas em documentos privados usando um grande modelo de linguagem (LLM) de código aberto.

- A aplicação é direcionada para pesquisadores e usuários leigos. O sistema possui uma interface que possibilita ao usuário carregar documentos privados como arquivos de texto (.txt) e pdfs. Também permite que o usuário faça perguntas sobre os documentos carregados. O sistema gera respostas a partir de recuperação de informações contidas nos documentos.

- Vale ressaltar que a aplicação foi desenvolvida para realizar RAG apenas em LLMs de código aberto. Outro ponto a ser considerado é que o programa condiciona o LLM a responder perguntas relacionadas apenas aos documentos carregados pelo usuário. Ele não permite que o modelo responda perguntas sobre informações que não estão presentes nos documentos carregados.

- O sistema foi desenvolvido em linguagem Python, com tecnologias e frameworks de código aberto que estão em constante evolução, acompanhando o estado da arte.

## Visão de Projeto

Esta seção descreve alguns cenários de uso para ilustrar possíveis interações do usuário com a aplicação.

### Cenário Positivo 1

João utiliza um modelo de linguagem de código aberto em uma empresa privada. Esse modelo não foi treinado com dados específicos da empresa em que ele trabalha. João deseja consultar um grande número de documentos em PDF para obter informações relevantes. Para isso, ele abre o aplicativo RAG, carrega os documentos no sistema e formula perguntas relacionadas aos documentos. Ele aguarda o processamento da pergunta e, em seguida, recebe a resposta na tela do computador.

### Cenário Positivo 1

Maria trabalha como pesquisadora em uma universidade e utiliza o ChatGPT para fazer consultas em seus documentos pessoais. Ela possui uma coleção de artigos acadêmicos, teses e relatórios armazenados em formato PDF. Para obter informações relevantes, Maria abre o aplicativo RAG, carrega seus documentos no sistema e formula perguntas relacionadas as suas pesquisas. Ela aguarda ansiosamente enquanto o sistema processa suas consultas e exibe as respostas na tela do computador.

### Cenário Negativo 2

Pedro é estudante e deseja utilizar o aplicativo RAG para consultar seus documentos pessoais. No entanto, ao tentar carregar os documentos, ele se depara com uma restrição: o sistema permite apenas o carregamento de arquivos nos formatos TXT e PDF. Infelizmente, os documentos de Pedro estão em formatos diferentes, como Word, planilhas e arquivos JSON. Ele fica frustrado por não conseguir utilizar o aplicativo da mesma forma que Maria e precisa encontrar uma solução alternativa para suas consultas.

### Cenário Negativo 2

Cíntia é uma advogada que utiliza o aplicativo RAG para consultar documentos jurídicos relevantes para seus casos. Ela carrega diversos contratos, petições e decisões judiciais no sistema e formula perguntas específicas relacionadas a esses documentos. No entanto, em uma ocasião, Cíntia faz uma pergunta sobre um assunto que não está abordado nos documentos carregados. Para sua surpresa, o sistema responde: "Não existem informações sobre os documentos consultados." Cíntia fica decepcionada, pois esperava encontrar alguma referência relevante, mas percebe que o aplicativo não conseguiu recuperar dados sobre o tema específico de sua pergunta.

### Cenário Negativo 3

Mário é um desenvolvedor de software que deseja utilizar o aplicativo "RAG" para aprimorar suas consultas em documentos técnicos. Ele está interessado em aproveitar os recursos avançados do GPT-4 para obter respostas mais precisas. No entanto, ao tentar baixar o GPT-4 no aplicativo, Mário descobre que a aplicação só funciona com modelos de linguagem de código aberto, como "Llama" e "Gemma". Ele fica surpreso e precisa reconsiderar sua estratégia para obter as informações desejadas.

## Documentação Técnica do Projeto

### Requisitos Funcionais

- **RF01**: Carregar arquivos. O sistema deve permitir ao usuário carregar arquivos nos formatos .txt e .pdf.
- **RF02**: Armazenar arquivos. O sistema deve armazenar os arquivos carregados no banco de dados vetorial.
- **RF03**: Selecionar um LLM. O sistema deve permitir ao usuário selecionar um LLM.
- **RF04**: Enviar pergunta. O sistema deve permitir que o usuário envie uma pergunta sobre os documentos carregados.
- **RF05**: Visualizar resposta. O sistema deve permitir que o usuário visualize a resposta feita à aplicação.
- **RF06**: Armazenar histórico de perguntas. O sistema deve armazenar na sessão de usuário as perguntas já respondidas pela aplicação.
- **RF07**: Visualizar contexto da resposta. O sistema deve permitir que o usuário visualize os fragmentos de documentos recuperados no banco de dados vetorial que foram utilizados pelo LLM como contexto para a elaboração da resposta.
- **RF08**: Limpar banco de dados vetorial. O sistema deve permitir que o usuário remova todos os documentos armazenados no banco de dados vetorial.

### Requisitos Não Funcionais

- **RNF01**: O sistema deve ser desenvolvido em linguagem Python.
- **RNF02**: O sistema deve possuir uma interface que facilite a interação do usuário com a aplicação.
- **RNF03**: O sistema deve ser integrado a uma ferramenta que permita executar grandes modelos de linguagem de código aberto em uma CPU.
- **RNF04**: O sistema deve utilizar o framework Langchain para simplificar a criação da aplicação usando LLMs.
- **RNF05**: O sistema deve utilizar um banco de dados vetorial de código aberto.

### Arquitetura de Software

- A figura abaixo apresenta a estrutura principal da aplicação, incluindo seus componentes e relações. O RAG App é o componente central da arquitetura. Ele se conecta ao servidor local do Ollama por meio de uma REST API para obter dados sobre os modelos baixados pelo usuário. Essas informações são utilizadas para carregar a interface da aplicação, permitindo que o usuário selecione um modelo e envie perguntas. Além disso, o sistema é responsável pela criação de um banco de dados vetorial, onde os documentos carregados pelo usuário são armazenados em pedaços menores (chunks).

- O Ollama é o componente responsável pelo processamento das consultas e geração de respostas com base no LLM. Essa ferramenta permite baixar grandes modelos de linguagem de código aberto e executá-los localmente.

![Arquitetura de software](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgZGux7o2dAXsrEKjCTIlrqgbGs7Hh_htJhGbC4J-C2LJl5SuybRw089PPHWrZNIwr02mjbnuGmNxLipEI_0TWYJk-k2-wYyQxUBZmXscz-3J2yVHxen2i1qj6rr5mmF1Eq0nMAVsdYq2ow3DkdGK0-kcPEP7WudjAzO8bMVtwk-2RD40PCQ4O-EUT-oEdr/s1600/arquitetura.drawio.png)

### Diagrama de Casos de Uso

As funcionalidades da aplicação bem como a interação do usuário com elas são apresentadas na figura abaixo, que apresenta o diagrama de casos de uso. Na figura, é possível visualizar as interações do usuário com o sistema através de funcionalidades disponibilizadas pela aplicação.

![Diagrama de Casos de Uso](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkURwObnnvFYMFN_rwRXxWY53BUboS-DnDI_UqZt2NxU5snKKgCtH8KmnBL9vi0SVIk67EozP4Y04-d-EoVNXaSIShG3KtETIY4LkcwAgcZV7vOx0Ay_v5q4hupt_Jwlrx-vb55F3ajvV5OGQfZXwHJYeaMYKScTkDnSxM1IX8tHmWU1NNEBuObLvL6ERc/s1600/diagrama_casos_de_uso.png)

### Tecnologias

- **[Ollama](https://ollama.com/)**: é uma ferramenta de código aberto que permite executar grandes modelos de linguagem (LLMs) de código aberto localmente. Para executar um LLM em um computador ou notebook é preciso ter pelo menos 8 GB de RAM disponível para rodar modelos de sete bilhões de parâmetros (7B).

- **[LangChain](https://www.langchain.com/)**: é um framework de código aberto projetado para simplificar a criação de aplicações usando grandes modelos de linguagem (LLMs).

- **[Chroma DB](https://www.trychroma.com/)**: é um banco de dados vetorial de código aberto que lida com a conversão documentos textuais em embeddings (representações numéricas) automaticamente. Ele é projetado especificamente para armazenar e recuperar embeddings eficientemente, permitindo pesquisas rápidas e precisas em documentos de texto.

- **[Streamlit](https://streamlit.io/)**: é uma biblioteca de código aberto que facilita a criação de aplicações web em Python sem exigir experiência de front-end.

## Manual de Utilização para Usuários Contemplados

# RAG App

## Breve Descrição

- O RAG App é uma aplicação de IA generativa que implementa a técnica de RAG (Retrieval-Augmented Generation) para adicionar dados privados a um LLM. Permite realizar pesquisas em documentos privados usando um grande modelo de linguagem (LLM) de código aberto.

- A aplicação é direcionada para pesquisadores e usuários leigos. O sistema possui uma interface que possibilita ao usuário carregar documentos privados como arquivos de texto (.txt) e pdfs. Também permite que o usuário faça perguntas sobre os documentos carregados. O sistema gera respostas a partir de recuperação de informações contidas nos documentos.

- Vale ressaltar que a aplicação foi desenvolvida para realizar RAG apenas em LLMs de código aberto. Outro ponto a ser considerado é que o programa condiciona o LLM a responder perguntas relacionadas apenas aos documentos carregados pelo usuário. Ele não permite que o modelo responda perguntas sobre informações que não estão presentes nos documentos carregados.

- O sistema foi desenvolvido em linguagem Python, com tecnologias e frameworks de código aberto que estão em constante evolução, acompanhando o estado da arte.

## Visão de Projeto

Esta seção descreve alguns cenários de uso para ilustrar possíveis interações do usuário com a aplicação.

### Cenário Positivo 1

João utiliza um modelo de linguagem de código aberto em uma empresa privada. Esse modelo não foi treinado com dados específicos da empresa em que ele trabalha. João deseja consultar um grande número de documentos em PDF para obter informações relevantes. Para isso, ele abre o aplicativo RAG, carrega os documentos no sistema e formula perguntas relacionadas aos documentos. Ele aguarda o processamento da pergunta e, em seguida, recebe a resposta na tela do computador.

### Cenário Positivo 1

Maria trabalha como pesquisadora em uma universidade e utiliza o ChatGPT para fazer consultas em seus documentos pessoais. Ela possui uma coleção de artigos acadêmicos, teses e relatórios armazenados em formato PDF. Para obter informações relevantes, Maria abre o aplicativo RAG, carrega seus documentos no sistema e formula perguntas relacionadas as suas pesquisas. Ela aguarda ansiosamente enquanto o sistema processa suas consultas e exibe as respostas na tela do computador.

### Cenário Negativo 2

Pedro é estudante e deseja utilizar o aplicativo RAG para consultar seus documentos pessoais. No entanto, ao tentar carregar os documentos, ele se depara com uma restrição: o sistema permite apenas o carregamento de arquivos nos formatos TXT e PDF. Infelizmente, os documentos de Pedro estão em formatos diferentes, como Word, planilhas e arquivos JSON. Ele fica frustrado por não conseguir utilizar o aplicativo da mesma forma que Maria e precisa encontrar uma solução alternativa para suas consultas.

### Cenário Negativo 2

Cíntia é uma advogada que utiliza o aplicativo RAG para consultar documentos jurídicos relevantes para seus casos. Ela carrega diversos contratos, petições e decisões judiciais no sistema e formula perguntas específicas relacionadas a esses documentos. No entanto, em uma ocasião, Cíntia faz uma pergunta sobre um assunto que não está abordado nos documentos carregados. Para sua surpresa, o sistema responde: "Não existem informações sobre os documentos consultados." Cíntia fica decepcionada, pois esperava encontrar alguma referência relevante, mas percebe que o aplicativo não conseguiu recuperar dados sobre o tema específico de sua pergunta.

### Cenário Negativo 3

Mário é um desenvolvedor de software que deseja utilizar o aplicativo "RAG" para aprimorar suas consultas em documentos técnicos. Ele está interessado em aproveitar os recursos avançados do GPT-4 para obter respostas mais precisas. No entanto, ao tentar baixar o GPT-4 no aplicativo, Mário descobre que a aplicação só funciona com modelos de linguagem de código aberto, como "Llama" e "Gemma". Ele fica surpreso e precisa reconsiderar sua estratégia para obter as informações desejadas.

## Documentação Técnica do Projeto

### Requisitos Funcionais

- **RF01**: Carregar arquivos. O sistema deve permitir ao usuário carregar arquivos nos formatos .txt e .pdf.
- **RF02**: Armazenar arquivos. O sistema deve armazenar os arquivos carregados no banco de dados vetorial.
- **RF03**: Selecionar um LLM. O sistema deve permitir ao usuário selecionar um LLM.
- **RF04**: Enviar pergunta. O sistema deve permitir que o usuário envie uma pergunta sobre os documentos carregados.
- **RF05**: Visualizar resposta. O sistema deve permitir que o usuário visualize a resposta feita à aplicação.
- **RF06**: Armazenar histórico de perguntas. O sistema deve armazenar na sessão de usuário as perguntas já respondidas pela aplicação.
- **RF07**: Visualizar contexto da resposta. O sistema deve permitir que o usuário visualize os fragmentos de documentos recuperados no banco de dados vetorial que foram utilizados pelo LLM como contexto para a elaboração da resposta.
- **RF08**: Limpar banco de dados vetorial. O sistema deve permitir que o usuário remova todos os documentos armazenados no banco de dados vetorial.

### Requisitos Não Funcionais

- **RNF01**: O sistema deve ser desenvolvido em linguagem Python.
- **RNF02**: O sistema deve possuir uma interface que facilite a interação do usuário com a aplicação.
- **RNF03**: O sistema deve ser integrado a uma ferramenta que permita executar grandes modelos de linguagem de código aberto em uma CPU.
- **RNF04**: O sistema deve utilizar o framework Langchain para simplificar a criação da aplicação usando LLMs.
- **RNF05**: O sistema deve utilizar um banco de dados vetorial de código aberto.

## Manual de Utilização para Usuários Contemplados

### Arquitetura de Software

- A figura abaixo apresenta a estrutura principal da aplicação, incluindo seus componentes e relações. O RAG App é o componente central da arquitetura. Ele se conecta ao servidor local do Ollama por meio de uma REST API para obter dados sobre os modelos baixados pelo usuário. Essas informações são utilizadas para carregar a interface da aplicação, permitindo que o usuário selecione um modelo e envie perguntas. Além disso, o sistema é responsável pela criação de um banco de dados vetorial, onde os documentos carregados pelo usuário são armazenados em pedaços menores (chunks).

- O Ollama é o componente responsável pelo processamento das consultas e geração de respostas com base no LLM. Essa ferramenta permite baixar grandes modelos de linguagem de código aberto e executá-los localmente.

![Arquitetura de software](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgZGux7o2dAXsrEKjCTIlrqgbGs7Hh_htJhGbC4J-C2LJl5SuybRw089PPHWrZNIwr02mjbnuGmNxLipEI_0TWYJk-k2-wYyQxUBZmXscz-3J2yVHxen2i1qj6rr5mmF1Eq0nMAVsdYq2ow3DkdGK0-kcPEP7WudjAzO8bMVtwk-2RD40PCQ4O-EUT-oEdr/s1600/arquitetura.drawio.png)

### Diagrama de Casos de Uso

As funcionalidades da aplicação bem como a interação do usuário com elas são apresentadas na figura abaixo, que apresenta o diagrama de casos de uso. Na figura, é possível visualizar as interações do usuário com o sistema através de funcionalidades disponibilizadas pela aplicação.

![Diagrama de Casos de Uso](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkURwObnnvFYMFN_rwRXxWY53BUboS-DnDI_UqZt2NxU5snKKgCtH8KmnBL9vi0SVIk67EozP4Y04-d-EoVNXaSIShG3KtETIY4LkcwAgcZV7vOx0Ay_v5q4hupt_Jwlrx-vb55F3ajvV5OGQfZXwHJYeaMYKScTkDnSxM1IX8tHmWU1NNEBuObLvL6ERc/s1600/diagrama_casos_de_uso.png)

### Tecnologias

- **[Ollama](https://ollama.com/)**: é uma ferramenta de código aberto que permite executar grandes modelos de linguagem (LLMs) de código aberto localmente. Para executar um LLM em um computador ou notebook é preciso ter pelo menos 8 GB de RAM disponível para rodar modelos de sete bilhões de parâmetros (7B).

- **[LangChain](https://www.langchain.com/)**: é um framework de código aberto projetado para simplificar a criação de aplicações usando grandes modelos de linguagem (LLMs).

- **[Chroma DB](https://www.trychroma.com/)**: é um banco de dados vetorial de código aberto que lida com a conversão documentos textuais em embeddings (representações numéricas) automaticamente. Ele é projetado especificamente para armazenar e recuperar embeddings eficientemente, permitindo pesquisas rápidas e precisas em documentos de texto.

- **[Streamlit](https://streamlit.io/)**: é uma biblioteca de código aberto que facilita a criação de aplicações web em Python sem exigir experiência de front-end.

### Manual de Utilização para Usuários Contemplados


`#### Requisito Funcional RF01: Carregar Arquivos`

`**Descrição:**  `
`O sistema deve permitir ao usuário carregar arquivos nos formatos .txt e .pdf.`

`**Passos:**`

`1. O usuário navega até a interface de carregamento de arquivos.`
`2. O usuário clica no botão de "Carregar Arquivo".`
`3. O sistema abre uma janela para o usuário selecionar um arquivo de seu dispositivo.`
`4. O usuário seleciona um arquivo no formato .txt ou .pdf e clica em "Abrir".`
`5. O sistema valida o formato do arquivo.`
`6. O sistema carrega o arquivo e confirma o carregamento com uma mensagem ao usuário.`

`**Exceções ou Potenciais Problemas:**`

`- **C1: Arquivo em formato inválido.**`
  `- **Passo 1:** Exibir mensagem de erro informando que o formato do arquivo não é suportado.`
  `- **É porque:** O sistema só aceita arquivos nos formatos .txt e .pdf.`

`---`

`#### Requisito Funcional RF02: Armazenar Arquivos`

`**Descrição:**  `
`O sistema deve armazenar os arquivos carregados no banco de dados vetorial.`

`**Passos:**`

`1. Após carregar o arquivo, o sistema processa e extrai o conteúdo do arquivo.`
`2. O sistema converte o conteúdo em vetores.`
`3. O sistema armazena esses vetores no banco de dados vetorial.`

`**Exceções ou Potenciais Problemas:**`

`- **C1: Falha ao processar o arquivo.**`
  `- **Passo 1:** Exibir mensagem de erro ao usuário informando a falha.`
  `- **É porque:** Pode haver problemas de leitura ou formatação no arquivo.`

`---`

`#### Requisito Funcional RF03: Selecionar um LLM`

`**Descrição:**  `
`O sistema deve permitir ao usuário selecionar um LLM (Large Language Model).`

`**Passos:**`

`1. O usuário acessa a interface de seleção de LLM.`
`2. O usuário escolhe um LLM da lista fornecida.`
`3. O usuário confirma a seleção clicando em "Selecionar".`

`---`

`#### Requisito Funcional RF04: Enviar Pergunta`

`**Descrição:**  `
`O sistema deve permitir que o usuário envie uma pergunta sobre os documentos carregados.`

`**Passos:**`

`1. O usuário navega até a interface de perguntas.`
`2. O usuário insere a pergunta no campo apropriado.`
`3. O usuário clica no botão "Enviar".`
`4. O sistema processa a pergunta e busca respostas no banco de dados vetorial utilizando o LLM selecionado.`

`**Exceções ou Potenciais Problemas:**`

`- **C1: Pergunta não compreendida pelo LLM.**`
  `- **Passo 1:** Exibir mensagem sugerindo ao usuário reformular a pergunta.`
  `- **É porque:** A pergunta pode estar mal formulada ou fora do escopo do LLM.`

`---`

`#### Requisito Funcional RF05: Visualizar Resposta`

`**Descrição:**  `
`O sistema deve permitir que o usuário visualize a resposta feita à aplicação.`

`**Passos:**`

`1. Após processar a pergunta, o sistema exibe a resposta na interface do usuário.`
`2. O usuário visualiza a resposta apresentada.`

`---`

`#### Requisito Funcional RF06: Armazenar Histórico de Perguntas`

`**Descrição:**  `
`O sistema deve armazenar na sessão de usuário as perguntas já respondidas pela aplicação.`

`**Passos:**`

`1. Após responder a pergunta, o sistema armazena a pergunta e a resposta no histórico da sessão do usuário.`
`2. O usuário pode acessar o histórico a qualquer momento durante a sessão.`

`---`

`#### Requisito Funcional RF07: Visualizar Contexto da Resposta`

`**Descrição:**  `
`O sistema deve permitir que o usuário visualize os fragmentos de documentos recuperados no banco de dados vetorial que foram utilizados pelo LLM como contexto para a elaboração da resposta.`

`**Passos:**`

`1. O sistema exibe a resposta ao usuário.`
`2. Junto à resposta, o sistema apresenta os fragmentos de documentos utilizados como contexto.`
`3. O usuário pode visualizar esses fragmentos para entender melhor a resposta.`

`---`

`#### Requisito Funcional RF08: Limpar Banco de Dados Vetorial`

`**Descrição:**  `
`O sistema deve permitir que o usuário remova todos os documentos armazenados no banco de dados vetorial.`

`**Passos:**`

`1. O usuário navega até a interface de gerenciamento do banco de dados vetorial.`
`2. O usuário clica no botão "Limpar Banco de Dados".`
`3. O sistema solicita confirmação do usuário.`
`4. O usuário confirma a ação.`
`5. O sistema remove todos os documentos do banco de dados vetorial.`

`**Exceções ou Potenciais Problemas:**`

`- **C1: Falha ao limpar o banco de dados.**`
  `- **Passo 1:** Exibir mensagem de erro informando a falha na operação.`
  `- **É porque:** Pode haver problemas de conexão ou permissões insuficientes.`

