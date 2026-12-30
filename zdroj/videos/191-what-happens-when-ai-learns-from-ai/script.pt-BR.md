<!-- S01 -->
Este parágrafo é sobre torres de igreja.
Quem as construiu na Inglaterra medieval,
e como.

<!-- S02 -->
Pesquisadores deram um texto como este
a um pequeno modelo de IA
e pediram que ele continuasse escrevendo.

<!-- S03 -->
Depois treinaram um modelo novo
com o que o primeiro tinha escrito.
Depois outro,
com o que o segundo escreveu.

<!-- S04 -->
Nove gerações depois,
diante do mesmo parágrafo,
o modelo escreveu isto.

<!-- S05 -->
Lebres-de-cauda-preta.
Lebres-de-cauda-branca.
Lebres-de-cauda-azul.
Lebres-de-cauda-vermelha.
Lebres-de-cauda-ama...
e aí o trecho termina, no meio da palavra.

<!-- S06 -->
Verdade seja dita, o primeiro modelo
também não era grande coisa.
Ele é minúsculo,
e se enganava sobre as igrejas
desde o começo.

<!-- S07 -->
Mas os erros não são a questão.
A questão é a deriva.
Cada geração aprendeu
com a anterior,
e a cada vez,
alguma coisa se perdia.

<!-- S08 -->
Então por que um modelo esquece
o que já soube um dia?
E o que ele esquece primeiro?

<!-- S09 -->
Ele não enlouquece da noite para o dia.
Primeiro, ele esquece sem alarde
as coisas raras.

<!-- S10 -->
Os estatísticos chamam as coisas raras
nas extremidades de uma distribuição
de “caudas”.
Com todas essas lebres,
é uma coincidência.
Mas das boas.

<!-- S11 -->
Para ver com que rapidez isso acontece,
fizemos uma simulação simples
do mesmo mecanismo.
Não é o experimento do artigo.
É só a ideia por trás dele.

<!-- S12 -->
Pegue 10.000 palavras.
Algumas são comuns,
a maioria é rara.
Escreva um texto de 100.000 palavras,
usando cada palavra com a mesma frequência
com que ela aparece de verdade.

<!-- S13 -->
Depois monte uma nova lista de palavras
só a partir desse texto,
e escreva o próximo texto com ela.

<!-- S14 -->
Depois de uma única geração,
14% do vocabulário
tinha sumido.
Todas as palavras que desapareceram
eram raras.

<!-- S15 -->
E sabe por que ninguém perceberia?
Num texto comum, as palavras perdidas
somam só cerca de 2%
de todas as palavras usadas.

<!-- S16 -->
Nesta simulação,
quando uma palavra sai dos dados,
ela não pode mais ser passada adiante.
A geração seguinte nunca a vê,
então nunca a aprende.

<!-- S17 -->
Esse é o problema todo
numa frase só.
Um modelo só vê uma amostra,
e uma amostra nunca mostra o quadro completo.

<!-- S18 -->
Este é o jeito mais claro de ver isso.
A forma mais famosa da estatística,
a curva em sino.
A maioria dos valores fica no meio,
e cada vez menos em direção às extremidades.

<!-- S19 -->
Sorteie 100 pontos dela.
Calcule a curva que esses pontos sugerem.
Sorteie 100 pontos novos
dessa curva.
E de novo.

<!-- S20 -->
Toda vez,
a nova curva sai
um pouco larga demais,
ou um pouco estreita demais.
Puro acaso.
Era para tudo se equilibrar.

<!-- S21 -->
Não se equilibra.
Depois de 50 gerações,
numa rodada típica,
os valores longe do meio
tinham ficado mais de 20 vezes mais raros
do que no começo.

<!-- S22 -->
Depois de 100 gerações,
a variância da curva
tinha caído para pouco mais de um terço
do valor inicial.

<!-- S23 -->
Agora vem a parte estranha.

<!-- S24 -->
Rodamos a coisa toda
10.000 vezes.
E se você tirar a média da variância
de todas essas rodadas,
ela fica exatamente onde começou.

<!-- S25 -->
Isso não é uma peculiaridade da nossa simulação.
Nesse tipo de amostragem repetida,
é matematicamente garantido.
E mesmo assim, em quase todas as rodadas
a curva está colapsando.

<!-- S26 -->
Rodada após rodada,
as curvas ficam mais estreitas.
E cada uma vai parar em outro lugar.
Uma acaba aqui.
Outra, ali.

<!-- S27 -->
A média se mantém estável
porque em um punhado de rodadas
as curvas se alargam enormemente
e compensam
todas as que estão encolhendo.

<!-- S28 -->
Depois de 1.000 gerações,
em 96 de cada 100 rodadas
a variância tinha caído para menos de um décimo
do valor inicial.

<!-- S29 -->
Para esse modelo simples,
pesquisadores provaram
como ele termina.
Com probabilidade um,
a variância vai a zero.
Em cada rodada, sobra um único pico estreito.
Só que um pico diferente a cada vez.

<!-- S30 -->
Então a média não está mentindo, exatamente.
Ela descreve um mundo
em que nenhuma rodada vai parar.

