<!-- S01 -->
Em novembro de 2026,
a Microsoft tinha uma boa notícia
para quem usa o Windows 11.
O Explorador de Arquivos, segundo ela,
tinha ficado bem mais rápido.

<!-- S02 -->
A empresa finalmente tinha descoberto
por que ele vivia travando,
engasgando e mostrando
indicadores de carregamento sem fim.

<!-- S03 -->
E a correção?
Boa parte do trabalho que pode precisar
da rede ou do disco
foi tirada da thread
que roda a interface do usuário.

<!-- S04 -->
Peraí.
Eles estavam rodando isso
na thread da interface?

<!-- S05 -->
Pelo visto, sim.
Verificar se um arquivo estava disponível
no OneDrive podia segurar
justamente a thread que desenha a janela
e responde aos seus cliques.

<!-- S06 -->
Para a maioria dos programadores que criam
aplicativos gráficos,
essa é uma das primeiras regras
que eles aprendem.

<!-- S07 -->
Então como uma das maiores
empresas de software do mundo
acaba corrigindo isso em 2026,
em um dos seus programas mais usados?
E por que a correção não é tão simples quanto
"é só usar outra thread"?

<!-- S08 -->
Vamos começar pelo básico.
A maioria dos aplicativos gráficos
tem uma thread principal
para a interface do usuário.

<!-- S09 -->
Ela cuida dos cliques do mouse,
do teclado e dos eventos da janela,
e mantém atualizado
o que você vê na tela.

<!-- S10 -->
Você clica numa pasta.
O aplicativo precisa perceber o clique,
abrir a pasta, mostrar o conteúdo
e ficar pronto para o que você fizer depois.

<!-- S11 -->
Tudo isso passa pela thread da interface.
E uma thread só consegue fazer
uma coisa de cada vez.

<!-- S12 -->
Se ela começa a esperar algo lento,
não consegue responder ao seu mouse
enquanto espera.
A janela continua lá,
mas para de reagir.

<!-- S13 -->
Você clica.

<!-- S13b -->
Nada acontece.

<!-- S13c -->
Você clica de novo.

<!-- S13d -->
Ainda nada.

<!-- S14 -->
Depois de uns cinco segundos,
o Windows decide
que a janela não está respondendo,
e diz isso na barra de título.

<!-- S15 -->
Seu processador pode estar quase ocioso.
Seu SSD pode estar perfeitamente bem.
Não importa.
A única thread que fala com você
está ocupada esperando.

<!-- S16 -->
Por isso uma das primeiras regras
para construir uma interface gráfica é:
nunca deixe a thread da interface esperando
por algo que possa ser lento.

<!-- S17 -->
Um disco lento. Uma unidade de rede.
Um servidor remoto. Um cálculo pesado.
Esse trabalho tem que ficar em outro lugar,
numa thread em segundo plano,
ou numa chamada assíncrona.

<!-- S18 -->
Se você começou com C++ Builder,
Qt ou um app de Android,
deu de cara com essa regra logo cedo.

<!-- S19 -->
O Android até fica de olho nisso.
Se a thread principal de um app não responde
aos comandos por uns cinco segundos,
o sistema oferece a opção de fechar o app.

<!-- S20 -->
Porque o usuário não quer saber
o quanto aquele trabalho é importante.
Se um clique não faz nada,
o aplicativo parece quebrado.

<!-- S21 -->
Então por que não simplesmente passar
todo o trabalho demorado para outra thread
e pronto?

<!-- S22 -->
Porque a thread em segundo plano
consegue encontrar a resposta,
mas não pode simplesmente mexer na janela
e alterá-la.
Ela tem que devolver o resultado
para a thread da interface.

<!-- S23 -->
E quando a resposta chega,
pode ser que ela nem seja mais necessária.
Você pode já estar
em outra pasta.
O programa precisa perceber isso
e jogar fora a resposta antiga.

<!-- S24 -->
Enquanto isso, a interface
tem que mostrar alguma coisa.
Um espaço reservado. Um ícone girando.
Um item de menu dizendo "carregando".

