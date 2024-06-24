# RAG App

## Breve Descrição

- O RAG App é uma aplicação de IA generativa que implementa a técnica de RAG (Retrieval-Augmented Generation) para adicionar dados privados a um LLM. Permite realizar pesquisas em documentos privados usando um grande modelo de linguagem (LLM) de código aberto.

- A aplicação é direcionada para pesquisadores e usuários leigos. O sistema possui uma interface que possibilita ao usuário carregar documentos privados como arquivos de texto (.txt) e pdfs. Também permite que o usuário faça perguntas sobre os documentos carregados. O sistema gera respostas a partir de recuperação de informações contidas nos documentos.

- O programa foi desenvolvido em linguagem Python, com tecnologias e frameworks de código aberto que estão em constante evolução, acompanhando o estado da arte e, dessa forma, poderá ter uma vida útil de curto a médio prazo. 

## Visão de Projeto

Esta seção descreve quatro cenários de uso, dois positivos e dois negativos, para ilustrar possíveis interações do usuário com a aplicação.


### Cenário Positivo 1

João utiliza um modelo de linguagem de código aberto em uma empresa privada. Esse modelo não foi treinado com dados específicos da empresa em que ele trabalha. João deseja consultar um grande número de documentos em PDF para obter informações relevantes. Para isso, ele abre o aplicativo RAG, carrega os documentos no sistema e formula perguntas relacionadas aos documentos. Ele aguarda o processamento da pergunta e, em seguida, recebe a resposta na tela do computador.

### Cenário Positivo 1

Maria trabalha como pesquisadora em uma universidade e utiliza o ChatGPT para fazer consultas em seus documentos pessoais. Ela possui uma coleção de artigos acadêmicos, teses e relatórios armazenados em formato PDF. Para obter informações relevantes, Maria abre o aplicativo RAG, carrega seus documentos no sistema e formula perguntas relacionadas as suas pesquisas. Ela aguarda ansiosamente enquanto o sistema processa suas consultas e exibe as respostas na tela do computador.

### Cenário Negativo 2

Pedro é estudante e deseja utilizar o aplicativo RAG para consultar seus documentos pessoais. No entanto, ao tentar carregar os documentos, ele se depara com uma restrição: o sistema permite apenas o carregamento de arquivos nos formatos TXT e PDF. Infelizmente, os documentos de Pedro estão em formatos diferentes, como Word, planilhas e arquivos JSON. Ele fica frustrado por não conseguir utilizar o aplicativo da mesma forma que Maria e precisa encontrar uma solução alternativa para suas consultas.

### Cenário Negativo 2

Cíntia é uma advogada que utiliza o aplicativo RAG para consultar documentos jurídicos relevantes para seus casos. Ela carrega diversos contratos, petições e decisões judiciais no sistema e formula perguntas específicas relacionadas a esses documentos. No entanto, em uma ocasião, Cíntia faz uma pergunta sobre um assunto que não está abordado nos documentos carregados. Para sua surpresa, o sistema responde: "Não existem informações sobre os documentos consultados." Cíntia fica perplexa, pois esperava encontrar alguma referência relevante, mas percebe que o aplicativo não possui dados sobre o tema específico de sua pergunta.

## Documentação Técnica do Projeto

## Manual de Utilização para Usuários Contemplados

