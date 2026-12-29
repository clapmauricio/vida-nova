# Vida Nova

Vida Nova é um simulador de vida acessível para Windows, feito para
jogar com leitor de tela. Você cria um personagem, mora numa casa,
trabalha, faz amigos e cuida da rotina numa cidade com cinco bairros,
escola em três turnos, universidade e floresta para explorar. O jogo
fala português, inglês, espanhol, francês, alemão e italiano, com
manual na pasta docs em cada idioma.

Na primeira abertura, o jogo fala só o nome do idioma sugerido pelo
computador e espera a escolha com as setas e Enter. Depois da
escolha, ele verifica o áudio, fala o resultado e abre o menu
principal. Um bip discreto e constante marca a passagem
centralizada à frente ou atrás, como a entrada de um banheiro. O item
Aprender os sons, no menu principal, lista os sons do jogo por
categoria: as setas tocam cada som, Enter repete e Espaço repete a
cada segundo. O calendário segue o ano real, com ano bissexto e
feriados nacionais, e os horários de fim de semana e feriado valem
para escola, universidade, banco, biblioteca e cantinas. Nas ruas,
carros, bicicletas e pessoas atravessam os bairros durante o dia, com
a aproximação audível de longe e do lado de onde vem: um passo para o
lado desvia, e ficar na faixa machuca.

São 17 empregos com bancada e gestor alcançáveis. Três deles têm
rotina própria: a clínica de psicologia na Colina, com agenda de
sessões, sigilo e home office pelo computador de casa; a rádio, com
turno em blocos de abertura, música, notícia da cidade, entrevista,
ouvinte e anúncio, e audiência que reage ao que vai ao ar; e a
padaria, com fornadas de madrugada, fila de moradores, caixa, fiado
e encomenda. As profissões conversam entre si e com a cidade: a
reputação da clínica vira anúncio na rádio, a notícia da rádio sai
dos eventos reais e o padeiro compra insumo de gente conhecida. Os
menus também aceitam W e S para navegar, além das setas.

As configurações são uma lista só, igual à dos outros jogos da casa:
cima e baixo escolhem o item, esquerda diminui, direita e Enter
aumentam, alternam ou passam para o valor seguinte sem sair do item,
e cada ajuste vale na hora e fica salvo. Esc ou Backspace salva e
volta.

Em Configurações ficam também duas escolhas separadas, uma ao lado da
outra. Setas para andar escolhe entre quatro setas, o modo de
sempre, e duas setas: cima anda para a frente, baixo recua sem virar
e esquerda e direita giram o personagem, toque girando quarenta e
cinco graus e segurar girando suave, com anúncio do rumo ao soltar e
diagonais. Ctrl com esquerda ou direita anda de lado, sem girar. Som binaural posiciona pessoas, objetos, bipes, parede,
porta, passagem e trânsito ao redor da cabeça com fone de ouvido; se
o computador não aceitar, o próprio item avisa e o jogo usa o som
comum. Uma escolha não muda a outra, e o padrão continua quatro
setas e binaural desligado.

A versão mais recente fica nas releases deste repositório, no arquivo
ZIP portátil. Extraia a pasta Vida Nova e execute VidaNova.exe.

Quem está na 4.0.1 atualiza pelo próprio jogo para a 4.0.2, a correção do atropelamento com saúde baixa: ser atingido por carro ou bicicleta a ponto de desmaiar leva ao Hospital Santa Cura sem erro, saúde zerada por outro motivo hospitaliza na hora, desmaio interrompe atividade longa e turno pagando só o trabalhado, e no modo de duas setas Ctrl com esquerda ou direita anda de lado sem girar. A 4.0.1 corrigiu o Esc na criação de personagem: apertar Esc ou escolher Voltar em qualquer passo da criação cancela e volta ao menu principal, sem erro, sem criar personagem à força e sem tocar nos saves. A 4.0.0 foi a revolução de coerência: desmaios acordam onde o texto diz, dormir em qualquer lugar com a tecla Z cobrando o lugar ruim, terapia do jogador na clínica presencial ou on-line, conversa sem sim ou não sem sentido, chuva e vento abafados sob teto e voz interna SAPI5 verificando as vozes de verdade. Quem está na 3.9.1 ou na 3.10.0 também atualiza pelo próprio jogo. Quem está na 3.8.1 ou
na 3.9.0 instala esta versão uma vez pelo pacote completo, extraindo
a pasta Vida Nova por cima da pasta atual, sem apagar a pasta saves
nem o configuracoes.json: o atualizador dessas versões lia o
redirecionamento do servidor como recusa e dizia que o download não
completou. Da 3.9.1 em diante, a atualização baixa pelo próprio jogo,
inclusive em pasta com espaço no nome. Quem ficou na 3.7.0 ou na
3.8.0 segue o mesmo caminho manual uma vez.
Quem vem de versão anterior à 3.5.0 instala esta uma última vez pelo
pacote completo, copiando a pasta saves e o arquivo configuracoes.json
da cópia antiga. Se o download parar, o trecho baixado fica guardado e
a verificação seguinte retoma de onde parou, mesmo em outra abertura do
jogo. Pacote com o programa igual ao já instalado é recusado antes da
troca. Depois de instalado, o próprio jogo verifica se há versão nova
ao abrir e pelo item Verificar atualização do menu principal. Ele
pergunta antes de atualizar, num menu Sim ou Não com foco no Não,
guarda seus saves e suas configurações durante a troca e reabre na
versão nova.