<!-- S25 -->
Passar o trabalho para outra thread
é a parte fácil.
A parte difícil é pensar
no que fazer no momento
em que você ainda não sabe a resposta.

<!-- S26 -->
Guarde isso,
porque foi exatamente aí
que o Explorador de Arquivos se complicou.

<!-- S27 -->
A explicação veio de Ian LeGrow,
vice-presidente corporativo da Microsoft
responsável pelo núcleo do Windows,
respondendo a perguntas no Microsoft Ignite.

<!-- S28 -->
Um exemplo era uma pergunta
que o Explorador vivia fazendo.
Nas palavras de LeGrow:
"Ah, esse arquivo do OneDrive
está disponível ou não?
Vou verificar isso pela rede."

<!-- S29 -->
Pense no que isso significa.
Você abre uma pasta.
Alguns dos arquivos nela
podem existir só na nuvem.

<!-- S30 -->
Descobrir isso pode exigir acesso à rede.
E se essa verificação roda na thread da interface,
a janela inteira espera a resposta.

<!-- S31 -->
LeGrow também mencionou verificações de disco
e outras operações
que podem precisar acessar
o armazenamento ou a rede.

<!-- S32 -->
A mesma coisa acontecia
no menu de contexto.
Alguns itens
mostravam "carregando, carregando,
carregando, carregando",
porque estavam buscando coisas
na rede.

<!-- S33 -->
Como descreveu
o site de tecnologia Windows Latest,
o menu crescia
e se deslocava sob o cursor
conforme esses itens iam carregando,
e as pessoas clicavam no item errado.

<!-- S34 -->
É aquela parte difícil de antes.
O menu apareceu
antes de saber o que tinha nele,
e depois se rearrumou
bem debaixo do seu cursor.

<!-- S35 -->
Não é só lento.
É desagradável de usar.

<!-- S36 -->
LeGrow descreveu a correção
como uma faxina geral.
Muitas das coisas que podem precisar
da rede ou de uma verificação de disco
foram passadas para threads separadas.

<!-- S37 -->
A Microsoft diz que isso eliminou
cerca de 80%
das coisas que causavam travamentos no Explorador.

<!-- S38 -->
Repare no que esse número significa.
Não significa que o Explorador
ficou 80% mais rápido.
Significa que 80%
das causas de travamento
sumiram.

<!-- S39 -->
Então alguns travamentos continuam.
E até agora, ninguém fora da Microsoft
mediu
o quanto isso ajuda de verdade.

<!-- S40 -->
Mesmo assim, olhe o que é a correção.
Não é um novo motor de renderização.
Não é um novo sistema de arquivos.
É tirar o trabalho demorado da thread
que mantém a janela viva.

<!-- S41 -->
Então como esse trabalho
foi parar lá, para começo de conversa?
Não precisamos adivinhar.
LeGrow disse diretamente:

<!-- S42 -->
"O que aconteceu com o tempo
foi que coisas foram adicionadas à thread da interface
que não deveriam estar lá."

<!-- S43 -->
Com o tempo.
Ninguém parou e decidiu
fazer a interface
esperar pela rede.

<!-- S43b -->
Uma empresa com tanto dinheiro
e experiência
não simplesmente esqueceu uma regra
que iniciantes aprendem logo cedo.
Ela foi se afastando dessa regra,
um pequeno acréscimo de cada vez.

<!-- S44 -->
O Explorador de Arquivos tem décadas de história.
Não é só uma janela
mostrando os arquivos do seu SSD.

<!-- S45 -->
Ele lida com locais de rede,
armazenamento em nuvem, pré-visualizações,
detalhes de arquivos e menus de contexto,
e muitas outras partes do Windows.

<!-- S46 -->
Cada uma delas foi adicionada
por alguém, em algum momento,
e cada acréscimo
provavelmente parecia inofensivo por si só.

<!-- S47 -->
Alguém pega um atalho.
Uma dependência vira permanente.
Um componente que começou simples
acaba sendo responsável
por dez coisas que não têm nada a ver.

