# Andar
## Funcionamento com código
O código que fizemos para que o jogador pudesse se mexer pelo mapa é separado pelos seguintes passos:
* Para começar foi criado dois floats (numero, inteiro ou quebrado), para receberem os valores de "vertical" e "horizontal", que são parâmetros da própria engine (unity), que são usados para identificar se o jogador pressionou as teclas de movimento no teclado (wasd/setinhas). Os valores funcionam da seguinte maneira, se o jogador clica "D" ou a seta da direita o valor de "horizontal" vira 1, mas se ele clica "A" ou a seta da esquerda, "horizontal" se torna -1, se não houverem teclas pressionadas o valor será 0, a mesma coisa ocorre com eixo "vertical".
* Depois nós pegamos os valores da frente e da direita da câmera, utilizando Vector3, que pega os valores em relação ao mundo em todas as 3 dimensões, esses valores funcionam de forma semelhante aos eixos "horizontal" e "vertical", mas sem influência do jogador, eles mudam conforme a posição e rotação da câmera no mundo
<img width="600" height="200" alt="Captura de tela 2026-11-24 131240" src="https://github.com/user-attachments/assets/c0d5d121-d1f9-404a-8905-2ef465502b34" />  
  
   
* Em seguida nós pegamos os valores da câmera e alteramos para que o valor de "Y" sempre seja 0, isso vai impedir que a altura em que a câmera está olhando interfira no movimento jogador, se a câmera olhar para baixo a força do movimento não vai fazer o jogador se arrastar pelo chão, mesma coisa para cima.
* Quando zeramos um dos eixos do vetor, seu valor total pode ficar menor que o original. Isso significa que, no momento de calcular o movimento, os valores podem ficar desproporcionais, causando erros. Um exemplo seria o jogador perceber que, quanto mais a câmera estivesse apontada para baixo, mais lentamente o personagem andaria, até ficar completamente parado. Para evitar esse problema, utilizamos o Normalize, que ajusta o comprimento do vetor, mantendo sua direção e garantindo que a velocidade do movimento permaneça constante.
<img width="700" height="150" alt="Captura de tela 2026-11-24 131250" src="https://github.com/user-attachments/assets/f484d44f-dbdd-4981-8a1e-bd199c1fbb57" />  
  
* O próximo passo é pegar todos esses valores, e usar eles para calcular a direção utilizando outro Vector3, ao pegar esses valores e fazer essa equação nós conseguimos um resultado que a engine consegue interpretar como sendo uma direção no mundo 3D.
* Por ultimo nós pegamos essa direção e utilizamos ela em outra equação, mas dessa vez é para adicionar a força para fazer o jogador andar na direção certa quando segura as teclas.  
  <img width="1100" height="150" alt="Captura de tela 2026-11-24 131301" src="https://github.com/user-attachments/assets/769bcd36-5bc6-4a89-bc4e-9bb1234c169e" />  
## Por quê
O motivo do nosso código de movimento ser diferente e mais complicado que a maioria, a nossa gamificação é baseada em fisica, ou seja tudo vai ser afetado pela física, nós fizemos isso para deixar o jogo mais descontraído, para isso nós decidimos usar "configurable joint" (junta configuravel) no personagem, por conta disso a forma como o código mexe com corpo do personagem faz diferença, e se for feito da maneira convencional podem ocorrer muitos erros entre os dois, por isso a solução que encontramos foi fazer o código de forma mais detalhada, e ao final dele usar o "transform.translate", essa linha faz com que o movimento aplicado não seja um "empurrão" mas sim como se fosse um pequeno "teleporte" na direção desejada, mantendo todos os componentes ele força o movimento na direção ao invés de simplesmente puxar.  
  
Usar o "transform.translate" pode causar outros erros pequenos, como o personagem não está sendo puxado, ele está sendo "teleportado" alguns milimetros ou menos na direção que o jogador está andando, isso pode acabar por causar erros ao colidir com hitbox muito finas, quando o jogador anda e colide com essa hitbox, dependendo da forma que isso acontece uma parte do corpo do jogador pode atravessar essa hitbox. O erro é reconhecido, porém era a unica forma de fazer o jogador se mexer "normalmente" com os nossos conhecimentos.

***
# Pular
Fazer o pulo contiunua simples da mesma forma que seria na maioria das ocasiões, para começar a gente cria as variáveis, depois escrevemos a função que adiciona a força para cima, criamos o "if" que vai ser ativado e chamar a função.  
<img width="558" height="174" alt="Captura de tela 2026-11-24 170242" src="https://github.com/user-attachments/assets/456a8185-4b26-488b-8c12-eb72d3183c3e" />  
* rb: É o rigidbody (física) do objeto onde vamos colocar o código.
* forcaPulo: guarda um valor que vai ser usado como quantidade de força na hora de pular, e por estar público pode ser alterado no "inspector" sem a necessidade de abrir o código.
* TocandoChao: uma variável booleana, que vai permitir o código saber se o jogador tocou no chão ou se está no ar, para impedir que o jogador pule no ar e para saber em qual momento o jogador pode pular novamente

## Função:
<img width="650" height="120" alt="Captura de tela 2026-11-24 170448" src="https://github.com/user-attachments/assets/c0f04bbd-853a-437d-a67a-49f5a1e277ba" />  
  
Como pode ser visto, a função "Pular()" usa o rigidbody, Vector3 e o forcaPulo para adicionar uma força momentânea para cima, e transforma o TocandoChao em false para o código saber se o jogador pode pular.  
<img width="650" height="180" alt="image" src="https://github.com/user-attachments/assets/ce678b10-6266-47a8-bb73-1b8bc94a3430" />  
E por ultimo, nós vamos até o Update e criamos o "if", que só vai ser ativo se o jogador clicar na tecla "espaço" e se TocandoChao for "true", se essas condições forem atendidas a função "Pular()" é chamada.

***
## ChecarChão
o Código ChecarChão fica nos pés do jogador, e é responsável por transformar o TocandoChao em "true" novamente para permitir que o jogador pule quando encostar no chão, o código é bem simples, tudo que ele faz é esperar por uma colisão, no momento que algo colide com o objeto que tem o código ele olha a "tag" do objeto que colidiu, se for "chao" ele vai chamar uma função, essa função vai até o código de pulo e diz que TocandoChao é "true" novamente, se a tag não for "chao" nada acontece.  
  
<img width="628" height="599" alt="image" src="https://github.com/user-attachments/assets/2563de34-00e9-4ca9-9882-4483698d86e6" />
