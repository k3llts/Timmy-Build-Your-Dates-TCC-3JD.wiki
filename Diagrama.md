# Diagrama:
<img width="900" height="600" alt="DiagramaDeClasses" src="https://github.com/user-attachments/assets/3d99b6bb-b969-43c1-872d-d5ce3b9e410a" />

## Entidades:  
  
* Fase: Controla o ambiente atual do jogo. Define o nome do nível e gerencia quais produtos e presentes aparecem na cena.
* Produto: Representa os itens que devem ser organizados no cenário. Possui nome, categoria (classificação) e posição no espaço 3D (Vector3), além de validar se está no local correto.
* Presente: Representa os objetivos ou alvos principais da fase. Guarda nome, posição e classificação, verificando se o produto entregue corresponde ao esperado.
* Personagem: Controla as ações do jogador na cena. Gerencia a posição, a velocidade de movimento e as mecânicas de pular, pegar, soltar produtos e coletar presentes.
* Configuração: Gerencia as preferências do usuário e o desempenho do jogo. Controla tela, áudio, volume, sensibilidade e os níveis de qualidade gráfica (Batata, Low, Mid e Ultra).
* ListaDicas: Armazena e exibe na tela as instruções ou dicas para ajudar o jogador a resolver os objetivos.
* Pontuacao: Calcula e mostra na interface o total de pontos obtidos pelo jogador durante a partida.

## Relacionamentos:

* Fase e Produto (1.. para 1..*):* Uma fase contém um ou vários produtos, e os mesmos tipos de produtos podem aparecer em várias fases diferentes.
* Fase e Presente (1..1 para 3..3): Cada fase possui exatamente 3 presentes associados a ela.
* Fase e Configuração (3..3 para 1..1): Um único menu de configurações armazena e aplica as preferências para todas as 3 fases do jogo.
* Personagem e Presente (1..1 para 0..3): Um personagem pode selecionar ou interagir com nenhum até no máximo 3 presentes durante a partida.
* Presente e ListaDicas (1..1 para 1..*): Cada presente indica uma ou mais dicas para orientar o jogador.
* Presente e Pontuacao (1..1 para 1..1): Cada presente contém uma estrutura de pontuação vinculada, sendo responsável por contabilizar os pontos quando o objetivo é concluído.