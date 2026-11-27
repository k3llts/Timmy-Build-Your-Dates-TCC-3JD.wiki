# Componentes:
## O menu do jogo possui três botões. 
* "Iniciar", que manda o jogador para a próxima cena, onde o jogo começa.
* "Configurar", que mostra uma tela, nessa tela om jogador pode ajustar a sensibilidade, o volume das músicas, e a qualidade do jogo
* "Itens", mostra uma tela "rolável", nessa tela o jogador pode ver os itens coletados durante o jogo, depois de acabar a todas as fases a tela atualiza e mostra imagens e descrição dos presentes.  
  
FOTO DA TELA DE MENIU

# Funcionalidades:
## **Configurações:**
A tela das configurações possui dois "sliders", e quatro botões, o primeiro "slider" administra o volume das músicas do jogo, o segundo muda a sensibilidade do mouse, e os quatro botões pequenos ao final da tela mudam a qualidade do jogo, cada botão troca para uma das qualidades dentro da unity, as mudanças mais notáveis entre as qualidades são as luzes e sombras.  

FOTO DA TELA DE CONFIG  

* ### Volume:
O slider que muda o volume, teve seu valor minimo alterado para 0.001, pois valor 0 pode bugar o áudio, e seu valor máximo teve que der adaptado em cada cena dependendo do volume em que a música foi exportada, mas varia de 0.8 até 1.3, a forma de conectar o slider ao som foi feita via código  
EXPLICAÇÃO DOS CÓDIGOS COM FOTO

* ### Sensibilidade:
O slider responsável pela sensibilidade da câmera durante o jogo, teve seu valor minimo alterado para 0.001, e seu máximo para 1, a maneira que o slider muda a sensibilidade foi feita via código, usando o componente da unity "cinemachine camera".  
EXPLICAÇÃO DOS CÓDIGOS COM FOTO