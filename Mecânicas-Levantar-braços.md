# Funcionamento:
O código para fazer os braços levantarem é simples, e depende da apenas posição dos braços no jogo. Para fazer os braços levantarem o método usado foi, colocar configurable joint (junta configuravel) nos braços, e rotacionar os braços, até que eles estejam esticados, e administrar a força da mola e do amortecedor via código.
* para começar a posição dos braços, a posição dos braços foi feita utilizando a rotação, todos os ossos do braço estão interligados pelo configurable joint, então a única coisa necessária foi mudar a rotação do ombro.
<img width="350" height="200" alt="Captura de tela 2026-11-24 143058" src="https://github.com/user-attachments/assets/e3c06139-1269-4f03-864c-97e9c24a2237" />

## Código:
O código foi feito seguindo os seguintes passos, as variáveis foram criadas, cada uma delas tem um uso especifico no código:

<img width="400" height="350" alt="Captura de tela 2026-11-24 143811" src="https://github.com/user-attachments/assets/8a6eec74-e23a-4a4c-a096-996c5a24976f" /> 

* **braco:** é o componente do configurable joint, é usado para localizar os componentes que vão ser alterados pelo código.
* **bracoForte/FracoMola:** É o valor que vai ser usado para decidir a força da mola, se vai estar muito forte o que vai fazer o braço esticar, ou se vai estar fraca e fazer o braço ficar caido e molenga.
* **bracoForte/FracoAmortecer:** É o responsável por guardar o valor do amortecedor da mola, o amortecedor faz com que o movimento da junta seja suave e lento ou direto e rápido se for baixo.  
  

***
Ao iniciar o código, na função de start, que é tocada ao inicio da cena, é chamada imediatamente a função "BracoFraco()", que deixa os braços fracos e caidos ao inicio da cena, e cada componente recebe um valor para ser usado.  
<img width="644" height="214" alt="Captura de tela 2026-11-24 143534" src="https://github.com/user-attachments/assets/40529ea1-7236-42a6-9804-49dc3f872bce" />
* **braco:** Recebe o componente do configurable joint, e logo depois a forma como o motor da engine usa as molar é mudado para Slerp, para que possa ser alterado via código mais fácilmente.

***
### Funções:
As funções criadas no código fazem uso da mesma lógica, em ambas o valor da mola e do amortecedor é trocado por uma das variáveis criadas no inicio:  
<img width="500" height="200" alt="Captura de tela 2026-11-24 143145" src="https://github.com/user-attachments/assets/a329f93e-49b5-4c1e-9922-ced1645134d6" /> 
 <img width="500" height="200" alt="Captura de tela 2026-11-24 143204" src="https://github.com/user-attachments/assets/e357ec4b-0e9b-4ac5-998b-b5107d29296f" />  
Elas pegam a variável "braco", e utilizam dela como uma configurable joint, criando um drive e configurando os valores da junta.


***
### Comando:
E por ultimo, na função Update, que é chamada a cada frame, um if e else para saber se o jogador apertou o botão do mouse, o numero é alterado entre 1 e 0 dependendo de qual braço vai ser levantado, 0 é o botão esquerdo, consequentemente levantará o braço esquerdo, 1 é o botão direito que segue a mesma lógica.  
<img width="482" height="314" alt="Captura de tela 2026-11-24 143212" src="https://github.com/user-attachments/assets/51de94c0-27e0-42dd-8b4a-d768d52a30b3" />
