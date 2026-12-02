---
title: "A hipótese de Riemann foi provada. E quem a compreende?"
date: 2026-12-02 09:00:00 -0300
categories: [Miscelânea, Matemática]
tags: [hipótese de Riemann, Levent Alpöge, Claude, Lean, Mathlib, Ken Ono, Terence Tao, formação de professores, ensino de matemática, inteligência artificial, futuro da matemática]
math: true
description: "Em 20 de novembro, Levent Alpöge anunciou uma prova da hipótese de Riemann, feita com o Claude e escrita em 17 milhões de linhas de Lean. Este texto conta o que aconteceu, brinca com duas 'consequências' que circularam nas redes e termina onde a série sempre quis chegar: na formação dos nossos alunos."
---

> **Último texto da série sobre matemática e inteligência artificial.** Ela começou em julho, com o [contraexemplo da Conjectura Jacobiana](/posts/conjectura-jacobiana-contraexemplo-ia/), passou pelo [diagrama de Tao](/posts/matematica-na-era-da-ia/), pelo [avanço de agosto sobre os zeros da zeta](/posts/hipotese-de-riemann-avanco-inesperado/), pela trilogia de Navier–Stokes ([I](/posts/navier-stokes-i-anatomia-de-um-problema-do-milenio/), [II](/posts/navier-stokes-ii-a-controversia-contada-pelos-documentos/), [III](/posts/navier-stokes-iii-o-que-significa-ser-matematico-na-era-da-ia/)), pelo [6 de outubro](/posts/dia-6-de-outubro-de-2026-o-dia-que-mudou-a-matematica/) e pelo [Projeto Bourgain](/posts/o-projeto-bourgain-digerir-matematica-na-era-das-maquinas/). Todos os textos estão na [Miscelânea](/miscelanea/). Com este, a série se encerra aqui no site e segue para o livro *Reminiscências Matemáticas*.

No texto sobre o 6 de outubro, terminei imaginando David Hilbert acordando de um longo sono e fazendo a pergunta de sempre: *a hipótese de Riemann foi provada?* A resposta que eu tinha para lhe dar, em 15 de outubro, era estranha, mas era um **não**: os zeros da zeta tinham acabado de ser presos numa faixa, entre as retas $\operatorname{Re} s=1/8$ e $\operatorname{Re} s=7/8$, por um manuscrito assinado por uma empresa.

Trinta e seis dias depois, a resposta mudou. Na manhã de sexta-feira, 20 de novembro de 2026, Levent Alpöge, matemático da Anthropic, publicou no seu site pessoal uma nota de quatro páginas. Nela, diz acreditar que encontrou, trabalhando com o Claude, uma demonstração da hipótese de Riemann. Junto com a nota vinham cerca de **17 milhões de linhas** de código Lean. No dia seguinte, as organizações que mantêm o Lean e sua biblioteca matemática declararam ter **plena confiança** de que a demonstração está correta.

Se Hilbert acordasse hoje, teríamos de lhe dizer: *sim, professor, muito provavelmente.* E ele faria a segunda pergunta, a que fechou o texto de outubro: **e quem a compreende?** Este texto é sobre essa pergunta, e sobre o que ela significa para quem, como eu, passa a vida numa sala de aula.

## O que aconteceu

Comecei a série pedindo cautela com manchetes, e não vou abandonar o hábito no último texto. Organizo os fatos pelas fontes primárias: a nota do próprio Alpöge, o repositório, a declaração da comunidade Lean e a cobertura da *Quanta Magazine*, da *Science News* e do *Scientific American*.

| Data | O que aconteceu |
| --- | --- |
| 6 de outubro | Data do primeiro dos vinte passos listados na nota de Alpöge. É o mesmo dia em que a OpenAI publicou os 722 manuscritos. |
| 15 de novembro | Oito dos vinte passos têm esta data, entre eles as cadeias de levantamentos teta que dão o expoente $1/2$. Alpöge consulta Dario Amodei, presidente da Anthropic, sobre como anunciar. |
| 16 de novembro | Na madrugada, o último passo: a hipótese generalizada. Alpöge espera alguns dias antes de divulgar. |
| 19 de novembro | A Anthropic estreia na bolsa Nasdaq. Alpöge escreveria depois que o momento não podia ser pior, e recusa a leitura cínica da coincidência. |
| 20 de novembro, manhã | A nota de quatro páginas e o arquivo de 17 milhões de linhas, dividido em catorze partes, vão ao ar no site de Alpöge. |
| 20 de novembro | Andrew Sutherland (MIT) é o primeiro a compilar o código, pouco antes do meio-dia. Simon DeDeo (Carnegie Mellon) compila horas depois. Um espelho público aparece no GitHub. |
| 20 de novembro | No mesmo dia, Ravi Vakil, presidente da AMS, divulga um manuscrito de 940 páginas de Alessandro Masullo, pós-doutorando em Stanford, com outra prova da hipótese generalizada, escrita sem nenhuma IA. Cerca de oito horas depois, Vakil registra que leitores apontaram problemas no texto, encontrados com ajuda de modelos de IA. |
| 21 de novembro | O Lean FRO e a Mathlib Initiative publicam a declaração conjunta de plena confiança. No mesmo dia sai o primeiro rascunho de uma exposição da prova para a função zeta, organizada por Michael Rubinstein (Waterloo). |
| 22 de novembro | Ken Ono publica no *Guardian* o ensaio "Por que não vou deixar a matemática". |
| 24 de novembro | A *Quanta* registra que Alpöge disse estar brincando ao falar em 250 mil páginas de texto. |
| 25 de novembro | Uma versão bem mais curta da formalização, de cerca de 76 mil linhas, escrita pelo Claude, aparece no GitHub e é adotada pela comunidade Lean como edição legível. |

Três coisas nesta tabela merecem um comentário antes de seguirmos.

A primeira é o **formato**. A prova não saiu como artigo. Saiu como código, acompanhado de uma nota que o próprio autor descreve como compressão com perdas de um argumento muito longo. Alpöge diz ter preferido publicar só o Lean a pôr no ar um texto ilegível; diz também que espera simplificações grandes e rápidas, e que pretende ele próprio entender o argumento e escrevê-lo direito. Reconhece ter pouco domínio de algumas das ferramentas usadas, como as formas automorfas em grupos de posto alto, e avisa que partes da nota parafraseiam um resumo do Claude que talvez não faça sentido algum. Poucas vezes um anúncio desse tamanho veio com tanta franqueza sobre o que o seu autor ainda não sabe.

