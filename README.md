![BRN Voice: controle o Windows falando em português. Teste fechado, inscrições abertas](img/capa.svg)

O BRN Voice é um programa que mexe no Windows pra você. Você fala "abre o YouTube e pesquisa receita de bolo" e ele abre, digita e pesquisa.

Ele está em teste com um grupo pequeno, e é por esta página que você pede pra entrar.

<p align="center"><a href="https://github.com/BrunolacerdaDev/brn-voice-teste/issues/new?template=quero-testar.yml"><img src="img/botao.svg" alt="Quero participar do teste" width="340"></a></p>

## Por que o grupo é pequeno

Estou limitando o número de pessoas porque quero ter contato com quem está testando: saber como cada um usa, o que deu errado e o que faltou. Com muita gente de uma vez, eu não conseguiria acompanhar.

Por isso o programa fica num repositório privado e eu libero o acesso pessoa por pessoa. Em troca, peço que você use de verdade e me conte o que achou, principalmente quando ele errar.

## O que dá pra pedir

| Pra quê | Você fala |
|---|---|
| Programas e sites | "abre a calculadora", "abre o YouTube e pesquisa receita de bolo" |
| O que está na tela | "clica no segundo vídeo", "clica no ícone de engrenagem", "rola pra baixo" |
| Janelas e som | "coloca o Chrome do lado direito", "muta o Spotify", "volume em 30" |
| Arquivos | "arrasta o relatório pra pasta Fotos" |
| Mensagens | "manda uma mensagem pro Pedro falando que chego às oito" |

![O painel do BRN Voice, com uma mensagem pronta e a contagem antes do envio](img/painel.png)

Este painel fica no rodapé da tela e mostra o que ele entendeu. Mensagem ele não manda direto: espera 2 segundos, e nesse tempo dá pra cancelar ou corrigir falando. Se você disser "para", ele larga tudo.

## Quanto tempo ele leva

Ele não espera você terminar a frase. No pedido do YouTube, o site abre 1,15 segundo antes da última palavra, e a busca sai 0,33 segundo depois dela.

![Segundos entre o fim da fala e o pedido feito, para dez tipos de pedido](img/tempo.svg)

Os pedidos mais comuns nem passam por IA, por isso saem tão rápido. O "pedido livre" da última linha é o que precisa dela.

## Quanto ele acerta

| O que foi testado | Acertos |
|---|---|
| Pedidos com o Claude decidindo | 108 de 108 |
| Pedidos com o ChatGPT grátis | 36 de 36 |
| Pedidos com um modelo rodando no próprio PC, sem internet | 64 de 72 |
| Ignorar conversa que não era com ele | 80 de 80 frases |
| Achar ícones e imagens pela aparência | 126 de 159 |

Os pedidos foram feitos num computador simulado, e as vozes dos testes são sintéticas. Com voz de gente, microfone comum e barulho em volta, ele vai errar mais. Quanto mais, é o que este teste vai mostrar. Os tempos e os ícones foram medidos num PC com placa RTX 5060 Ti.

## Comparado com o Skydive

O [Skydive](https://openai.com/index/meet-skydive/), da OpenAI, é o que existe de mais parecido, e foi dele que tirei a ideia de começar a agir antes de a frase acabar. Os dois recebem pedido por voz, abrem programas, clicam, digitam, mostram na tela onde fica alguma coisa, esperam alguns segundos antes de mandar uma mensagem e param com dois toques no Esc.

O que muda:

| | BRN Voice | Skydive |
|---|---|---|
| Preço | sem mensalidade própria, usa a conta de IA que você já tem (funcionou até com o ChatGPT grátis) | vem no ChatGPT Pro, a partir de R$ 525 por mês (no Plus, só um teste grátis de fim de ano) |
| Limite de uso | só conta o pedido que precisa de IA; ouvir não gasta | 5 horas por semana no Pro mais barato, e ouvir em silêncio também conta |
| Tempo de resposta | 0,33 a 1,8 s nos pedidos comuns, 2,32 s quando precisa de IA | a OpenAI não divulga em segundos; diz que reage 17 vezes mais rápido que o controle de computador que o ChatGPT já tinha |
| Tarefas longas, com muitas etapas | ainda não medi | cerca de 2 minutos por tarefa no teste OSWorld 2.1, segundo a OpenAI |
| Como enxerga a tela | lê o texto da janela, e usa a imagem só pra achar o que não tem nome | vídeo ao vivo da área de trabalho inteira |
| O que sai do PC | texto, ou nada com um modelo local | vídeo da tela e som do microfone; a OpenAI diz que não guarda nenhum dos dois |
| Qual IA | Claude, ChatGPT, Gemini ou modelo local | só a da OpenAI |
| Pedido digitado | ainda não tem | tem |
| Sem internet | funciona, com modelo local e menos acerto | não funciona |
| Sistemas | Windows | Windows e Mac |
| Instalação | baixar, instalar e configurar as peças | já vem no aplicativo do ChatGPT |
| Placa de vídeo | faz diferença: sem ela, não reconhece ícones | não precisa de uma boa, o modelo roda na OpenAI |

O Skydive ganha em facilidade pra instalar e, pelo que a OpenAI mostra, em tarefa longa. O BRN Voice ganha em custo, em privacidade e em poder escolher a IA.

Ainda não rodei os mesmos pedidos nos dois, lado a lado, então não dá pra dizer qual é mais rápido. Os dados do Skydive vêm do [anúncio](https://openai.com/index/meet-skydive/), da [página de ajuda](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) e da [página de preços](https://chatgpt.com/pricing/) da OpenAI, lidos em 30/12/2026.

## Como funciona

![Ouvido, olhos e mãos rodam no seu PC; quem decide é a IA que você escolher](img/como-funciona.svg)

O som do microfone e as imagens da tela não saem do seu PC. Quando o pedido precisa de IA, ela recebe só texto: a sua frase, seus pedidos recentes, o que está escrito na janela da frente e os títulos das outras. Se você usar um modelo local, nem isso sai.

## O que seu PC precisa ter

| | Mínimo | Melhor |
|---|---|---|
| Windows | 10 (versão 2004) | 11 |
| Placa de vídeo | nenhuma, mas aí ele não reconhece ícones | NVIDIA com 8 GB |
| Memória | 8 GB | 16 GB |
| Espaço em disco | 3 GB | 12 GB |

Você também vai precisar de um microfone, do Google Chrome (é o único navegador em que ele mexe nas páginas) e de uma conta no Claude, no ChatGPT ou no Gemini. Sem nenhuma delas, dá pra usar um modelo local.

Ele só entende português e ainda não foi testado com placa AMD ou Intel. Se a sua for uma dessas, seu teste ajuda bastante.

## Como entrar

1. Clique no botão e responda três perguntas. Precisa de uma conta no GitHub, que é grátis.
2. Se eu aprovar, o convite chega no e-mail dessa conta. Ele vence em 7 dias.
3. Aceite o convite e siga o passo a passo de instalação que está lá.

<p align="center"><a href="https://github.com/BrunolacerdaDev/brn-voice-teste/issues/new?template=quero-testar.yml"><img src="img/botao.svg" alt="Quero participar do teste" width="340"></a></p>

O pedido fica público, com seu usuário do GitHub. Não escreva e-mail, telefone nem senha nele.