<!-- S31 -->
E é por isso que é tão difícil perceber.
Cada geração parece
quase exatamente igual à anterior.
Cada passo é minúsculo,
e poderia ir para um lado ou para o outro.

<!-- S32 -->
Mas os passos não se anulam.
Eles se somam.
E as extremidades somem primeiro.

<!-- S33 -->
Então esse é o mecanismo.
A pergunta de verdade é
se esse ciclo está mesmo acontecendo.

<!-- S34 -->
Empresas de IA treinam seus modelos
com enormes cópias da web.
E a web está se enchendo
de texto escrito por IA.

<!-- S35 -->
Uma análise examinou 55.000
artigos em inglês
de um desses arquivos públicos da web.
Em 2025, cerca de metade dos artigos novos
era escrita principalmente por IA.

<!-- S36 -->
Mas isso parou de subir.
Há cerca de um ano,
fica rondando a metade.
E detectores de IA às vezes marcam
também textos escritos por pessoas,
então encare o número exato com cautela.

<!-- S37 -->
Talvez você tenha ouvido um número maior.
Até 90% de tudo o que está na internet
poderia ser gerado por IA até 2026.

<!-- S38 -->
Ele veio de um relatório de 2022
da Europol, a agência policial da UE.
A fonte do número era uma nota de rodapé
que apontava para um livro.

<!-- S39 -->
Numa versão revisada de 2024,
a frase sumiu.
O relatório só diz
que o capítulo foi atualizado.
E já estamos em 2026.

<!-- S40 -->
Tem mais uma coisa que vale saber.
Não encontramos nenhum caso documentado
de um modelo comercial de IA
que tenha piorado por causa de texto de IA
na web.

<!-- S41 -->
E o experimento do começo
deste vídeo era pequeno.
Um modelo minúsculo, retreinado nove vezes.
O colapso completo num único pico
foi demonstrado em modelos matemáticos mais simples.

<!-- S42 -->
Então o colapso de modelos existe mesmo
como mecanismo.
Se ele está acontecendo
com a IA que você usa hoje
ainda é uma questão em aberto.

<!-- S43 -->
Então a regra óbvia seria:
manter texto escrito por IA fora do treinamento.
Só que algumas empresas de IA
fazem exatamente o contrário.

<!-- S44 -->
Em dezembro de 2024,
a Microsoft lançou um modelo chamado Phi-4.
40% do texto
com que ele foi treinado
tinham sido escritos por outros modelos de IA.

<!-- S45 -->
De propósito.
E funcionou.
Nos testes da Microsoft, repassar mais vezes
o texto escrito por IA
deu resultados melhores do que acrescentar texto novo
da web.

<!-- S46 -->
Então a IA pode aprender com a IA.
O problema não é esse.

<!-- S47 -->
Isso não quer dizer que 40%
seja um número seguro para todo mundo.
Funcionou por causa do modo
como aquele texto foi feito.

<!-- S48 -->
Ele foi escrito por um modelo mais forte
do que o que estava sendo treinado.
Foi filtrado e verificado.
Partiu de textos escritos por pessoas.
E os dados feitos por pessoas
ficaram no treinamento o tempo todo.

<!-- S49 -->
Compare isso com o ciclo
do artigo da Nature.
Lá, cada geração aprendia
com a anterior.
Nada era verificado,
e na versão mais radical,
o original era jogado fora.

<!-- S50 -->
E essa última parte
acaba sendo a que mais importa.

<!-- S51 -->
Em 2024, outra equipe
repetiu o ciclo com uma única mudança.
Em vez de substituir os dados antigos
pelos novos,
a equipe guardou tudo
e continuou acrescentando dados.

<!-- S52 -->
Quando os dados eram substituídos,
os erros continuavam crescendo,
geração após geração.
Quando os dados se acumulavam,
os erros se estabilizavam.
Pelas contas deles,
o erro não podia nem dobrar.

<!-- S53 -->
Nossa pequena simulação dá o mesmo resultado.
Basta manter só 10 valores novos
em cada 100,
e a curva ainda não colapsou
depois de 1.000 gerações.

<!-- S54 -->
Que proporção de dados escritos por IA é segura
ainda é motivo de discussão.
Alguns pesquisadores dizem que pode ser a maior parte,
se os dados forem filtrados.
Um artigo teórico argumenta
que, em alguns cenários,
mesmo 1% já pode prejudicar.

<!-- S55 -->
Mas numa coisa eles concordam.
Jogue fora os dados humanos originais
e as extremidades desaparecem.

<!-- S56 -->
E as extremidades não são só números.
Os autores do artigo da Nature destacam
que os eventos raros muitas vezes são justamente os que
importam para grupos marginalizados.

<!-- S57 -->
O texto escrito por IA não vai sumir
sozinho.
Se os textos de pessoas vão durar,
alguém precisa guardá-los
e registrar de onde eles vieram.

<!-- S58 -->
Então, se a IA pode aprender
com as próprias criações,
como garantir
que ela não acabe esquecendo
o mundo que a criou?

<!-- S59 -->
Então aqui vai uma pergunta para você.
Dados gerados por IA
deveriam algum dia substituir dados feitos por humanos
no treinamento?
E, se sim, onde você colocaria o limite?
Me conta nos comentários.
