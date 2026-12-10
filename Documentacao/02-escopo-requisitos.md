# Escopo e Requisitos

## Escopo da solução

- Duas páginas web: modo de conversa livre e resposta de perguntas guiadas.
- Análise do relato pelo Gemini e sugestão de bem-estar.
- Transcrição da fala (Azure AI Speech) e descrição de imagens fixas (Azure AI Vision).
- Controles de ética: aviso de IA, detecção de sinais de risco e recusa fora do escopo.
- Histórico da sessão compartilhado entre as páginas.
- Tratamento de erros por serviço.

## Fora do escopo

- Diagnóstico, aconselhamento médico ou psicológico e acompanhamento clínico.
- Análise de expressões faciais ou qualquer outra inferência de emoção por biometria.
- Contas de usuário, banco de dados e armazenamento permanente de dados.
- Gráfico de evolução do sentimento ao longo dos dias.
- Servidor próprio (backend), aplicativo móvel nativo e dashboard para empresas.
- Armazenamento de áudio ou de imagens do usuário.

## Requisitos funcionais

| ID | Requisito |
|---|---|
| RF01 | **Modo texto:** o usuário escreve um relato, uma leitura do sentimento (de -1 a 1) e uma sugestão de bem-estar. | 
| RF02 | **Modo voz:** gravar a fala (até 30 segundos), transcrever em português do Brasil, permitir revisar e editar a transcrição antes de analisar |
| RF03 | **Modo foto:** sortear uma entre 10 imagens fixas, descrevê-la, gerar uma pergunta de reflexão e analisar a resposta do usuário como no modo texto. |
| RF04 | Manter o histórico da sessão (modo, relato e resultado), compartilhado pelas duas páginas. |
| RF05 | Receber as chaves dos serviços na própria página, com opção de mostrar ou esconder. |
| RF06 | Tratar os erros de cada serviço com mensagem específica, sem travar a tela e sem apagar o texto digitado. |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-001 | Usabilidade: Interface e mensagens em português do Brasil, com orientações claras em cada passo e mensagens de erro compreensíveis. |
| RNF-002 | Privacidade: Sem servidor próprio e sem banco de dados. Chaves e histórico ficam só na aba do navegador (`sessionStorage`). O áudio não é guardado pelo app. |
| RNF-003 | Segurança: O texto devolvido pela IA é exibido como texto, nunca como HTML. A versão do SDK do Speech é fixada na página. |
| RNF-004 | Transparência: Aviso permanente de conteúdo gerado por IA, aviso de uso dos dados pelo Gemini no plano gratuito e registro do uso de IA no desenvolvimento (README). |
| RNF-005 | Compatibilidade: Navegadores Chrome e Edge atualizados. |
| RNF-006 | Manutenibilidade: HTML, CSS e JavaScript puros, sem frameworks. Modelo, glossário, palavras de risco e imagens ficam em constantes fáceis de editar. |


## Restrições

- **Tecnológicas:** o front-end é feito só com HTML, CSS e JavaScript, sem servidor próprio. Por isso, as chaves de API são digitadas na página e ficam expostas ao próprio usuário. 
- **Serviços e custos:** planos gratuitos têm limites de uso, a transcrição aceita até 30 segundos por gravação, e o crédito do Azure for Students tem validade. No plano gratuito do Gemini, o Google pode usar o conteúdo enviado para melhorar seus produtos, então os testes usam dados fictícios.
- **Legais e éticas:** dados emocionais e biométricos são sensíveis (LGPD). O app não faz diagnóstico, não usa análise facial e não substitui acompanhamento profissional.

## Critérios de sucesso

| Critério | Como verificar |
|---|---|
| Os três modos funcionam de ponta a ponta com as chaves reais | Roteiro de testes manuais do README, em cada página |
| Existem três serviços de IA de tipos distintos | Gemini (LLM de texto), Azure Speech (voz) e Azure Vision (visão computacional) respondendo no app |
| Resultados exibidos com clareza | Cada resposta mostra emoções com definição, leitura do sentimento e  sugestão |
| Histórico da sessão | As análises aparecem no histórico, permanecem ao trocar de página |
| Erros tratados em cada serviço | Chave inválida, falta de internet e microfone negado geram mensagens específicas, sem travar a tela e sem apagar o texto |
| Controles de ética funcionando | Aviso de IA visível e uma frase de risco que mostra o SAMU e o CVV sem chamar a IA |
| Recusa fora do escopo | Um pedido de diagnóstico recebe uma recusa educada |
