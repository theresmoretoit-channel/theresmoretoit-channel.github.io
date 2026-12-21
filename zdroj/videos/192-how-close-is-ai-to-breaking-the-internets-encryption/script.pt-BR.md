<!-- S01 -->
Em novembro de 2026, um boato se espalhou pela internet.
Um dos grandes laboratórios de IA, segundo o boato,
tinha quebrado o RSA em silêncio,
uma das fechaduras mais antigas
que a internet ainda usa.

<!-- S02 -->
Elon Musk respondeu:
“Ouvi isso de algumas pessoas.”
Um cientista da computação conhecido escreveu
que estava “praticamente certo”
de que os laboratórios tinham nas mãos
descobertas bombásticas para a criptografia.

<!-- S03 -->
Então, em 2 de dezembro,
a Casa Branca, a NSA e a CISA
divulgaram uma declaração conjunta.
Empresas americanas de IA, dizia o texto,
tinham revelado descobertas
que afetam parte da criptografia
usada atualmente.

<!-- S04 -->
Que criptografia?
Não disseram.

<!-- S05 -->
Então, quão perto a IA está
de quebrar a criptografia da internet?
Vamos começar pela parte
que dá para medir de verdade.

<!-- S06 -->
Em setembro de 2026,
caiu um recorde público.
Um pesquisador usando o Claude,
o modelo de IA da Anthropic,
nos computadores da Anthropic,
fatorou o maior número RSA
já fatorado publicamente.

<!-- S08 -->
Para entender o que esse recorde significa,
precisamos ver o que o RSA é de fato.

<!-- S09 -->
Pegue dois números primos
e multiplique um pelo outro.
Isso é fácil.
Um celular faz isso com números enormes
em uma fração de segundo.

<!-- S10 -->
Agora faça ao contrário.
Aqui está o produto.
Encontre os dois primos.

<!-- S11 -->
Para 15, é 3 vezes 5.
Para um número com 617 dígitos,
ninguém conhece um jeito rápido de fazer isso.

<!-- S11b -->
Por que precisam ser primos?
Um primo não pode ser decomposto
em números menores multiplicados entre si.
Então o produto de dois primos grandes
só pode ser decomposto de um jeito:
nesses mesmos dois primos.
Não existe nenhum fator pequeno para achar primeiro.

<!-- S11c -->
E você não pode simplesmente testar todos.
A quantidade de primos desse tamanho
é mais ou menos um 1 seguido de 305 zeros.
Isso é muito mais do que o número de átomos
no universo inteiro.

<!-- S12 -->
Esse é todo o truque.
O número grande é público.
Os dois primos continuam secretos.
Quem os conhece pode assinar em seu nome
e ler o que foi enviado para você.

<!-- S13 -->
Um número de 617 dígitos como esse
se chama RSA-2048.
Chaves desse tamanho ainda são usadas no dia a dia,
por exemplo, em muitos dos certificados
que os sites usam para provar quem são.

<!-- S14 -->
Então o jeito mais direto de quebrar o RSA
é decompor esse número público
nos seus dois fatores primos.
É disso que tratam os recordes.

<!-- S15 -->
As pessoas tentam isso
há quase cinquenta anos.
E existe um placar que vai sendo atualizado:
uma lista de números publicados como desafio,
cada um maior que o anterior.

<!-- S16 -->
Em fevereiro de 2020,
uma equipe de seis pesquisadores
fatorou um número de 829 bits.
Um único núcleo de processador
levaria 2.700 anos para fazer isso,
mas o trabalho foi dividido
entre muitas máquinas.

<!-- S17 -->
Depois, nada.
Por seis anos,
esse recorde se manteve.

<!-- S18 -->
Em 3 de setembro de 2026,
ele caiu.
Eric Lu,
trabalhando com um agente de IA chamado Devin,
fatorou um número de 862 bits.

<!-- S19 -->
Dezesseis dias depois,
caiu de novo.
Steve Weis, trabalhando com o Claude,
fatorou um de 896 bits.

<!-- S20 -->
Seis anos de nada,
depois dois recordes em dezesseis dias,
os dois com IA.

<!-- S21 -->
Se você olhar só para isso,
parece óbvio para onde isso está indo.