A segunda é a **velocidade da verificação**. Em outubro, o problema era que o Lean confere o enunciado tal como foi digitado, e ninguém garantia que ele dizia o mesmo que o artigo. Aqui o enunciado não foi digitado pelo autor: é a definição `RiemannHypothesis` que já estava na Mathlib, examinada há anos por especialistas. E a checagem foi feita em camadas, como mostro adiante.

A terceira é o **contraste com Masullo**. No mesmo dia, uma prova inteiramente humana, de 940 páginas, que Brian Conrad vinha lendo havia meses; e, em oito horas, a notícia de que máquinas tinham ajudado a encontrar problemas nela. Uma tentativa anterior de Masullo também não tinha resistido, e os teóricos dos números esperam o escrutínio antes de opinar. Não sei o que vai sobrar dessas 940 páginas. Sei que a cena resume a época: uma prova escrita por gente e conferida, em parte, por máquinas, ao lado de uma prova escrita com uma máquina e conferida, em parte, por gente.

Um registro que considero importante. O nome de Alpöge já tinha aparecido nesta série, em agosto: foi ele, com Ralph Furman, quem examinou dentro da Anthropic o resultado do Claude que elevou de 41,6% para 67,2% a proporção de zeros comprovadamente sobre a reta crítica. Naquele texto escrevi, com todas as letras, que aquilo **não** era uma prova da hipótese de Riemann. Três meses depois, a frase precisa de uma nota com data.

## O que foi provado, exatamente

O arquivo principal do repositório, `Main.lean`, contém cinco teoremas. O primeiro é a hipótese de Riemann tal como a Mathlib a define:

$$
\forall s\in\mathbb{C}:\qquad \zeta(s)=0,\quad s\notin\{-2,-4,-6,\ldots\},\quad s\neq 1\ \ \Longrightarrow\ \ \operatorname{Re} s=\tfrac12 .
$$

A condição $s\neq1$ está ali por uma convenção técnica da biblioteca, que atribui um valor à zeta no polo. Os outros quatro teoremas tratam das funções $L$ de Dirichlet. O mais forte deles diz que, para todo caractere de Dirichlet $\chi$,

$$
L(s,\chi)\neq 0 \qquad\text{sempre que}\qquad \operatorname{Re} s>\tfrac12,
$$

com a exceção óbvia do polo em $s=1$ quando $\chi$ é o caractere trivial. Pela equação funcional, isso coloca todos os zeros não triviais de todas as funções $L$ de Dirichlet primitivas sobre a reta $\operatorname{Re} s=1/2$. É a **hipótese de Riemann generalizada para funções $L$ de Dirichlet**. Não é a hipótese generalizada para todas as funções $L$ automorfas, nem a hipótese estendida para as funções zeta de Dedekind de corpos de números, que Alpöge diz esperar obter com mais tempo.

Isso basta para muita coisa. A consequência do manuscrito de outubro que eu mais gostei de contar aqui, a cota polilogarítmica para o menor não resíduo quadrático módulo $p$, passa a valer na forma que se conhecia sob a hipótese generalizada: pela cota explícita de Bach (1990), $n(p)<2(\log p)^{2}$. E o Teorema dos Números Primos ganha o termo de erro que Riemann sonhava, que se deduz da hipótese pelo argumento clássico de von Koch (1901):

$$
\pi(x)=\operatorname{Li}(x)+O\big(\sqrt{x}\,\log x\big).
$$

Em outubro, o melhor expoente incondicional era $7/8$, se o manuscrito da OpenAI estivesse certo. Agora é $1/2$, que é o melhor possível.

### Como se verifica um teorema de 17 milhões de linhas

A declaração do Lean FRO e da Mathlib Initiative lista quatro critérios e diz como cada um foi cumprido. Vale contar, porque responde a quase todas as dúvidas que levantei em outubro.

1. **O enunciado é o certo.** É a definição da própria Mathlib, e não uma escrita pelo autor da prova.
2. **A biblioteca compila.** Dezenas de pessoas relataram compilação sem erros, reproduzindo o mesmo arquivo de exportação da prova.
3. **O código prova aquele enunciado, e não outro.** A comunidade criou um arquivo que isola o enunciado e importa apenas a Mathlib, e duas ferramentas independentes confirmaram que o teorema provado coincide com o da biblioteca. É a resposta direta ao problema do artigo de Cambridge sobre Navier–Stokes, em que o que compilava não era o que estava no papel.
4. **A prova é válida.** A exportação foi conferida pelo núcleo oficial do Lean e por verificadores independentes escritos em outras linguagens, dois deles acompanhados de uma prova formal, relativa à teoria dos conjuntos, de que não aceitam uma prova falsa. A checagem foi feita sobre uma exportação inerte, isolada de qualquer código malicioso que pudesse estar nas fontes.

Lembra-se do episódio de Collatz, em julho, em que uma prova compilava porque explorava um defeito no núcleo do Lean? O item 4 existe por causa de histórias como aquela. Quem verifica o verificador? Aqui, mais de um verificador, escritos por pessoas diferentes, em linguagens diferentes.

A declaração termina com uma frase que me parece a mais honesta de toda a semana: os signatários dizem esperar que a comunidade matemática explique **as ideias novas** desta prova. Certificar não é explicar. O Lean diz que o teorema é verdadeiro. Ainda não diz por quê.

## O que se entende da prova, por enquanto

Antes de qualquer coisa, a ressalva que fiz em outubro, agora mais forte. Não sou teórico dos números, e ninguém, neste momento, compreende esta demonstração por inteiro. O que segue é o que consegui acompanhar da nota de Alpöge e, sobretudo, do rascunho de exposição organizado por Rubinstein. Esse rascunho, aliás, foi redigido por três sistemas de IA (Claude Fable 5.2, Codex Astra 6.2 e Gemini Carbon) a pedido dele, e declara-se um trabalho em andamento. Até a digestão, como se vê, começou com máquinas.

### Um critério de um lado só

