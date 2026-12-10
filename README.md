# HUMORIA: app de bem-estar focado no apoio ao autoconhecimento

Link do MVP publicado: https://murilocrlima7.github.io/HUMORIA/index.html

## Informações gerais

* **Disciplina:** Trabalho Interdisciplinar II: Sistemas Inteligentes
* **Ano/Semestre:** 2026/2

## Alunos integrantes da equipe

* Murilo César Rodrigues Lima

## Professores responsáveis

* Sandro Jerônimo de Almeida

## Resumo

O humoria é um aplicativo de bem-estar que permite ao
usuário registrar como está se sentindo, por texto livre ou
por perguntas guiadas, e receber uma leitura objetiva do seu
sentimento e uma sugestão prática de bem-estar
personalizada.

## Problema

O objetivo é reduzir a barreira de acesso ao
autoconhecimento emocional no dia a dia, funcionando como
apoio complementar, não substituindo o acompanhamento
psicológico ou psiquiátrico profissional.

## Solução proposta

A proposta é uma aplicação capaz de ajudar os usuários na busca por autoconhecimento emocional.

## Arquitetura da solução

Páginas em HTML, código escrito em JavaScript e estilização visual em CSS.

## Tecnologias utilizadas

* **Linguagens:** Java Script, HTML e CSS
* **Ferramentas:** Geração de texto (LLM) por meio da API do Google Gemini, Microsoft Azure Vision e Microsoft Azure Speech

## Instruções de utilização

Para executar o HumorIA, siga as etapas abaixo:

1. Clone ou baixe este repositório para o computador.
2. Certifique-se de que os arquivos HTML, o arquivo `script.js` e a pasta `imagens/` estejam organizados conforme a estrutura do projeto.
3. Abra a aplicação por meio de um servidor local, como a extensão Live Server do Visual Studio Code.
4. Na interface da aplicação, insira as credenciais dos serviços que serão utilizados:
   - **Gemini:** chave de API.
   - **Azure Speech:** chave de acesso e região.
   - **Azure Vision:** chave de acesso e endpoint.
5. Após preencher as informações necessárias, utilize as funcionalidades disponíveis na aplicação.

**Observações:**
- As credenciais devem corresponder aos respectivos recursos criados nos serviços externos.
- O funcionamento das funcionalidades dependentes desses serviços exige conexão com a internet.
- Para utilizar o reconhecimento de fala, é necessário permitir o acesso do navegador ao microfone.
- A funcionalidade de análise de fotografias utiliza tanto o Azure Vision quanto o Gemini, portanto, ambos precisam estar configurados para seu funcionamento completo.


## Estrutura do repositório

* **`/Codigo`** — páginas, scripts e estilização da aplicação.
* **`/Divulgacao`** — Apresentação em slides do projeto.
* **`/Documentacao`** — Contexto e escopo da proposta.
