# Finalidade
Em todas as cenas jogável existem três presentes que podem ser coletados, cada presente tem uma raridade diferente que determina seu valor no jogo, variando de:
## Exemplos de presentes:
* ### Ruim:
Os presentes ruins não estão aqui apenas pela aparência ou gosto, mas sim porque o que realmente importa em um presente são as memórias, o que ele faz a pessoa amada sentir, mas bem que poderiam ser mais gostosos. Caixa de bombom, A intenção é boa, mas é apenas uma caixa cheia de chocolates meio enjoativos, a pessoa amada não tem sente nada especial.  
<img width="250" height="200" alt="caixa_de_bombom_normal" src="https://github.com/user-attachments/assets/ca664125-55ae-4b1d-9838-a2e6d111ad05" />  

* ### Ótimo:
Esses presentes não tem peso sentimental nem significado forte para a pessoa amada, mas eles são bons presentes e mostram que a intenção foi boa, a maiora deles são bonitos ou gostosos. Caixa em formato de coração, os chocolates não são muito melhores, mas, é muito mais bonito e demonstra afeto.  
<img width="250" height="200" alt="caixa_de_bombom_coracao" src="https://github.com/user-attachments/assets/c578d5fc-ed0e-4da2-8727-1445cb171295" />

* ### Maravilhoso:
Os melhores presentes podem ser gostosos e bonitinhos, mas o que faz eles serem os melhores de verdade são as memórias, você e a pessoa amada guardam muitas memórias de cada um desses presentes, o sentimento que eles carregam é o que torna tudo especial.  
<img width="200" height="300" alt="image (3)" src="https://github.com/user-attachments/assets/6ee02bb8-cbe2-4626-b89a-48175937aaee" />

## Funcionalidade
Todos os presentes são administrados por um código, esse código checa se algum presente passou pela "hitbox" do caixa de auto atendimento, no momento que um presente passa ele faz essas ações:  
<img width="400" height="180" alt="image" src="https://github.com/user-attachments/assets/1f5eacfd-6da2-4bf0-9f0d-51ae6451cce7" />
* TelaInicio.Ursin = true: ele avisa outro código que é responsável por mostrar os itens que o ursinho passou e que ele pode ativar a foto e a descrição dele no menu inicial do jogo.
* passar.PodeIr = true: é a variável que diz se o jogador pode passar de fase, o que só acontece quando o jogador entrega algum presente e colide com a porta do mercado.
* passarFase.Pontos = passarFase.Pontos + 100: ele vai até a variável estática que guarda os pontos do jogador ao decorrer das fases, e adiciona os pontos, que mudam entre 10, 50 ou 100 a depender da qualidade do produto.
* temProduto = true: foi a forma encontrada de corrigir um bug de colisão, pois quando o presente estava na hitbox ele colidia várias vezes sem sair dela, o que resultava em uma pontuação final quebrada e muito mais alta do que deveria.
* produtoAtual = other: também foi usado para corrigir um bug, pois o limite de presentes por fase é apenas 1, mas se o jogador entregasse um presente e depois tentasse colocar outro a mensagem de presente coletado e a pontuação não funcionavam da forma que devia, ou seja colocar isso faz com que apenas um presente possa estar na hitbox por vez.
### contraparte:
<img width="450" height="170" alt="image" src="https://github.com/user-attachments/assets/207327b0-a75b-43b1-8008-3eee331fd91b" />  
  
* Produto saindo: Essa função do código só é ativada quando o produto que entrou antes saiu da hitbox, a ultima linha garante que os produtos que entrou e saiu sejam o mesmo, e com essa função tudo o que a outra fez é desfeito e volta a seu estado de antes da colisão.