<!-- S48 -->
Um componente chama outro.
Esse, por sua vez, consulta outro.
E em algum ponto mais adiante na cadeia,
uma chamada de aparência inocente
espera pela rede.

<!-- S49 -->
Tudo ainda funciona
na maior parte do tempo,
então ninguém quer correr o risco
de mexer nisso.

<!-- S50 -->
E as pessoas perceberam, sim.
Em 2021, antes mesmo do lançamento do Windows 11,
um testador nos fóruns da própria Microsoft
disse que as pastas do OneDrive no Explorador
demoravam uma eternidade para abrir,
e às vezes travavam.

<!-- S51 -->
A Microsoft até tentou
fazer o Explorador parecer mais rápido.
Em 2025, começou a testar
o carregamento do Explorador em segundo plano,
antes mesmo de você abri-lo.
E em junho de 2026,
uma atualização acelerou a abertura dele.

<!-- S52 -->
Isso faz a janela aparecer mais cedo.
Mas não ajuda
quando você clica com o botão direito num arquivo
e um item do menu sai procurando
alguma coisa na rede.

<!-- S53 -->
Existe uma diferença
entre fazer um aplicativo
parecer mais rápido
e eliminar a causa
de ele viver travando.

<!-- S54 -->
E é aqui que a coisa fica
mais interessante do que as threads.
Não há nada de errado
em o Explorador de Arquivos conhecer o OneDrive.

<!-- S55 -->
Mostrar um pequeno ícone de nuvem
ao lado de um arquivo é integração.
É o que você esperaria
de um gerenciador de arquivos moderno.

<!-- S56 -->
O problema começa
quando o Explorador só consegue
responder a você
se o OneDrive responder.
Isso já não é integração.
Isso é dependência.

<!-- S57 -->
Um gerenciador de arquivos pode trabalhar
com um serviço de nuvem.
Ele não deveria precisar desse serviço
só para abrir uma pasta
ou mostrar um menu.

<!-- S58 -->
Pergunte à nuvem, claro.
Mas não espere por ela.
Mostre o que você já sabe,
e complete o resto
quando a resposta chegar.

<!-- S59 -->
Se a rede estiver lenta,
o ícone de nuvem pode aparecer
um instante depois.
A janela, não.

<!-- S60 -->
Então o problema de verdade
não era a Microsoft
não saber como deixar
o Explorador de Arquivos rápido.

<!-- S61 -->
Ela faz o Windows,
as ferramentas que as pessoas usam
para criar aplicativos para Windows,
e a documentação
que diz a elas
para não bloquear a thread da interface.

<!-- S62 -->
O problema era que
uma regra básica de engenharia
não foi aplicada com consistência
conforme o software evoluía.

<!-- S63 -->
Uma interface que responde rápido
não deveria ser algo que você anuncia
como uma melhoria de desempenho.
Deveria ser um requisito
que todo recurso novo tem que cumprir.

<!-- S64 -->
Às vezes o melhor aprimoramento
não é mais um recurso.
Não é mais um assistente,
mais um painel de recomendações
ou mais um menu redesenhado.

<!-- S65 -->
Às vezes é simplesmente garantir
que, quando alguém clica numa pasta,
o aplicativo não passe
os próximos três segundos
esperando pela rede.

<!-- S66 -->
A Microsoft diz
que agora já fez boa parte disso no Explorador.
Se isso se confirmar, é uma boa notícia.
Vamos ver qual vai ser a sensação
quando chegar a todo mundo.

<!-- S67 -->
Mas a lição vai além
de um único gerenciador de arquivos.
Um software não continua bom
só porque cada recurso funciona.
Ele continua bom quando as regras
valem para o centésimo recurso
tanto quanto para o primeiro.

<!-- S68 -->
Então aqui vai uma pergunta para você.
Que programa no seu computador
ainda trava mesmo quando não deveria,
e o que você acha
que ele está esperando?
Conta pra mim nos comentários.
