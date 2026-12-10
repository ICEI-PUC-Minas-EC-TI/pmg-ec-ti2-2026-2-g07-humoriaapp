# Contexto, Problema e Justificativa

## Contexto

Perceber, nomear e compreender o que se sente é uma habilidade importante para o bem-estar no dia a dia. Na prática, é comum que as pessoas tenham dificuldade de colocar sentimentos em palavras, seja por falta de vocabulário emocional, seja por não terem o hábito de refletir sobre si mesmas, seja por não saberem por onde começar.

## Problema

Como ajudar uma pessoa a identificar e nomear o que está sentindo, de forma simples, acessível e privada, sem se passar por terapia e sem tirar conclusões que a IA não tem condições de tirar?

Esse problema tem quatro lados:

- Dificuldade de expressão: escrever um texto livre pode ser uma barreira para quem não encontra as palavras ou não gosta de escrever.
- Registro sem compreensão: muitas ferramentas de diário e de humor se limitam a guardar o que a pessoa registra, sem ajudá-la a entender o que sentiu.
- Barreiras de acesso: o acompanhamento profissional pode ter obstáculos como custo, agendamento e receio de procurar ajuda, e um app não deve tentar substituí-lo.
- Sensibilidade do tema: o uso de IA com emoções precisa de salvaguardas, como avisos claros, proteção de dados pessoais e encaminhamento em situações de risco.

## Objetivos

### Objetivo geral

Desenvolver uma aplicação web que ajude o usuário a identificar e nomear suas emoções e a receber uma sugestão simples de bem-estar.

### Objetivos específicos

- Permitir o registro do relato de três formas: escrevendo (texto), falando (voz) e respondendo a uma pergunta sobre uma imagem (foto).
- Integrar três serviços de IA de tipos diferentes: LLM de texto (Google Gemini), reconhecimento de fala (Azure AI Speech) e visão computacional (Azure AI Vision).
- Manter um histórico da sessão, sem banco de dados e sem contas de usuário.
- Tratar os erros de cada serviço sem travar a tela e sem perder o que a pessoa escreveu.

## Justificativa

- Pessoal e social: ferramentas simples, gratuitas e disponíveis a qualquer hora podem ser um primeiro passo para o autoconhecimento emocional.
- Acessibilidade e expressão: a entrada por voz e a pergunta baseada em imagem oferecem alternativas para quem tem dificuldade de escrever ou de começar a falar sobre o que sente.
- Acadêmica e técnica: o projeto exige integrar pelo menos três serviços de IA de tipos distintos em um produto coerente, o que envolve chamadas assíncronas a APIs externas, tratamento de respostas e de erros, e boas práticas de transparência e responsabilidade.

## Público-alvo

- Público principal: pessoas jovens adultas que buscam autoconhecimento emocional de forma simples e privada.
- Visão de futuro (fora do escopo do MVP): empresas interessadas no clima emocional de suas equipes, por meio de dados agregados e anônimos baseados apenas em texto.
- Não é indicado para quem precisa de atendimento imediato, de diagnóstico ou de acompanhamento clínico. Nesses casos, o app apenas acolhe e indica contatos de apoio (SAMU 192 e CVV 188).
