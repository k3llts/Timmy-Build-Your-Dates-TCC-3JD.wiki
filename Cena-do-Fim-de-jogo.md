# Conteúdo:
A cena final do jogo possui apenas uma tela, feita no canvas da unity, com um fundo rosado, e nessa tela existem apenas três componentes:
* Um texto escrito "Sua pontuação é:"
* Imagens de três estrelas que representam a pontuação, essas estrelas são administradas via código, a quantidade de estrelas que vão estar acesas depende da quantidade de pontos que o jogador conseguiu no decorrer das fases.
* No canto inferior esquerdo da tela, um botão escrito "Menu", que leva o jogador ao menu inicial.  
IMAGEM DA CENA  

## Contagem de pontos:
Para contar os pontos foi utilizada uma variável "static", esse tipo de variável são únicas e são mantidas mesmo com o decorrer das cenas. Logo sempre que um presente passa pelo caixa de auto atendimento, e o jogador passa de fase, o valor do presente, que depende da qualidade dele, é adicionado a essa variável, pois seu valor não será perdido durante a troca de cenas.  
<img width="415" height="30" alt="image" src="https://github.com/user-attachments/assets/70f92f1c-f2f1-4389-af45-a1ac61a53e19" />  
A forma como todos os presentes passam pelo caixa e têm seu valor passado para a variável está na página de [presentes](Presentes).  
***
# Estrelas: