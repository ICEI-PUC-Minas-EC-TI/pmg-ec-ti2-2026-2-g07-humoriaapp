# Principais ferramentas para a produção

## Serviços de IA utilizados

| Modo | Serviço de IA |
|---|---|
| Texto | Google Gemini (LLM) |
| Voz | Azure AI Speech (transcrição da fala) |
| Foto do dia | Azure AI Vision (descrição da imagem) |

Nos três modos, a análise final do relato (emoções, sentimento e sugestão) é feita pelo Gemini. No modo foto, o app sorteia uma imagem fixa, o Vision a descreve e o Gemini cria uma pergunta de reflexão.

## Plataforma-alvo

Aplicação web executada no navegador.

## Estrutura de diretórios e arquivos

```
.
├── index.html                   # página para conversas livres, tanto no do modo texto quanto no modo áudio
├── index_analise_imagem.html    # página do modo pergunta por foto
├── script.js                    # "back-end" da aplicação, com as chamadas das APIs, sorteio da imagem, histórico, etc. 
├── style .css                   # estilização da página
├── imagens/                     # imagens fixas do modo foto
└── README.md
```

## Linguagens, bibliotecas e versões

* HTML5, CSS3 e JavaScript
* Azure Speech SDK para JavaScript: 1.53.0, via CDN (jsDelivr), fixada em `conversa_voz.html` 
* Gemini API: endpoint `v1beta/interactions` (Interactions API, em beta), modelo `gemini-3.5-flash` (constante `MODELO` em `script.js`) 
* Azure AI Vision (Image Analysis): API REST `api-version=2024-02-01`, recursos `caption` e `tags` 
* Azure AI Speech: reconhecimento em pt-BR, `recognizeOnce` (até 30 segundos por gravação) 

## Dependências

- Navegador atualizado, com internet (o SDK do Speech vem de CDN e as APIs são externas).
- Uma chave de API do **Google Gemini** (Google AI Studio).
- Um recurso **Azure AI Speech** (chave e região).
- Um recurso **Azure AI Vision** (chave e endpoint).

## Configuração das chaves

Não há variáveis de ambiente nem arquivo `.env`. As chaves são digitadas pela pessoa na própria página, ficam apenas na aba do navegador (`sessionStorage`) e somem ao fechar a aba. 

## Privacidade e uso responsável

- Não há servidor nem banco de dados. O histórico vale só para a sessão.
- As páginas avisam que o conteúdo é gerado por IA, pode conter imprecisões e não substitui um profissional.
- O áudio não é guardado pelo app; ele é enviado ao Azure Speech só para a transcrição. O texto vai ao Gemini e, no plano gratuito, o Google pode usar o conteúdo para melhorar seus produtos. Por isso, use dados fictícios nos testes.

## Limitações

- É um protótipo acadêmico, não um produto de saúde.
- A detecção de dados pessoais e de sinais de risco usa regras simples e pode errar.
- O tempo de resposta depende dos serviços externos e pode variar. Nomes de modelos e formatos de requisição também mudam com o tempo.

## Créditos das imagens

- Imagens tiradas dos site: https://pixabay.com/pt/
