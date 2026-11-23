# Funcionamento 
Para a criação da mecânica de segurar objetos, ou "grudar" as mãos neles, no jogo foi utilizado via código a criação de uma fixed joint (junta fixa) no objeto atingido, e nas mãos do jogador no momento da colisão, caso o jogador esteja segurando o botão do mouse no momento da colisão, na criação da joint, o objeto "pai" ou seja o objeto a ser seguido será dependente do rigidbody (física), se o objeto que colidiu com as mão tiver um rigidbody, como um produto ou estante do mercado, as mãos do jogador serão o objeto "pai" e ele ficará atrelado as mãos do jogador, porém se o objeto atingido não possuir um rigidbody, como uma parede ou chão, o objeto "pai" ficará vazio em ambos, o que significa que as mãos do jogador ficarão presas no lugar da colisão, dando a impressão que ele está preso ao objeto, e impedindo ele de mexer as mãos enquanto estiver segurando o mouse. Quando o mouse é solto se existir junta nas mãos ou em qualquer objeto que esteja colidindo com elas, elas serão apagadas.


<img width="900" height="300" alt="Captura de tela 2026-11-23 193546" src="https://github.com/user-attachments/assets/1ebb9ce4-4ef2-493f-93e1-a87f98fef5fe" />  
<img width="900" height="250" alt="Captura de tela 2026-11-23 191116" src="https://github.com/user-attachments/assets/68274301-1e00-4018-9f89-5f153831b18b" />



## Por quê
O motivo de escolhermos usa a fixed joint ao invés de outras, é por que cada joint tem seu objetivo e funcionalidade dentro da unity, a Fixed Joints na unity prende dois objetos com Rigidbody usando o motor de física, fazendo com que se movam juntos pelo cenário como uma peça única, sem alterar a hierarquia. A joint trava apenas a posição e a rotação entre eles mantendo o movimento normal sob gravidade e forças externas.