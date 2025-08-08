Neste exercício de HTML e CSS avançado, a proposta era fazer um layout de cartão de perfil de uma rede social.

No HMTL:
Para isso dentro do <body> utilizei uma tag MAIN com classe(.cartao-perfil), para colocar o conteúdo do layout, usando uma tag DIV com classe (.perfil), e outra DIV com classe(.informações), dentro dela eu coloquei uma tag IMG, P e SPAN para adicionar as informações do cartão. 
Para a linha de separação utilizei uma tag HR.

Depois para as informações da rede social, como seguidores, curtidas e fotos, utilizei uma tabela, tag UL com classe(.fase-2) com 3 tags LI com clase(.rede-social) que dentro de ambas continha uma tag P com classe(.numero) uma tag SPAN com classe(.descricao).

No CSS:
Para começar criei um css para variáveis de cor utilizadas no site:
   --text-color: hsl(227, 10%, 46%);
    --background-color: hsl(185, 75%, 39%);
    --perfil: hsl(0, 0%, 59%);

No arquivo de RESET, fiz um padrão para depois começar a estilizar os demais.
 margin: 0;
 padding: 0;
 box-sizing: border-box;
 list-style: none;

No STYLE:

Comecei importando a fonte das letras:
 font-family: 'Kumbh Sans', sans-serif;

 Na tag BODY, indiquei a altura da tela, a fonte e o font-size.
 Indiquei a largura da tag HR.

 Dentro da classe ".cartao-perfil", indiquei como display: flex; altura como 100% e o alinhamneto dos itens como "center".

 Classe ".perfil", comecei indicando como display flex, direcionando como coluna, o espaçamento com space-between para distribuir os itens uniformemente com o primeiro e o último item tocando as bordas, defini a altura e largura máxima do cartão.
 Adicionando margin e border-radius para arredondar o cartão.

 Classe ".informacoes", comecei definindo display como flex, alinhando em coluna e aplicando o space-around para adicionar espaços iguais ao redor de cada informação. E dentro dela na tag IMG defini a borda e margin-top.

 Classe ".fase-2", comecei definindo o display como flex, e alinhando os itens no centro, aplicando um space-evenly para o espaço entre os itens e as bordas ser sempre igual. Alinhei o texto ao centro, e adicionei um padding-bottom. 
 E um width: 100%, É uma forma de tornar um elemento responsivo, adaptando-se a diferentes tamanhos de tela. 

Nas tags Ps defini como font-weight: 700;
Adicionei as cores das variáveis.

No ".fase-2" SPAN, defini como display: flex e coloquei um wrap para quebra de linha, alinhando ao centro.