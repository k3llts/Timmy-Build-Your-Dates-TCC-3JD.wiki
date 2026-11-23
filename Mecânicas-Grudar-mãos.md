# Funcionamento 
Para a criação da mecânica de segurar objetos, ou "grudar" as mãos neles, foi utilizada, por meio de código, uma Fixed Joint (junta fixa) no objeto atingido e nas mãos do jogador no momento da colisão, caso o jogador esteja segurando o botão do mouse.

<img width="900" height="300" alt="Captura de tela 2026-11-23 193546" src="https://github.com/user-attachments/assets/1ebb9ce4-4ef2-493f-93e1-a87f98fef5fe" /> 

Na criação da junta, o objeto "pai", ou seja, aquele que será seguido, dependerá da existência de um Rigidbody (componente de física) no objeto atingido. Caso o objeto que colidiu com as mãos possua um Rigidbody, como um produto ou uma estante do mercado, as mãos do jogador serão o objeto "pai", fazendo com que o objeto atingido fique atrelado a elas.

Porém, se o objeto atingido não possuir um Rigidbody, como uma parede ou o chão, o objeto "pai" ficará vazio em ambos os casos. Isso significa que as mãos do jogador ficarão presas no local da colisão, dando a impressão de que estão grudadas ao objeto e impedindo sua movimentação enquanto o botão do mouse estiver pressionado.

<img width="900" height="250" alt="Captura de tela 2026-11-23 191116" src="https://github.com/user-attachments/assets/68274301-1e00-4018-9f89-5f153831b18b" />  
  
Quando o botão do mouse for solto, caso exista alguma junta nas mãos ou em qualquer objeto que esteja colidindo com elas, essas juntas serão apagadas.

## Por quê
O motivo de escolhermos utilizar a fixed joint em vez de outras, é pelo fato de que cada joint tem seu objetivo e funcionalidade dentro da unity, a Fixed Joint na unity tem o objetivo de prender dois objetos com Rigidbody usando o motor de física. Assim, fazendo com que se movam juntos pelo cenário como uma peça única, sem alterar a hierarquia. A joint trava apenas a posição e a rotação entre eles mantendo o movimento normal sob gravidade e forças externas.

# Na Prática:

https://github.com/user-attachments/assets/0c8614ae-895f-4545-a6dd-e468a9c2f1de