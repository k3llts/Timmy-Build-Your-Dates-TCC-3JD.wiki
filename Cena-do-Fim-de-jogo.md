# Conteúdo:
A cena final do jogo possui apenas uma tela, feita no canvas da unity, com um fundo rosado, e nessa tela existem apenas três componentes:
* Um texto escrito "Você pode fazer melhor pelo seu amor" ou "Pontuação perfeita", dependendo de quais presentes o jogador coletou.
* Imagens de três estrelas que representam a pontuação, essas estrelas são administradas via código, a quantidade de estrelas que vão estar acesas depende da quantidade de pontos que o jogador conseguiu no decorrer das fases.
* No canto superior esquerdo da tela, um botão escrito "Menu", que leva o jogador ao menu inicial.  
* Se o jogador tiver uma pontuação perfeita vai tocar uma cutscene final, emotiva e feliz sobre o timmy presenteando a namorada.
<img width="900" height="400" alt="Captura de tela 2026-11-27 194323" src="https://github.com/user-attachments/assets/fee2b1b7-7237-4a5b-90bc-c0bc4c19d177" />
 

## Contagem de pontos:
Para contar os pontos foi utilizada uma variável "static", esse tipo de variável são únicas e são mantidas mesmo com o decorrer das cenas. Logo sempre que um presente passa pelo caixa de auto atendimento, e o jogador passa de fase, o valor do presente, que depende da qualidade dele, é adicionado a essa variável, pois seu valor não será perdido durante a troca de cenas.  
<img width="415" height="30" alt="image" src="https://github.com/user-attachments/assets/70f92f1c-f2f1-4389-af45-a1ac61a53e19" />  
A forma como todos os presentes passam pelo caixa e têm seu valor passado para a variável está na página de [presentes](Presentes).  
***
# Estrelas:
As estrelas foram a forma encontrada de mostrar na tela o desempenho do jogador, para informar de maneira imersiva, o quão bom ele foi em procurar os melhores presentes, a quantidade de estrelas que aparece para o jogador depende da variável estática "Pontos", ou seja da quantidade de pontos que o jogador acumulou no decorrer das fases. Existem três tipos diferentes de estrela:
* ### Normal: 
Essa estrela aparece com um mínimo de '10' pontos, o equivalente a um presente de qualidade "Ruim", para garantir que, independente de quais presentes o jogador colete pelas fases, ele sempre verá ao menos uma estrela.  
<img width="200" height="250" alt="30 Sem Título_20261124185316" src="https://github.com/user-attachments/assets/45445855-639c-4eb9-beb2-13200ba25ede" />  
  
* ### Sorridente:
Pra conseguir a estrela sorridente, a segunda estrela, o jogador precisa conseguir '110' pontos, o equivalente a, no mínimo, dois presentes de qualidade "Bom", e um de qualidade "Ruim", o que faz o jogador se dedicar um pouco para conseguir presentes melhores. Ao conseguir esta estrela você também consegue a estrela "Normal".  
<img width="200" height="250" alt="30 Sem Título_20261124185324" src="https://github.com/user-attachments/assets/76c89f34-8a40-4635-a837-5e4ba73224b2" />

* ### Feliz:
O necessário para conseguir esta estrela, é uma pontuação de '300' pontos, ou seja perfeita, é o equivalente a conseguir coletar todos os três presentes de raridade "Maravilhoso". Ao conseguir esta estrela o jogador também consegue as estrelas "Normal" e "Sorridente".  
<img width="200" height="250" alt="30 Sem Título_20261124185330" src="https://github.com/user-attachments/assets/0d998b2b-5c14-427f-a23e-359b7b3bf03f" />  

## Músicas  
### A cena do fim terá duas músicas.
* A música inicial da cena é animada e rápida, uma música simples e pequena que toca ao inicio da cena, tem o objetivo de deixar óbvio que o final foi alcançado, e que agora é hora do jogador ser recompensado.
* A segunda está na cutscene, a música tocada na cutscene tem o objetivo de gerar emoção no jogador, a música é lenta e feita para complementar o fundo sem roubar a cena, o jogador deve sentir uma felicidade e satisfação pelas suas escolhas e seu esforço, demonstrando que o trabalho duro valeu a pena.