<!-- S22 -->
Mas veja o que a IA realmente fez.

<!-- S23 -->
Os dois recordes foram batidos com o mesmo método:
o crivo geral do corpo de números.
É o melhor jeito que se conhece
de fatorar um número grande,
e é assim desde os anos 1990.

<!-- S24 -->
Nenhuma das IAs encontrou um método novo.
Lu escreveu que não houve
praticamente nenhum avanço algorítmico.
Weis escreveu que o trabalho não
melhorou de forma significativa o método em si.

<!-- S25 -->
O que a IA fez foi engenharia.
Ela reescreveu o software
para rodar em chips gráficos
em vez de processadores comuns.

<!-- S26 -->
Depois rodou o trabalho
nas brechas entre outras tarefas,
em máquinas que, de outra forma,
estariam paradas.

<!-- S27 -->
Weis usou até 2.048 chips,
por cerca de dez dias.
O processamento do Lu teria custado
uns 400 mil dólares a preços de mercado.

<!-- S28 -->
Isso é progresso de verdade.
Nos dois casos, um pesquisador e uma IA
adaptaram um software especializado
para um hardware novo
e quebraram um recorde de seis anos.

<!-- S29 -->
Mas é o mesmo método antigo,
rodando mais rápido.
E rodar mais rápido acaba batendo num muro.

<!-- S30 -->
Cada bit a mais
não acrescenta uma quantidade fixa de trabalho.
O trabalho cresce muito mais rápido
do que o número.

<!-- S31 -->
Passar de 896 bits para 1024
deixa a tarefa umas 30 vezes mais difícil.
Lu estimou que fatorar
um número de 1024 bits hoje
custaria cerca de 30 milhões de dólares.

<!-- S32 -->
E passar de 1024 para 2048,
o tamanho que de fato protege a web,
deixa tudo mais ou menos
um bilhão de vezes mais difícil ainda.

<!-- S33 -->
Um bilhão vezes 30 milhões de dólares.
Isso dá centenas de vezes
a economia mundial inteira.

<!-- S34 -->
Os dois pesquisadores disseram isso com todas as letras.
Os recordes deles não colocam em risco
as chaves-padrão de 2048 bits de hoje.

<!-- S35 -->
Então, por essa medida,
a IA não está nem perto.

<!-- S36 -->
Mas há dois poréns.

<!-- S37 -->
O primeiro são as chaves antigas.
Weis escreveu que o trabalho dele mostra
que chaves de 1024 bits agora estão ao alcance
de muitas organizações
que têm tantos chips gráficos
quanto um data center inteiro.

<!-- S38 -->
Essas chaves foram aposentadas há anos.
Mas, mesmo aposentadas, elas não sumiram.
Alguns aparelhos e sistemas antigos
ainda usam essas chaves,
e nem sempre dá para atualizá-los.

<!-- S38b -->
Se você também ainda usa uma chave de 1024 bits,
por exemplo, uma chave SSH antiga para fazer login,
agora é uma boa hora para trocá-la.

<!-- S39 -->
Em novembro de 2026,
o Google DeepMind relatou
que agentes de IA tinham encontrado novas formas
de atacar justamente essas chaves.

<!-- S40 -->
Uma atacava o jeito como o RSA assina,
sem nem precisar fatorar o número.
No papel, deixava a falsificação de uma assinatura
cerca de 1.600 vezes mais barata,
em uma situação específica.
Rodando de verdade, num teste conhecido,
deixou o trabalho
cerca de três vezes e meia menor.

<!-- S41 -->
A outra atacava, sim, os números.
Se você já está fatorando
muitas chaves desse tamanho,
fatorar cada chave a mais sairia
umas 30 vezes mais barato.
De novo, só no papel.

<!-- S42 -->
Nenhuma das duas afeta chaves de 2048 bits.
Mas repare no que mudou.
Desta vez, a IA não só
fez um método antigo rodar mais rápido.
Ela encontrou um caminho matemático melhor.
Pelo menos no papel.

<!-- S43 -->
E esse é o segundo porém.

<!-- S44 -->
Tudo o que medimos até agora
supõe que o método continua o mesmo.
Só o hardware melhora.

<!-- S45 -->
Ninguém nunca provou
que fatorar números grandes é difícil.
Só sabemos que ninguém
encontrou um jeito rápido ainda.

<!-- S46 -->
E já fomos surpreendidos antes.

<!-- S47 -->
Em 1977, os três inventores do RSA
lançaram um desafio na Scientific American:
uma mensagem trancada com um número
de 129 dígitos.

<!-- S48 -->
Um deles, Ron Rivest,
estimou que fatorar
um número mais ou menos desse tamanho levaria
40 quatrilhões de anos.

<!-- S49 -->
Dezessete anos depois,
estava feito.

<!-- S50 -->
Em 1994,
cerca de 600 voluntários trabalharam juntos.
O cálculo em si levou oito meses.
A mensagem escondida dizia:
“As palavras mágicas são squeamish ossifrage.”

<!-- S51 -->
Os computadores tinham ficado mais rápidos, sim.
Mas, principalmente, o método tinha mudado.
A estimativa não errou por alguns bits.
Ela errou
porque alguém teve uma ideia melhor.

<!-- S52 -->
Então “quão perto”
não dá para medir de verdade em bits.
Um método melhor
não está nem um bit mais perto nem um bit mais longe.
Ou ele existe,
ou não existe.

<!-- S53 -->
E é aqui que o boato volta.

<!-- S54 -->
O cientista que disse
“praticamente certo”
acrescentou depois que aquilo de que tinha certeza
ficava bem longe de ser um jeito rápido
de fatorar números grandes.
Um boato, escreveu ele,
é um boato é um boato.

<!-- S55 -->
Mas, em 5 de dezembro,
a Anthropic e a OpenAI
divulgaram uma declaração conjunta.

<!-- S56 -->
Pesquisadores das duas empresas,
trabalhando separadamente,
tinham encontrado fraquezas
“em parte da criptografia
que protege a internet”
enquanto testavam modelos
que ainda não são públicos.

<!-- S56b -->
Eles tinham informado
o governo dos EUA.
Essas eram as descobertas
por trás da declaração de 2 de dezembro.

<!-- S57 -->
As fraquezas, escreveram,
“estão na matemática subjacente
e sempre existiram”.

<!-- S58 -->
Disseram que as descobertas
não são uma ameaça imediata ao público
e que não afetam
os novos padrões pós-quânticos,
que “se baseiam em princípios matemáticos diferentes,
que não compartilham as mesmas fraquezas”.

<!-- S58b -->
Eles não disseram
qual criptografia foi afetada.
E não vão divulgar como fizeram isso.

<!-- S59 -->
Disseram mais uma coisa.
As duas empresas estão antecipando
a migração dos próprios sistemas
para a criptografia pós-quântica,
feita para resistir aos futuros computadores quânticos.
Em vez de daqui a vários anos,
a migração deve ocorrer no primeiro semestre de 2027.

<!-- S59b -->
E onde entram os computadores quânticos?
Em 1994, um matemático chamado Peter Shor
encontrou um jeito rápido de fatorar números grandes.
Mas o método precisa de um computador quântico grande,
e ninguém construiu um grande o bastante ainda.

<!-- S59c -->
Criptografia pós-quântica quer dizer fechaduras novas,
construídas sobre outra matemática,
que nenhum método conhecido consegue arrombar rápido,
em nenhum tipo de computador.

<!-- S60 -->
Nada disso diz que o RSA foi quebrado.
Só nos diz o que as duas empresas
estão fazendo com os próprios sistemas.

<!-- S63 -->
Então, quão perto a IA está
de quebrar a criptografia da internet?

<!-- S64 -->
Na força bruta,
a uma distância impossível de vencer.
Com uma ideia nova,
ninguém fora dos laboratórios sabe.

<!-- S65 -->
Então a pergunta de verdade não é
quão difícil é arrombar a fechadura hoje.
É quão rápido conseguimos trocar as fechaduras
quando alguém tiver a ideia.

<!-- S66 -->
Então aqui vai uma pergunta para você.
Se um laboratório encontrasse um jeito
de quebrar a criptografia que todo mundo usa,
ele deveria publicar o método
ou mantê-lo em segredo?
Me conta nos comentários.