O ponto de partida é uma soma sobre potências de primos, com um peso em forma de rampa. Com a função de von Mangoldt, $\Lambda(n)=\log p$ se $n=p^h$ e $\Lambda(n)=0$ nos outros casos, define-se

$$
S(x)=\sum_{n\ge1}\Lambda(n)\Big(\frac{x}{n}-1\Big)_{+},
\qquad
G(x)=S(x)-x\log x+(1+\gamma)\,x,
$$

em que $(y)_+=\max\{y,0\}$ e $\gamma\approx 0{,}5772$ é a constante de Euler–Mascheroni. A fórmula explícita liga $G$ aos zeros da zeta:

$$
G(x)=\log 2\pi-\sum_{\rho}\frac{x^{\rho}}{\rho(\rho-1)}+O\big(x^{-2}\big).
$$

Se todos os zeros têm parte real $1/2$, cada termo da soma tem tamanho da ordem de $\sqrt{x}$. A recíproca é o que importa: basta uma cota **de um lado só**. Se $G(x)\le x^{\theta}$ para todo $x$ grande, então $\zeta(s)\neq0$ em $\operatorname{Re} s>\theta$. A exposição mostra que basta até menos: a cota em intervalos $[Y,Y^{3/2}]$, para valores arbitrariamente grandes de $Y$. A hipótese de Riemann segue, então, se para todo $\varepsilon>0$ existirem $Y$ arbitrariamente grandes com

$$
G(x)\le x^{1/2+\varepsilon}\qquad\text{para } x\in[Y,Y^{3/2}].
$$

Repare no tipo de enunciado. Não se pede controlar uma soma oscilante em valor absoluto, que é o que sempre se tentou. Pede-se só que ela não seja grande demais **para cima**. É uma desigualdade de positividade, e é por aí que entra o resto.

### Tchebychev, outra vez

O resto começa com uma ideia de 1852 que todo aluno de teoria dos números conhece, ou deveria conhecer. Tchebychev observou que o coeficiente binomial $\binom{2n}{n}$ é divisível por todos os primos $p$ com $n<p\le2n$, e é menor que $4^n$. Logo

$$
\prod_{n<p\le 2n}p\ \le\ \binom{2n}{n}\ <\ 4^{n}
\qquad\Longrightarrow\qquad
\sum_{n<p\le 2n}\log p\ <\ n\log 4 .
$$

O princípio por trás é simples: se $\Delta$ é um inteiro **não nulo** e $p^{e_p}$ divide $\Delta$ para cada primo $p$, então

$$
\sum_{p} e_p\log p\ \le\ \log\lvert\Delta\rvert .
$$

Divisibilidade obriga tamanho. Tchebychev tirou daí cotas para os primos que chegam perto do Teorema dos Números Primos e param. O motivo, explica a exposição, está na fórmula de Legendre para o expoente de $p$ em $n!$, que é $\sum_{h\ge1}\lfloor n/p^{h}\rfloor$: as partes inteiras jogam fora exatamente a informação fina de que se precisaria.

### Derivar números inteiros

Aqui entra a ideia nova. Em corpos de funções, o análogo da hipótese de Riemann foi provado por Weil em 1948 e, de modo elementar, por Stepanov em 1969: constrói-se um polinômio auxiliar que se anula com **multiplicidade alta** nos pontos que se quer contar, e compara-se essa multiplicidade com o grau. A nota de Alpöge diz que ele procurava o análogo para os inteiros, algo como derivar números inteiros. Nos corpos de funções, derivar é natural. Nos inteiros, não há derivada.

O substituto vem das **curvas elípticas com multiplicação complexa**. Derivadas sucessivas de certas funções sobre essas curvas produzem números cujos expoentes $p$-ádicos, nos primos inertes, têm a forma

$$
a\Big(\frac1p+\frac1{p^{3}}+\frac1{p^{5}}+\cdots\Big),
$$

suave, sem partes inteiras. O exemplo de brinquedo da exposição são os números ligados à lemniscata, a curva de Bernoulli, cuja curva elíptica tem multiplicação complexa pelos inteiros de Gauss. A partir daí, três defeitos precisam ser consertados: os erros de arredondamento, o fato de que só aparecem primos inertes e um fator 2 no tamanho. Um dos consertos produz, de modo natural, exatamente a rampa $(x/p^{h}-1)_+$ que aparece em $S(x)$. Foi a parte da exposição que mais me impressionou: o peso estranho da primeira fórmula deixa de ser estranho.

### Por que um meio

A multiplicidade, que no método de Stepanov vem das derivadas, vem aqui de **cadeias de levantamentos teta** entre grupos unitários, de comprimento da ordem de $\sqrt{X}$. A nota registra que foi o Claude quem sugeriu esse comprimento. O resultado é uma desigualdade aritmética principal, chamada (M) na exposição, cujo erro tem a forma

$$
\frac{E}{B}\ \le\ x^{C\varepsilon}\Big(\frac{x}{m}+\frac{x\,m}{k}+m+\frac{k}{n^{2}}\Big),
$$

com $m$ a multiplicidade. Os termos $x/m$ e $m$ se equilibram em $m\approx\sqrt{x}$, e é **daí** que sai o expoente $1/2$. A exposição observa que, se cada levantamento custasse $m^{2}$ em vez de $m$, o método pararia no expoente $2/3$. A nota de Alpöge tem um passo, datado de 15 de novembro, que fala justamente em parar em $2/3$ a priori e na necessidade de uma "divisão" para seguir adiante.

Gosto de registrar isso porque dá ao expoente $1/2$ uma origem que se pode contar a um aluno: ele aparece como o ponto de equilíbrio entre dois custos, como em tantos argumentos de análise que faço todos os dias.

### O que ainda não se entende

Muito. A exposição de Rubinstein é explícita: a desigualdade (M), o coração de tudo, **não** é provada ali; é citada do desenvolvimento em Lean. Também são citados, e não provados, os enunciados de integralidade, as estimativas de fórmula de traço e uma cota de cohomologia de Galois. Um dos passos da nota, uma identidade envolvendo um recobrimento de grau seis, nem foi encontrado no código. Terence Tao chamou o resultado de prova (enorme) só em Lean e disse que a digestão vai levar tempo; numa primeira leitura, ela parece usar toda a força do programa de Langlands e da geometria aritmética modernos. Ken Ono disse à *Science News* que nenhum ser humano consegue, sozinho, ter em mente todas as ideias da prova.

