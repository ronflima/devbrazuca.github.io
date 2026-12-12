---
layout: post
title: "IA: Uma ferramenta"
subtitle: "Não existe bala de prata"
image: "https://images.pexels.com/photos/8294591/pexels-photo-8294591.jpeg"
author: ronaldo
featured: true
categories: [Tecnologia]
---

De vez em quando esbarro com alguém que diz que a IA removeu os programadores da jogada e democratizou o código. Não é bem assim. E
aqui está um pequeno artigo para dissertar sobre o quanto este pensamento está incorreto e é perigoso para as empresas.

## A TI demora para entregar as demandas

Este é o primeiro argumento que é usado para dizer porque a IA democratizou o código: "a TI demora demais e agora consigo fazer em
minutos o que eles demoram semanas". Eu entendo perfeitamente esta afirmativa. E ela vem de uma percepção, totalmente correta: a TI
demora mesmo para entregar. Dentro da minha experiência como desenvolvedor, este é um sintoma de desorganização corporativa e não
porque a TI não tem competência.

Conforme abordei no artigo [Trabalho não-planejado](https://brazuca.dev/empreendedorismo/2026/10/07/o-assassino-silencioso.html), a
TI sofre com os atropelos de uma estrutura desorganizada, tendo de mudar de contexto a cada segundo por que alguém mandou agilizar
alguma demanda. E um dos sintomas de que o trabalho está desorganizado é este: aumento no tempo de entregas, piora na qualidade,
sobrecarga do time de desenvolvimento, só para citar os sintomas "clássicos".

## O código que eu faço com IA é mais rápido

Sim, o código feito por IA sai em segundos. Porém, como você garante que este código é eficiente, está dentro das regras de
governança e segurança da sua empresa? Como você garante que este código não vai criar backdoors que podem ser explorados por
criminosos digitais? A lista de perguntas sobre o que precisa ser feito para que o código gerado seja "enterprise grade" vai muito
além dessas poucas perguntas que reproduzi aqui.

Outro ponto importante: o código é apenas uma das várias etapas de qualquer projeto de desenvolvimento. E não é a mais importante,
mas uma das etapas finais. Afinal, o código é o artefato final de uma cadeia de eventos que precisam acontecer antes:

- Análise e entendimento do problema. Assim, o problema é totalmente entendido em todos os seus aspectos incluindo-se as restrições,
  como os dados se relacionam, quem participa das integrações que podem ser necessárias, e assim por diante.
- Criação e modelamento da solução. Todo software é uma solução a um modelo matemático, o modelo da solução. Este modelo leva em
  conta como o software interage com todos os atores envolvidos no problema, determina protocolos de comunicação, o que precisa ser
  persistido, qual informação é volátil, quem pode acessar o que, etc.
- Criação dos artefatos da solução. Aqui é quando o código e sua documentação são criados.
- Testes de aceite, consistência e integridade. Tudo precisa ser testado e aprovado de acordo com a governança e práticas da empresa. 
- Implantação. Como esse software será implantado e operado. E aqui são necessários procedimentos bem documentados sobre a
  implantação, levando em conta que algo pode dar errado e a produção possa sofrer o temido "rollback".
- Operação. Alguém precisa operar isso daí, atualizando imagens de sistemas operacionais, SGDBs. E os usuários precisam, também, ser
  treinados.
  
A IA acelera todas as etapas de um projeto, mas precisa ser vista como uma ferramenta, e não como algo que é capaz de substituir o
"programador". E é importante dizer que "programador" é um conceito inadequado e que não serve mais para a realidade do
mercado. Ninguém faz apenas "programação" hoje em dia. Com a melhora das ferramentas os desenvolvedores fazem a análise,
modelamento, criam a solução, documentam todas as etapas e ainda tratam da codificação, testes e implantação. A codificação, ou
seja, o processo de transformar os documentos em código, é apenas uma pequena parte de todo o processo que é executado por um
desenvolvedor.

## IA: uma ferramenta multiplicadora

A IA é uma ferramenta multiplicadora e não uma solução que substitui pessoas. Ela ainda necessita que alguém a use para que o código
seja feito. Ainda precisa que alguém entenda o problema, modele e crie os contextos corretamente. O uso adequado de uma LLM durante
todo o processo acelera não apenas a codificação, mas também o entendimento do problema. Por exemplo, um RAG pode ser utilizado para
avaliar toda a documentação fornecida por um cliente durante a fase de análise do problema. Isso acelera o entendimento do problema
e o modelamento da solução.

No entanto, é preciso ter conhecimento para usar a ferramenta. Não é porque a IA consegue gerar código que agora você é um
programador. Escrever código não faz de ninguém desenvolvedor assim como saber ler e escrever não faz de ninguém um escritor de
livros. Da mesma forma, você não vai substituir um médico pela IA, vai? Ou você vai no consultório ver o que você tem de errado?
Mesmo que o médico use IA, ele pode avaliar os resultados da mesma com base no conhecimento e experiência, provendo, inclusive,
soluções mais adequadas para o seu problema.

A IA multiplica e não substitui. E achar que uma pessoa não-técnica pode substituir um desenvolvedor pode causar danos irreparáveis
a uma empresa quando os problemas causados pelas falhas de segurança e conformidade do código gerado acontecerem. Afinal, uma pessoa
não-técnica não tem condições de afirmar se o código gerado está correto ou não.
