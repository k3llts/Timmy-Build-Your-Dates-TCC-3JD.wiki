# Processo
Para a criação da animação, o processo precisou ser diferente do convencional por conta do uso das configurable joint (juntas configuráveis), animar da forma normal daria erros ou bugs no movimento e rotação do personagem, pois a animação normalmente mexe apenas com a rotação do objeto, se isso for feito em um objeto com configurable join a junta vai segurar/prender o objeto. Para fazer a animação tivemos que seguir os seguintes passos, primeiro pegar dois cubos, um para cada osso que queremos animar (perna direita e esquerda), e fazer a animação neles como normalmente, e então via código, adicionar força nas configurable joints, para que elas copiem o movimento.

## Código:
<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/77edf837-ce44-4a94-98c4-62420cedff52" />
  
* Essa parte é bem mais simples e tem tudo escrito nos comentários, mas o que ela faz é, caso o alvo da animação tenha sido escolhido isso vai salvar as posições iniciais do alvo e do objeto onde está o código, fazendo com que qualquer movimento do objeto alvo seja copiado de forma limpa.

***

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/0bb932c8-c56b-4203-9da5-9645a2044438" />
  
* private Quaternion ArrumarValor(Quaternion rotacaoNoMundo): Cria uma nova função chamada "ArrumarValor", ela recebe uma direção comum do jogo (rotacaoNoMundo) para poder traduzir ela.
* Vector3 direita = junta.axis: Descobre para qual lado fica a direita da junta, usando o eixo principal dela como referência.
* Vector3 frente = Vector3.Cross(junta.axis, junta.secondaryAxis).normalized: Cruza as informações dos eixos da junta para descobrir exatamente para onde ela está apontando de frente.
* Vector3 cima = Vector3.Cross(frente, direita).normalized: Usa a "frente" e a "direita" que acabou de descobrir para calcular onde fica o lado de cima da junta.
* Quaternion espacoDaJoint = Quaternion.LookRotation(frente, cima): Junta essas três direções (direita, frente e cima) para montar um tipo de "bússola própria" da junta.
* Quaternion resultado = Quaternion.Inverse(espacoDaJoint): Começa o cálculo da tradução virando essa bússola ao contrário para alinhar os pontos de partida.
* resultado *= Quaternion.Inverse(rotacaoNoMundo) * rotacaoInicialObjeto: Calcula a diferença entre a posição em que a peça nasceu no jogo e a nova posição para onde queremos girar ela.
* return resultado: Entrega o valor final já "traduzido" e pronto para ser usado pelo motor que vimos na imagem anterior.

***

<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/39c7edf3-24db-454a-a338-513e45d1e603" />
Por ultimo mas não menos importante, depois de ajustar os valores de direção e rotação é hora de copiar o alvo.  
  
* Quaternion diferencaDeGiro = Alvoanimacao.rotation * Quaternion.Inverse(rotacaoInicialAlvo): Compara a posição atual do Alvoanimacao com a posição em que ele começou o jogo. Isso descobre exatamente quantos graus ele girou até agora.  
  
* Quaternion rotacaoDesejada = diferencaDeGiro * rotacaoInicialObjeto;: Pega a posição original da nossa peça física e aplica exatamente aquele mesmo giro que o Alvoanimacao fez.  
  
* junta.targetRotation = ArrumarValor(rotacaoDesejada): Passa esse giro desejado pelo "tradutor" que vimos na imagem anterior (ArrumarValor) e entrega a ordem final para o motor da junta executar o movimento.

***

## Conclusão:
Foi extremamente dificil fazer esse código funcionar, para conseguir isso foram necessários conhecimentos vindos de fora, principalmente videos do youtube sobre o uso das joints, pois o processo precisa de muitos cálculos dentro da própria engine. Aqui está o resultado:

https://github.com/user-attachments/assets/2307488f-54eb-4800-bfa4-43e8ae3f4738