E há quem esteja francamente cético quanto ao texto. Maksym Radziwiłł, da NYU, que é agradecido na própria nota, disse à *Quanta* que ela contém «afirmações sem sentido», e que uma prova em Lean confere símbolos contra regras sem responder à pergunta de por que o resultado vale. A Associação pela Matemática Humana declarou, no dia do anúncio, que nenhum ser humano pode reivindicar a responsabilidade pela prova. Do outro lado, Bryna Kra, da Northwestern, chamou o resultado de conquista histórica e insistiu que havia um matemático experiente conduzindo o processo, o que não acontecia em outros resultados recentes.

Quanto ao prêmio de um milhão de dólares do Instituto Clay, as regras não mudaram: exigem publicação num veículo qualificado, ao menos dois anos de espera e aceitação geral da comunidade. Foi assim com Perelman. Será assim agora.

## Duas brincadeiras, e uma lição

No sábado, 28 de novembro, a página [Math1089](https://www.facebook.com/share/p/14w9D6TXmWY/), conhecida por divulgação matemática nas redes, publicou duas "aplicações" do novo teorema, que chamou de teorema de Riemann–Alpöge. A primeira prova que $\pi>3$. A [segunda](https://www.facebook.com/share/p/1VaDTeKesn/), que $e>2{,}6$. Ambas viralizaram, e os comentários foram o que se espera: um leitor comparou a coisa a usar uma bomba nuclear para abrir um pote de picles; outro lembrou que o hexágono inscrito dá $\pi>3$ há mais de dois mil anos; outro, que bastam cinco termos de $\sum 1/n!$ para ter $e>2{,}708$.

Tudo verdade. Mas as brincadeiras merecem mais do que uma risada, porque escondem uma lição que vou usar no fim deste texto. Vamos às contas, que conferi uma por uma.

### Primeira brincadeira: $\pi>3$

Seja

$$
\xi(s)=\frac{s(s-1)}{2}\,\pi^{-s/2}\,\Gamma\Big(\frac s2\Big)\,\zeta(s),
$$

a função $\xi$ de Riemann. Ela é inteira, satisfaz $\xi(s)=\xi(1-s)$, e seus zeros são exatamente os zeros não triviais $\rho$ da zeta. Além disso, $\xi(0)=\xi(1)=\tfrac12$. **Supondo a hipótese de Riemann**, os zeros são $\rho=\tfrac12\pm it_n$, com $0<t_1\le t_2\le\cdots$ reais, e a fatoração de Hadamard, agrupando cada zero com o seu simétrico, dá

$$
\xi(s)=\frac12\prod_{n=1}^{\infty}\frac{t_n^{2}+\big(s-\frac12\big)^{2}}{t_n^{2}+\frac14}.
$$

(Para conferir: o par $\rho=\tfrac12+it$, $1-\rho=\tfrac12-it$ contribui com $(1-s/\rho)(1-s/(1-\rho))=\big((s-\tfrac12)^2+t^2\big)/\big(\tfrac14+t^2\big)$.)

Agora tome $s=2$. Como $\tfrac{2\cdot1}{2}=1$, $\Gamma(1)=1$ e $\zeta(2)=\pi^{2}/6$, temos $\xi(2)=\pi^{-1}\cdot\pi^{2}/6=\pi/6$. Logo

$$
\frac{\pi}{6}=\frac12\prod_{n=1}^{\infty}\frac{t_n^{2}+\frac94}{t_n^{2}+\frac14}
\qquad\Longrightarrow\qquad
\frac{\pi}{3}=\prod_{n=1}^{\infty}\Big(1+\frac{8}{4t_n^{2}+1}\Big).
$$

Cada fator é estritamente maior que 1, e existe ao menos um zero. Portanto $\pi/3>1$, isto é,

$$
\boxed{\ \pi>3\ }
$$

Um comentarista notou, com razão, que falta enunciar esse "lema" de que existe ao menos um zero: sem zeros, o produto vazio daria $\pi=3$. O lema é verdadeiro, e antigo: Hadamard já sabia em 1893 que $\xi$ tem infinitos zeros, e Hardy provou em 1914 que infinitos deles estão sobre a reta crítica.

O produto converge depressa? Não muito. Com os 300 primeiros zeros, ele vale cerca de $1{,}0439$, contra $\pi/3\approx1{,}0472$. O primeiro fator, com $t_1\approx14{,}13$, é apenas $1{,}0100$. O número $\pi$ está escondido, fator a fator, em toda a sequência dos zeros.

### Segunda brincadeira: $e>2{,}6$

Agora tome a derivada logarítmica do mesmo produto em $s=1$. Cada fator contribui com

$$
\frac{d}{ds}\log\frac{t_n^{2}+(s-\frac12)^{2}}{t_n^{2}+\frac14}\Bigg|_{s=1}=\frac{1}{t_n^{2}+\frac14},
$$

de modo que

$$
\frac{\xi'(1)}{\xi(1)}=\sum_{n=1}^{\infty}\frac{1}{t_n^{2}+\frac14}.
$$

Do outro lado, calcula-se $\xi'(1)/\xi(1)$ pela definição. Usando $(s-1)\zeta(s)=1+\gamma(s-1)+\cdots$ e $\Gamma'(\tfrac12)/\Gamma(\tfrac12)=-\gamma-2\log2$,

$$
\frac{\xi'(1)}{\xi(1)}=1+\gamma-\frac12\log\pi+\frac12\big(-\gamma-2\log 2\big)=1+\frac{\gamma}{2}-\frac12\log(4\pi).
$$

Cada termo da soma é positivo. Logo $\log(4\pi)<2+\gamma$, ou seja,

$$
e^{2+\gamma}>4\pi .
$$

Como $\gamma<0{,}6$ e, pela primeira brincadeira, $\pi>3$, vem $e^{2{,}6}>e^{2+\gamma}>4\pi>12$. Elevando à quinta potência,

$$
e^{13}>12^{5}=248\,832>248\,115{,}3\ldots=2{,}6^{13},
$$

e portanto $\boxed{\,e>2{,}6\,}$. Com os valores exatos, a desigualdade $e^{2+\gamma}>4\pi$ dá $e>(4\pi)^{1/(2+\gamma)}\approx2{,}6700$.

Note que a segunda brincadeira usa a primeira. E note a margem: a soma $\sum_n 1/(t_n^{2}+\tfrac14)$ vale cerca de $0{,}0231$. A desigualdade $\log(4\pi)<2+\gamma$ é $2{,}5310<2{,}5772$, uma folga de menos de cinco centésimos, e toda essa folga vem dos zeros da zeta. O dobro dessa soma, $2+\gamma-\log 4\pi\approx 0{,}0461$, aparece logo nas primeiras páginas da exposição de Rubinstein. As brincadeiras usam as mesmas fórmulas que a prova de verdade.

### A lição: a hipótese que não fazia falta

Entre os comentários, um leitor concluiu que as brincadeiras mostravam que a hipótese de Riemann **equivale** a $e>2{,}6$. É o erro de lógica mais velho do mundo: de "RH implica $P$" e "$P$ é verdadeira" não se tira nada sobre RH. Daria uma boa questão de prova na disciplina de Fundamentos.

Mas há uma observação mais fina, que não vi ninguém fazer: **nenhuma das duas provas precisa da hipótese de Riemann**. A hipótese foi usada para escrever os zeros como $\tfrac12\pm it_n$, com $t_n$ real, e só. Sem ela, escreva $\rho=\beta+i\tau$. A fatoração de Hadamard, agrupando cada zero com o seu conjugado, dá

$$
\frac{\pi}{3}=\frac{\xi(2)}{\xi(0)}=\prod_{\tau>0}\Big\lvert 1-\frac{2}{\rho}\Big\rvert^{2}=\prod_{\tau>0}\frac{(2-\beta)^{2}+\tau^{2}}{\beta^{2}+\tau^{2}},
$$

e cada fator é maior que 1 se, e somente se, $\beta<1$. Do mesmo modo,

$$
\frac{\xi'(1)}{\xi(1)}=\sum_{\rho}\frac{1}{1-\rho}=\sum_{\rho}\frac{1-\beta}{(1-\beta)^{2}+\tau^{2}}>0
$$

assim que $\beta<1$ para todo zero. E que nenhum zero tem parte real 1 é exatamente o que Hadamard e de la Vallée Poussin provaram em 1896, no caminho do Teorema dos Números Primos. (Olhando com cuidado, bastaria até a faixa fechada $0\le\beta\le1$, que decorre do produto de Euler e da equação funcional, coisas que Riemann já tinha em 1859.)

Ou seja: a bomba nuclear estava descarregada. O que as brincadeiras de fato usam é a fatoração de Hadamard, a equação funcional, $\zeta(2)=\pi^2/6$ e a faixa crítica. Tudo do século XIX.

Eu não diria que isso estraga a piada. Diria que ela fica melhor, porque ilustra a pergunta que mais importa no momento em que vivemos: **o que uma demonstração realmente usa?** Um verificador formal responde à pergunta sobre os axiomas: o comando `#print axioms` do Lean lista aqueles de que uma prova depende, e o espelho da prova de Alpöge lembra que, numa prova limpa, só devem aparecer os três axiomas clássicos da biblioteca. Mas nenhum verificador diz que uma hipótese, embora usada, era **dispensável**. Perceber isso exige entender a prova. É uma habilidade que se ensina, e é dela que quero falar agora.

## Com Ken Ono

No domingo, 22 de novembro, dois dias depois do anúncio, o teórico dos números Ken Ono publicou no *Guardian* um ensaio cujo título, em português, seria *Por que não vou deixar a matemática, apesar de a IA resolver problemas centenários*. No dia seguinte, divulgou nas redes uma versão longa, de umas 2 500 palavras. Li as duas versões com a sensação rara de encontrar escrito, por outra pessoa, o que eu vinha tentando dizer nesta série.

Ono começa com uma confissão: no ano passado, quase largou a matemática. Em maio de 2025, liderava a equipe de teoria dos números do projeto FrontierMath, que escrevia problemas difíceis para testar modelos de linguagem, e viu um modelo ainda não lançado calcular todos os momentos dos números de Tamagawa de curvas elípticas, usando trabalhos de Bhargava, de Heath-Brown e artigos que o pai dele escrevera nos anos 1960. Ficou atordoado. Diz que o jovem de 25 anos que ele foi teria sido esmagado pelo que estamos vivendo, e admite que nada do que escreva pode tranquilizar quem está começando. Pode apenas explicar por que ficou.

A explicação passa pelo pai, também teórico dos números, que morreu em janeiro deste ano. Foi com ele que Ono aprendeu sobre Ramanujan, o indiano que dizia receber fórmulas de uma deusa em sonhos. Ono temia que o pai visse no seu trabalho com IA um abandono da matemática. O pai, em vez disso, comparou a IA a Ramanujan: uma fonte de descobertas vinda de um lugar inesperado, que nos deixa muito a compreender. Ono não toma a comparação ao pé da letra, mas conta que a resposta o levou às lágrimas e lhe deu permissão para continuar sendo matemático de um jeito que ele não previa.

Hoje Ono está licenciado da Universidade da Virgínia e trabalha na Axiom Math, empresa que usa IA para formalizar provas em Lean. A equipe concluiu a primeira formalização completa da classificação dos grupos finitos simples, uma das provas mais longas da história, e no caminho encontrou um problema numa rota publicada para um teorema importante, que corrigiu com um argumento alternativo. Ele faz questão de dizer que a matemática ali é das gerações que a criaram.

Até aqui, alguém poderia ler o ensaio como otimismo de quem trabalha na indústria. Não é. Ono endossa a declaração dos medalhistas Fields sobre o desalinhamento da IA na matemática, que eu discuti em outubro. Conta que uma palestra sua em Berkeley, dois dias depois do anúncio de Navier–Stokes, virou uma assembleia de quase duas horas e meia, com estudantes perguntando sobre crédito, transparência, contratações e sobre as próprias empresas de IA, inclusive a dele. E resume a sua posição numa frase dita numa reunião das Academias Nacionais americanas, que guardo como lema:

> «Esperança não é um plano, e nostalgia não é orientação.»

Os compromissos que ele assume são concretos. Os estudantes precisam de espaço para lutar com a matemática, errar e ganhar confiança no próprio raciocínio, e para questionar as ferramentas que usam. Ao orientar, Ono vai perguntar o que cada jovem matemático **compreendeu**, o que **originou** e o que **tornou possível**, porque ter acesso a um sistema poderoso não substitui nenhuma dessas três coisas. No que ajudar a publicar, o leitor deve saber o que foi provado, o que foi suposto e quem contribuiu com as ideias. Universidades, revistas, empregadores e agências de fomento precisam decidir o que vão apoiar e premiar, e estudantes, colegas jovens e matemáticos que escolhem não usar IA devem ter voz enquanto essas decisões ainda estão abertas. Ele fecha dizendo que pode estar errado sobre o futuro e que ainda está aprendendo o que significa ser matemático.

Minha posição é muito parecida com a dele, e quero dizê-la com clareza no último texto da série. **Também não vou deixar a matemática.** Não por nostalgia, que não é orientação, nem por esperança, que não é plano. Fico porque a pergunta de Hilbert tem duas metades, e a segunda continua sendo nossa. Uma máquina, com um matemático conduzindo, respondeu se a hipótese de Riemann é verdadeira. Quem vai responder por que ela é verdadeira, e ensinar isso a alguém, ainda são pessoas. Neste momento, ninguém no mundo sabe fazê-lo por inteiro. Esse é um trabalho enorme, e é o trabalho que sei fazer.

E fico também pela mesma razão que Ono: os alunos.

## Minha maior preocupação: a formação dos nossos alunos

Volto ao critério de Ono. O que o aluno compreendeu, originou, tornou possível. É fácil enunciar e difícil de pôr em prática numa disciplina de Cálculo com sessenta alunos que têm, no bolso, um sistema capaz de resolver todas as listas.

### O que dizem os números

A angústia já é mensurável. Uma pesquisa conduzida a partir do MIT com 268 matemáticos em início de carreira encontrou que quase 76% deles dizem que a IA está diminuindo a chance de continuarem na carreira acadêmica. Outra, da Martingale Foundation, encontrou que 89% dos doutorandos esperam que a IA enfraqueça a sua formação como matemáticos, contra 68% dos professores. Dartmouth anunciou que não vai admitir alunos de doutorado em matemática no próximo ano. O departamento de matemática da Johns Hopkins passou a dar peso positivo a um trabalho escrito apenas se houver evidência de que os autores o compreendem, qualquer que seja a importância dos resultados. E uma pesquisadora de Warwick formulou a pergunta que todos os orientadores estão fazendo: como formar gente se uma boa tese de doutorado pode sair de um *prompt*?

### O que propõem Gevertz e Marcus

No dia 8 de novembro, doze dias antes do anúncio de Alpöge, o blog de Terence Tao publicou um texto convidado de **Jana Gevertz** e **Steffen Marcus** com o título [*O que devemos ensinar aos nossos alunos (de graduação)?*](https://terrytao.wordpress.com/2026/11/08/what-should-we-teach-our-undergraduate-students/). É o texto mais útil que li sobre o assunto, justamente porque é sobre a graduação, que é onde a maior parte de nós trabalha.

O diagnóstico é que a IA ameaça a **luta produtiva**, o esforço de quem tenta, erra e tenta de novo, que é onde a compreensão se forma. O exemplo é de Cálculo: encontrar a substituição que simplifica uma integral ensina alguma coisa; ler uma solução em que a substituição já foi escolhida não ensina quase nada. Os autores rejeitam os dois extremos, proibir a IA e voltar ao papel e lápis ou abraçá-la sem crítica, e pedem que os departamentos ajam agora, porque currículos levam anos para mudar. Propõem sete perguntas para revisar um currículo, que resumo:

1. dar mais peso às habilidades de ordem superior: raciocínio conceitual e computacional, resolução de problemas, modelagem;
2. incluir nas disciplinas a avaliação crítica de respostas produzidas por IA;
3. considerar assistentes de prova como o Lean nas disciplinas avançadas e nas de demonstração;
4. reduzir o número de tópicos por disciplina, para abrir tempo para ler e interpretar o que as máquinas produzem;
5. reduzir o cálculo manual árduo, preservando a fluência nos procedimentos;
6. conversar com as engenharias, as ciências, a economia e a saúde sobre o que elas passaram a precisar;
7. criar disciplinas de comunicação matemática e estatística "humanizada".

Concordo com quase tudo. Nos comentários, um leitor fez uma ressalva que me parece importante: produzir um arquivo Lean que compila não deve contar como compreensão, porque um aluno pode tatear no escuro até o verificador aceitar. É exatamente a lição das brincadeiras. O Lean aceitaria as duas provas de que $\pi>3$, a que supõe a hipótese de Riemann e a que não supõe. Só quem entende percebe que a hipótese sobrava.

### O que eu faria aqui

Escrevo do Piauí, numa universidade pública, para colegas e alunos de licenciatura, bacharelado e pós-graduação. Nas palestras que dei neste semestre, em Picos, Sobral, Teresina e, hoje, no Fórum das Licenciaturas do IFMA, em Caxias, a pergunta da plateia foi sempre a mesma: *e agora, o que fazemos na sala de aula?* Não tenho uma resposta completa. Tenho algumas convicções, que deixo registradas.

**Proteger a luta produtiva.** As listas de exercícios para casa, do jeito que as conhecemos, deixaram de medir o que mediam. Isso não quer dizer abandoná-las; quer dizer mudar o lugar da avaliação. Provas presenciais, exames orais curtos, apresentações no quadro em que o aluno explica o que fez. Perguntar, como Ono, o que o aluno compreendeu.

**Ensinar a auditar hipóteses.** Pegue uma demonstração, de um livro, de um colega ou de uma máquina, e pergunte: qual hipótese foi usada onde? Alguma sobrou? O teorema continua valendo se eu enfraquecer esta? As duas brincadeiras deste texto dão um exercício perfeito para um curso de Análise Complexa: "dada a prova de que $\pi>3$ supondo RH, encontre uma prova que não suponha". Esse tipo de pergunta, que um verificador não faz, é o centro do que significa entender.

**Ensinar a ler o que as máquinas produzem.** A IA vai escrever cada vez mais demonstrações. Nossos alunos precisam saber lê-las com desconfiança: conferir um enunciado, testar um caso particular, procurar um contraexemplo, reconhecer uma afirmação sem sentido. Lembre-se de que foram leitores com ajuda de IA que acharam problemas no manuscrito humano de Masullo em oito horas, e de que foi um matemático humano, Radziwiłł, quem apontou as afirmações sem sentido na nota escrita com ajuda de IA. A leitura crítica vai nos dois sentidos.

**Formar quem digere.** No texto sobre o Projeto Bourgain, defendi que digerir matemática talvez seja a tarefa mais humana que nos resta. A prova de Alpöge é o maior exercício de digestão já posto diante de uma comunidade: 17 milhões de linhas à espera de alguém que as transforme em teoria. Os nossos programas de pós-graduação podem formar gente para isso. Um seminário que leia a exposição de Rubinstein, seção por seção, separando o que é provado do que é citado, já é pesquisa.

**Formar professores que ensinem a perguntar.** Na licenciatura, a pergunta é ainda mais urgente, porque o professor da escola básica vai receber alunos que já cresceram com essas ferramentas. O professor que a escola vai precisar não é o que sabe mais respostas que a máquina; é o que sabe fazer as perguntas que obrigam o aluno a pensar e que sabe reconhecer quando ele não pensou.

**Exigir transparência, a começar por nós.** O CNPq publicou em 18 de novembro a [Portaria nº 3.004](https://atlaspublico.com.br/regulacao/dou/portaria-cnpq-n-3-004-de-16-de-novembro-de-2026-931501), com diretrizes para o uso de IA na pesquisa que financia, entre elas a de declarar esse uso. É a mesma exigência do Projeto Bourgain e a mesma de Ono para o que se publica. Se pedimos isso aos pesquisadores, faz sentido pedir aos alunos, e, antes, a nós mesmos.

Nada disso é novo. Desde sempre um bom professor quer saber o que o aluno entendeu, e não apenas se ele chegou à resposta. O que mudou é que, até ontem, chegar à resposta era um indicador razoável de ter entendido. Hoje não é mais. Tao disse isso em outubro, na palestra *Math 2.0*: quando resolver fica barato, o indicador se descola do que ele media. A prova da hipótese de Riemann é o caso extremo dessa descolagem: o problema mais famoso da matemática foi resolvido, e quase ninguém entende a solução.

## Coda: se Hilbert acordasse hoje

Volto pela última vez ao velho Hilbert, que abriu e fechou tantos textos desta série. Suponha que ele acordasse hoje, quarta-feira, 2 de dezembro de 2026, e fizesse a pergunta.

*Sim, professor. Há doze dias, um matemático chamado Levent Alpöge, trabalhando com uma máquina chamada Claude, publicou uma demonstração. Ela não está escrita em alemão, nem em francês, nem em inglês: está escrita em 17 milhões de linhas de uma linguagem que o computador lê. Dezenas de pessoas a conferiram, com programas diferentes, e todas dizem que está certa. A hipótese vale até para as funções $L$ de Dirichlet. O prêmio do Instituto Clay ainda vai demorar pelo menos dois anos.*

Imagino o silêncio. E a segunda pergunta:

**E quem a compreende?**

*Ainda ninguém, professor, nem o próprio autor, que diz que vai tentar. Há um rascunho de explicação escrito por máquinas, a pedido de um matemático. Há uma versão mais curta, também escrita por máquina. Sabemos que o expoente $1/2$ vem do equilíbrio entre dois custos, que no meio do caminho aparecem as curvas elípticas com multiplicação complexa e uma ideia de Stepanov, e que Tchebychev estava no caminho certo em 1852. O resto, estamos aprendendo.*

Hilbert, imagino, se daria por satisfeito com a primeira resposta e não se conformaria com a segunda. O epitáfio dele em Göttingen diz *Wir müssen wissen, wir werden wissen*: precisamos saber, e saberemos. Ele não escreveu "precisamos verificar". A diferença entre as duas coisas é o assunto desta série inteira, e acho que agora ela ficou clara para todo mundo.

Escrevi estes textos ao longo de cinco meses, enquanto as coisas aconteciam, e cada um deles registra o que se sabia naquele dia. Alguns envelheceram em semanas. Em agosto escrevi que a hipótese de Riemann continuava aberta; em outubro, que ela estava mais perto; hoje, que ela foi provada. Deixo todos como estão, com as correções anotadas, porque o registro do caminho também é matemática.

A série termina aqui no site. Os textos vão agora para o livro *Reminiscências Matemáticas*, onde formarão a parte sobre a matemática e as máquinas. Fecho do jeito que Ken Ono fechou o ensaio dele, com a mesma honestidade: posso estar errado sobre o que vem por aí. Continuo aprendendo o que significa ser matemático. Mas sei o que significa ser professor: é ajudar alguém a compreender. Isso nenhuma máquina tornou desnecessário, e é por isso que eu fico.

## Referências e leituras

**A prova**

- Alpöge, L. [*Remark*](https://alpo.ge/remark.pdf). Nota de anúncio, 4 p., 20 nov. 2026. Formalização em Lean disponível no [site do autor](https://alpo.ge/).
- [`CocoSgt/riemann-hypothesis-lean`](https://github.com/CocoSgt/riemann-hypothesis-lean). Espelho público, sem modificações, do código de Alpöge; release de 20 nov. 2026. Arquivos `src/Main.lean` e `src/Statements.lean` (enunciados).
- Lean FRO e Mathlib Initiative. [*Lean verification of the Riemann Hypothesis*](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/). Declaração conjunta, 21 nov. 2026. Os quatro critérios de verificação.
- Claude Fable 5.2; Codex Astra 6.2; Gemini Carbon (a pedido de M. O. Rubinstein). [*The Alpöge–Claude proof of the Riemann hypothesis, explained for the Riemann zeta function*](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf). Rascunho, 21 nov. 2026. Parte I, §I.1 (a estatística $G$ e o critério de um lado só), §I.2–I.4 (Tchebychev e os números com expoentes suaves), §I.8 (por que o expoente é $1/2$), §I.9 (dicionário com a nota de Alpöge) e §I.12 (o que é provado e o que é citado).

**Cobertura e reações**

- *Transformation*. [**Quanta Magazine**](https://www.quantamagazine.org/updates/transformation/), cobertura contínua, nov. 2026 (cronologia, Sutherland e DeDeo, Masullo e Vakil, Radziwiłł, Johns Hopkins, Dartmouth).
- Conover, E.; Hulick, K. [*Math's holy grail, the Riemann hypothesis, appears solved with AI's help*](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai). **Science News**, 23 nov. 2026 (Ono, Kra, Marcus, AHM).
- [*The AI Riemann hypothesis proof is true, independent mathematicians confirm*](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/). **Scientific American**, nov. 2026.
- [*Anthropic mathematician claims Riemann proof he is still trying to understand*](https://maccus.fr/en/riemann-hypothesis-claude/). **MACCUS**, nov. 2026 (Tao, Radziwiłł, Buzzard, regras do Instituto Clay, versão de 76 mil linhas).
- [*'The sacred object in mathematics': the Riemann hypothesis, AI and a proof no human can read*](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276). **The Conversation**, nov. 2026.
- [*AI proved the Riemann hypothesis. Young mathematicians are asking whether to stay*](https://asiadaily.org/news/21464/). **Asia Daily**, nov. 2026 (pesquisas com jovens matemáticos e doutorandos).

**Ken Ono**

- Ono, K. [*Why I won't leave mathematics, despite AI solving centuries-old problems*](https://www.theguardian.com/commentisfree/2026/nov/22/why-i-wont-leave-mathematics-despite-ai-solving-centuries-old-problems). **The Guardian**, 22 nov. 2026. Versão longa, *Why I Am Still a Mathematician*, divulgada pelo autor nas redes em 23 nov. 2026.

**Formação**

- Gevertz, J.; Marcus, S. [*What should we teach our (undergraduate) students?*](https://terrytao.wordpress.com/2026/11/08/what-should-we-teach-our-undergraduate-students/). Texto convidado no blog *What's new*, de T. Tao, 8 nov. 2026.
- Tao, T. [*Math 2.0*](https://terrytao.wordpress.com/2026/10/10/math-2-0/), palestra pública em Caltech, 9 out. 2026.
- CNPq. [*Portaria nº 3.004, de 16 de novembro de 2026*](https://atlaspublico.com.br/regulacao/dou/portaria-cnpq-n-3-004-de-16-de-novembro-de-2026-931501). Diretrizes para o uso de IA na pesquisa apoiada pelo CNPq. DOU, 18 nov. 2026.

**As brincadeiras**

- Math1089. [*Proof that* $\pi>3$](https://www.facebook.com/share/p/14w9D6TXmWY/) e [*Proof that* $e>2.6$](https://www.facebook.com/share/p/1VaDTeKesn/). Publicações no Facebook, 28 nov. 2026.

**A matemática por trás**

- Riemann, B. *Über die Anzahl der Primzahlen unter einer gegebenen Grösse*. **Monatsberichte der Berliner Akademie**, nov. 1859.
- Davenport, H. *Multiplicative Number Theory*. 3. ed., revista por H. L. Montgomery. Graduate Texts in Mathematics, v. 74. Springer, 2000. Cap. 12 (a fatoração de Hadamard de $\xi$ e a constante $B$) e cap. 13 (a região livre de zeros de 1896).
- Hardy, G. H. *Sur les zéros de la fonction $\zeta(s)$ de Riemann*. **Comptes Rendus de l'Académie des Sciences**, v. 158, p. 1012–1014, 1914.
- Bach, E. *Explicit bounds for primality testing and related problems*. **Mathematics of Computation**, v. 55, n. 191, p. 355–380, 1990.
- von Koch, H. *Sur la distribution des nombres premiers*. **Acta Mathematica**, v. 24, p. 159–182, 1901.
- Tchebychev, P. L. *Mémoire sur les nombres premiers*. **Journal de Mathématiques Pures et Appliquées**, v. 17, p. 366–390, 1852.
- Stepanov, S. A. *On the number of points of a hyperelliptic curve over a finite prime field*. **Izvestiya Akademii Nauk SSSR, Seriya Matematicheskaya**, v. 33, p. 1171–1181, 1969.
- Bombieri, E. *Counting points on curves over finite fields (d'après S. A. Stepanov)*. **Séminaire Bourbaki**, exposé 430, 1973.

**Nesta série** (todos os textos estão na [Miscelânea](/miscelanea/))

- [Uma inteligência artificial encontrou um contraexemplo para uma conjectura de 87 anos?](/posts/conjectura-jacobiana-contraexemplo-ia/), 22 jul. 2026.
- [Um contraexemplo para a conjectura de Goemans sobre fluxos não-divisíveis](/posts/contraexemplo-conjectura-goemans-fluxos/), 23 jul. 2026.
- [O milagre desmontado: Terence Tao, um blog e a arte de não aceitar coincidências](/posts/tao-blog-milagre-desmontado/), 23 jul. 2026.
- [Da escassez à abundância: a matemática na era da IA](/posts/matematica-na-era-da-ia/), 25 jul. 2026.
- [A hipótese que Hilbert queria ver provada — e um avanço inesperado](/posts/hipotese-de-riemann-avanco-inesperado/), 11 ago. 2026.
- [Buracos negros: a geometria de uma escuridão](/posts/buracos-negros-a-geometria-de-uma-escuridao/), 4 set. 2026.
- [Navier–Stokes (I): anatomia de um problema do milênio](/posts/navier-stokes-i-anatomia-de-um-problema-do-milenio/), 14 set. 2026.
- [Navier–Stokes (II): a controvérsia, contada pelos documentos](/posts/navier-stokes-ii-a-controversia-contada-pelos-documentos/), 15 set. 2026.
- [Navier–Stokes (III): o que significa ser matemático na era da IA](/posts/navier-stokes-iii-o-que-significa-ser-matematico-na-era-da-ia/), 16 set. 2026.
- [Dia 6 de outubro de 2026: o dia que mudou a matemática para sempre](/posts/dia-6-de-outubro-de-2026-o-dia-que-mudou-a-matematica/), 15 out. 2026.
- [O Projeto Bourgain: digerir matemática na era das máquinas](/posts/o-projeto-bourgain-digerir-matematica-na-era-das-maquinas/), 10 nov. 2026.
