# Modulo 1 - Primeiros Passos com CSS
## Fundamentos do CSS
### Introdução ao CSS
#### Desenvolvido pela W3C

- Criado em 1994
- **CSS** - Cascading Style Sheets - Folha de Estilo em Cascata - Linguagem de Estilos
- É utilizado para dar estilo ao **Documento HTML** determinando o layout planejado pelo **Designer** para atender os requisitos do Cliente.
    
    ##### Oque podemos criar usando CSS
    - Layouts e estilização de páginas web;
    - Animações;
    - Forma geométricas e desenhos;
    - Filtros;
    - Contadores.
    
    ##### Propriedades e Valores
    - **Propriedades**
        - Caracteristica: altura, largura
    - **Valor**
        - Valor da exibição: qual valor da altura será exibido

#### Seletores
- **tag** - tags elementar do sistema
- **class** - pode ser usada dentro de varias elementos
- **id** - pode ser usado somente em um elemento
- ***** - universal ingloba todas as tags
- **[atrib]** - pega o valor de um atributo da tag especifico e faz modificação diretamente exemplo:
    - **[atrib=valor]**
    - **[atrib~=valor]**
    - **[atrib|=valor]**
    - **[atrib^=valor]**
    - **[atrib$=valor]**
    - **[atrib*=valor]**

#### Combinadores
- **A + B - Irmão Adjacentes** pega o primeiro elemento depois de B
- **A ~ B** - **Gerais de Irmãos** pega todo filho do irmão segundo B
- **A > B** - **Combinador de Filho** de B se todos forem B exemplo ul > li todos li e somente li
- **A B** - **Combinador de Irmão A B** e somente B tera seus filhos modificados

## Estilizações Básicas com CSS
### Cores
- **Cores pré-definidas** - são aquelas que tem nomes de código já pré-definidos
- **currentcolor** - é definido como uma estilização que irá substituir a com principal exemplo.
    - Ao invês de colocar o mesmo nome ou codigo de uma cor na borda colocasse **currentcolor**
- **RGB -** Red Green Blue com misturas das tonalidades entre **0** a **255**
    - **color: rgb(55, 255, 85)**
- **RGBA** - Acrescimo de **A** que significa **Alfa**  que vai de **0.0 á 1.0** transparência.
    - **color: rgb(55, 255, 85 0.5)**
- **HSL** - códigos em vez de números muito usado as vezes necessário o RGBA.
    - **color: #00FF00**
- **HSLA** - é codigo mas com opacidade igual o **RGBA**

### Imagens
**Propriedade Object-Fit**
- **object-fit**:
    - fill; - é o padrão ele redimensiona de acordo com o container se o container for diferente ele distorce a imagem até caber
    - contain; - redimensiona a imagem diminuindo de acordo como que ela é.
    - cover; - dimensiona todo o container cortando a imagem e exibindo somente a imagem cortada preservando e exibindo o tamanho do container
    - none; - apararece a imagem original se for muito grande só uma pequena parte.
    - scale-down; - escolhe a dimensão que caiba certo se não será none.

**Propriedade Object-Position**
- **object-position**; - você dimenciona a imagem dentro do container lembrando ele não ultrapassará o limite do container pois estará dentro dele. Usando coordenadas numericas ou center, start, end, top, bottom etc..

### Fundo dos Elementos
- **Alterando o Fundo dos Elementos:**
    - background-color: #blue,
    - background-image: url(’ ’),
    - background-size: linear-gradient (#red, #pink, #blue)
    - background-size: radial-gradient (#purple, #lightpink)
    - background-size: repeating-linear-gradient (to top, palevioletred 0 20px, lightpink 20px 40px)
        - **[projects.verou.me/css3patterns/](http://projects.verou.me/css3patterns/)**
        - Você pode colocar imagem em cima de imagem com
            - **background-image:** url(’../images/dio.png’), url(’../images/background-01.jpg’),
- **Redimensionando as imagens de Fundo dos Elementos:**
    - background-size: cover; - você dimenciona a imagem dentro do container lembrando ele não ultrapassará o limite do container pois estará dentro dele.
    - background-size: contain; - dimencionara a imagem de acordo com o container e se sobrar irá repetir de forma cortada.
    - background-size:; - poderá alterar a largura e altura.
    - background-size:; - colocar porcentagens.
    - background-size: 200px 100%, cover; - poderá dimensionar o background do container com a imagem de cima cover.
- **Repetição das Imagens de Fundo**
    - background-repeat:
        - repeat; - repetirá tanto no eixo x ou y.
        - repeat-x; - repetira somente horizontalmente x.
        - repeat-y; - repetira somente horizontalmente y.
        - space; - repetira com espaçamentos iguais entre as imagens.
        - round; - se repetira sem nenhum espaço e imagem cortada.
        - no-repeat; - aparecerá somente uma vez;
        - no-repeat round; - você pode mesclar para não repetir com outro nesse caso o round;
- **Posicionamento das  Imagens de Fundo**
    - background-position:
        - top;
        - right;
        - bottom;
        - left;
        - center;
        - px;
        - Combinações:
            - 20px 80%;
            - left top;
            - bottom 10px right 20px;
- **Propriedade Background Attachment**
    - background-attachment:
        - fixed; ficara fixo no container mas no scroll da pagina se moverá
        - scroll; ficara fixo no containe mas no scroll da pagina não terá efeito
        - local; ficara fixo no containe mas no scroll da pagina não terá efeito
- **Propriedade Background Origin**
    - background-box:
        - padding-box - o estilo da borda será interno a imagem
        - border-box - o estilo da borda será externo a imagem
        - content-box - o estilo da borda será para fora do padding
- **Propriedade Background  Clip**
    - background-clip:
        - padding-box - o estilo da borda será interno mas abaixo a cor não sera do container por ser dashed pegando o fundo do body e não do container
        - border-box - o fundo pegará o espaçamento interno ao contrario mencionado acima
        - content-box - o estilo da borda será para fora do padding e não pegará a estilização do container interno
        - -webkit-background-clip: text - estilizando o texto transparente (color-transparent) fara com que embaixo da letra sobressaia um estilo de imagem abaixo dela.
- **Propriedade Background Mesclagem**
    - background-blend-mode: os tipos de modificação de mesclagem de imagens alterando sua composição de cores como luminosity, saturation, hue etc.
- **Propriedade Background - tudo em uma única linha**
    - background: image position size repeat attachement origin clip color
    - Exemplo
        - background: url(”../imagens…”) end center repeat fixed padding-box border-box blue;

### Bordas
#### Tamanho da Borda
- border-style: solid;
- border-width: medium;
- border-width: thick;
- border-width: 10px 20px;

#### Estilo
- border-style:
    - dashed; - borda tracechada
    - double;; - dupla borda
    - Parecem botões precionados
        - groove:
        - ridge
        - inset
        - outset
    - border-style:
        - border-style: dotted dashed solid double;

#### Cor
- border-color:
    - total - black
    - acima e lateral - green yellow
    - cada lado uma cor - white blue black green

#### Propriedade Border
- border-bottom
- border-top
- etc…

#### Arredondando-os Cantos com a Propriedade Border Radius
- border-radius:
    - 20px - unico 1
    - 16px 10px - raio  1 2 1 2
    - 16px 10px 30px - raio 1 2 3 3
    - 16px 10px 30px 20px - 1 2 3 4

#### Propriedade Border Image Source
No proprio container em class=”exemplo” aonde colocara a imagem como borda você tem que estilizar:
- border: 10px solid
- border-image-source:
- url(’../images/border.png’)
No mesmo container mas com atributos seraparados agora id #=”exemplo” especifique

#### Propriedade Border Imagine Slice
- border-image-slice: números de corte
- border-image-slice: 169 fill ele estiga a imagem

#### Propriedade Border Imagine Width
- border-image-width: largura ou tamanho

#### Propriedade Border Imagine Repeat
- border-image-repeat: repetição

#### Propriedade Border Imagine Outset p1
- border-image-outset: Faz a borda se afastar de dentro para fora fazendo com que ela fique entre dentro e fora do container lembrando servira mais para figuras ou simplesmente linhas

#### Propriedade Border Imagine Outset p2
- border-image-outset: Além da borda você pode especificar o tamanhbo das laterais assim quando mencionar o outset, abaixo:
    - border-image-outset: url(’../images/border.png’ 169 / 10px 20px)

### Fontes
- **Serif** - Traços com prolongados
- **Sans-Serif** - Não tem os traços prolçongados
- **Display** - Traços desenhados de forma destacadas para chamar atenção
- **Handwriting** - Forma de escrita na mão
- **Monospace** - Letras igualmentes serapadas
Sites de fontes:
- [fonts.google.com](http://fonts.google.com/)
    - Formas de captura
        - No HEARD
        - No CSS

#### Personalizando
* {

   font-family: “Times New Roman”, “Arial”, “fantasy”;

}

#### Aplicando @Font-Face
- Com essa aplicação você terá a opção de escolher a font primeiro no local da máquina e se não houver ou achar a procura será feita na url
- E **bold** para font negrito
```html
@font-face{
	font-family: Roboto;
	src: local(), url("../fonts/Roboto-Regular.ttf");
	font-weight: bold;
}
```

#### Aplicando @import url(’ ’)
- Você pode direcionar os **CSS** em um **local especifico** para melhor organização
- Ou pode colocar no **LINK** no **HEARD** mas só vai funcionar naquela página em que houver

#### Aplicando Font-Size
- min - max
    - xx-small  x-small  small  medium  large  x-large xx-large

#### Aplicando Font-Style
- **font-style: normal**
- **font-style: italic**
- **font-style: oblique**
- etc

#### Font-Weight
- **font-weight:**
    - **900** - espessura da letra
    - **bold -** negrito
    - **bolder** - mais grosso que negrito

#### Aplicando Font-Variant
- **font-variant: small-caps** - o texto fica pequeno mas em caixa alta fazendo com que grifos sempre esteja de acordo com essa estilização mantendo o padrão indepedente do que o texto contiver.

#### Aplicando Font-Stretch
- Deixa a letra expandida de acordo com que queira uma forma parecido com letter-spacing ou word-spacing

#### Customizando a Altura da Linha com Line-Height
- Especifica a altura entre a linha que contenha o texto

#### Forma resumida
```html
**font**: italic small-caps bold 24px/2 Georgia
```

### Textos
#### text-transform:
- **capitalize** - inicio em maiusculo
- **uppercase** - tudo em maiusculo
- **lowercase** - tudo em minusculo
- **inherit** - herda o elemento pai

#### text-align:
- **right**
- **left**
- **center**
- **justify**

#### text-decoration:
- **underline;** abaixo
- **through;** meio
- **overline;** acima

#### **text-decoration-style:**
- **double;** - dupla linha
- **dashed;** - linha pontilhada
- **wavy;** linha ondulada pode ser combinada com line, acima, baixo…
- **text-decoration-color:** cor da linha
- **text-decoration-thickness:** espessura da linha

#### text-ident:
- **text-ident:** quantos de espaço para identação

#### letter-spancing: e word-spacing:
- **letter-spancing;** define espaço letra por letra
- **word-spacing;** define espaço por palavra em palavra
- **resumido**
    - Poderá usar as duas a seu favor

#### white-space:
- **nowrap;** não tem quebra de linha
- **pre;** se existir quebra de linha no comando ele respeitará e poderá ultrapassar o container, porém pouco utilizada pelo meu ver pois irá prejudicar futuramente a organização
- **pre-line;** quebra alinha em dois momentos;
- **pre-wrap;** deixa o espaço preenchido mesmo se houver só o espaço ignorando o container
- **break-spaces;** deixa o espaço preenchido mas faz a quebra de linha não ignorando o container

#### word-wrap:
- Ele tem inteligência em saber em qual caractere quebra a linha

#### word-break:
- **break-all;** ignora a palavra fazendo a quebra de linha mesmo se tiver na metade da palavra
- **keep-all;** a palavra ultrapassa o container

#### writing-mode:
- **horizontal-tb;** padrão
- **vertical-rl;** texto vertical a direita
- **vertical-lr;** texto vertical a esquerda

#### text-overflow:
- **hidden;** o texto se for muito extenso ele respeita o container e não aparece escondendo o texto, mas se você colocar scroll no eixo x por exemplo poderá visualizar o texto para ser  escondido.
- **ellipsis;** igual acima mas acrescentar os três pontinhos automaticamente
- **text-overflow:** ‘——’; acrescenta oque quiser como por exemplo os três pontinhos

### Sombras
- **lado/ lado/ opactidade / cor**
    - **box-shadow:** 10px 30px 5px #000;
- **inset - dentro**
    - box-shadow: inset 10px 10px 20px 7px blue;
- **Combinação de fora e dentro**
    - **box-shadow:** inset 10px 10px 20px 7px blue ****10px 30px 5px #000
- **filter: drop-shadow(10px 10px 5px gray)**
    - ele indentifica na imagem onde colocara a sombra é bom testar em imagens png ou jpg para ver se funciona

#### text-shadow:
- **text-shadow:** 10px 10px 5px purple
- **filter:** drop-shadow(10px 10px 5px gray)

### Outros
- **opacity: 0.5 -** dessa forma o conteúdo aplicado fica prejudicado mas transparênte
- **background-color: rgba(0, 0, 0, .5);** - essa é a forma mais indicada pois os contéudos não serão prejudicados
- Propriedade OverFlow:
    - **hidden;** escondera e ocultara o conteudo que é maior que o container
    - **scroll;** criará um scroll no conteúdo podendo navegar entre o container
    - **auto;** terá um valor automatico
    - **overflow-x** e **overflow-y;** terá scroll no eixo x ou y
- RESET
* {
	padding: 0;
	margin: 0;
	vertical-align: baseline;
	list-style: none;
	border: 0; 
}

// Fazem o RESET para resetar todos os estilos padrões de um
 navegador para assim estar estilizando e ser compativel com todos 
 navegadores possivelmente.

## Unidades de Medidas em CSS
### Unidades de Medidas Absolutas
Unidades de Medidas Absolutas não mudam seus valores de dispositivo para dispositivos, ou seja responsividade de desktop, notebook, ipad ou celulares. 
- **<integer>** - Valores inteiros e negativos
- **<number>** - Valores com inteiros, negativos e comvirgulas
- **<percentage>** - Fração de outro valor
- **<dimension>**
    - **<length>** - Distância (px; em; vw; in)
    - **<angle>** - Ângulos (deg; rad; grad; turn)
    - **<time>** - Tempo (s; ms)
    - **<resolution>** - Resolução para dispositivos (dpi; dpcm; dppx)]
- 
<img width="800" height="300" alt="unidades" src="https://github.com/user-attachments/assets/53f38344-c23a-4f3e-9299-885418d03f81" /><br>
Pixel é um quadrado (red, green, blue) de resolução, quanto mais nítido a imagem maior a resolução, pois terá mais quadrado dentro do pixel tornando a imagem nítida.

### Unidades de Medidas Relativas
Unidades de Medidas Relativas mudam seus valores, pois são calculadas com base em unidades já conhecidas de um **outro elemento.**

- **Porcentagem**
    - Faz referência utilizando com base no elemento pai
- **Unidade de Medida em**
    - Pega o tamanho do elemento pai em PX e converte para EM, nessa conversão ele multiplica o PX do elemento pai pois cada EM equivale ao dobro do elemento pai PX. E não para por ai, se o elemento tiver uma **“font-size: 2em”** ele duplicara o valor da fonte e a largura WIDTH como abaixo será duplicada. Dessa forma toda FONT tera o dobro de espaço.
<img width="450" height="300" alt="unidade de medida" src="https://github.com/user-attachments/assets/a4b15354-978b-4a20-aae3-8c31af39a550" />

        
- **Unidade de Medida rem**
    - Semelhante ao EM no entanto ele pegara o valor na raiz do **<html>** podendo fazer assim um root para criar sua própria cor, ou uma função que duplica o PX, e utilizando ela fica mais fácil para usar REM pois a unidade de medida REM é de melhor manuseio facilitando a responsividade.
- **Unidade de Medida rem e em**
    - HTML RAIZ Amarelo é = 8px + 8px = 16px = 2rem
        - Rosa 16px * 2 = 32px = 2em
            - Azul 32px * 200% = 64px
<img width="350" height="150" alt="font_size" src="https://github.com/user-attachments/assets/b3cf100e-7b4d-4dc5-b3f6-4b7558c1795b" />
    
    - HTML RAIZ Amarelo é = 16px + 16px = 32px = 2rem
        - Rosa 32px * 2 = 64px = 2em
            - Azul 200% = 64px
        - Rosa 32px * 2 = 64px = 2rem
<img width="425" height="225" alt="font_size_rem" src="https://github.com/user-attachments/assets/be065ba3-caf1-4c27-b63c-730bab756b12" />
<img width="800" height="450" alt="vantagens" src="https://github.com/user-attachments/assets/9a8e813e-2344-4259-9199-ac8e638ae905" />

Os trabalhos e projetos no mercado de trabalho usam mais o REM do que o EM pois temos mais controle nos resultados que nosso projeto vai ter na hora de aplicar os nossos valores.
<img width="800" height="350" alt="uso_rem" src="https://github.com/user-attachments/assets/fc169737-3c87-4f35-8bfa-7302cf8ae144" />

- **Viewports -**  é a unidade da área visível de uma página web variando de dispositivos a dispositivo, por exemplo em uma tela de celular de 365 a 812:
    - **width: 10vw** em uma área de **365px** de largura então teremos **36,5px**
    - **width: 10vh** em uma área de **812px** de altura então teremos **81,2px**
    - Outro exemplo abaixo usamos um container com os valores em porcentagens
        - **width: 50%** mantem as margens dentro do container indepentende do seu valor
        - **vw** ou **vh**: ignora as margins do container que estão inseridas
<img width="700" height="150" alt="vw_ou_vh" src="https://github.com/user-attachments/assets/d08b2160-2bf7-49a4-81be-fe4b7bdabaee" /><br>
        - **width: 10vmin** ou **width: 10vmin**<br>
           - minimo e maximo não tem oque falar em relação a isso<br>
- **Unidade de Medida ex e ch**<br>
    - **EX** - usa a altura do caracteres minúscula do caracteres **> x <** da fonte que está usando:
<img width="800" height="300" alt="ex" src="https://github.com/user-attachments/assets/2bb99899-18e6-43f2-ba3d-a24e9c598d98" />

- **CH** - usa a altura do caracteres minúscula do caracteres **> 0 <** da fonte que está usando:
<img width="800" height="350" alt="largura_letra" src="https://github.com/user-attachments/assets/c17913d2-2130-4fcd-baa3-a0412cb89bb3" />

- **Calculando Valores com CSS**
    - **(box-sizing: border-box) -** pega a mesma caracteristicas de tamanho do estilo box(container) do pai para “o filho” mas terá que ter o estilo nos dois blocos.

***

# Modulo 2 - Trabalhando com Layouts no CSS
## Posicionamentos e Exibição de Elementos com CSS
O HTML já vem com um DISPLAY PADRÃO em todos os ELEMENTOS por isso usamos * reset se quisermos RESETAR qualquer tipo que atrapalhe nosso desenvolvimento. Os mais comuns são:
### Propriedades Display
* **block -** Ocupa todo o espaço de WIDTH e empilhado um encima do outro, menos o elemento SPAN tendo que estilizar como BLOCK
* **inline -** Ocupa apenas a largura necessaria em relação ao seu conteúdo na ficando na MESMA LINHA
* **inline-block -** Pode definir a largura e altura de sua linha respeitando a quebra de linha ***flex-wrap: wrap*** . 1 figura
    * Podendo fazer um menu facilmente com links - 2 figura e 3 figura <br>
<img width="800" height="500" alt="block" src="https://github.com/user-attachments/assets/69fa7ff7-2c21-46af-9273-fc9a716c3eb0" /><br>
<img width="300" height="150" alt="menu" src="https://github.com/user-attachments/assets/547c6543-4524-4cc2-8559-935973e73cdf" /><br>
<img width="800" height="150" alt="nav" src="https://github.com/user-attachments/assets/aa4a78f7-7c20-4ffe-a7c4-6adc550a85ca" /><br>

* **display: none VS visibility: hidden**<br>
* **display: none** Esconde o elemento para quando for fazer responsividade dê para manejar a estrutura organizando para uma melhor visualização entre os dispositivos.<br>
* **visibility: hidden.** O elemento desaparece mais continua com sua estrutura ocupacional, porém somente em branco.<br>
<img width="800" height="350" alt="none_vs_visibility" src="https://github.com/user-attachments/assets/0de1079a-236c-43b6-bc4c-c125710b848e" /><br>

#### Alinhamento de Elementos Inline

* height: 30px;
* vertical-align: middle<br>
<img width="800" height="150" alt="alinhado" src="https://github.com/user-attachments/assets/f8282499-9e1f-431e-a266-8763db2ec633" /><br>

#### Flexbox VS Grid Layout

* display: flex-box uma forma de organização alinhando verticalmente ou horizontalmente<br>
<br><img width="500" height="300" alt="flexbox" src="https://github.com/user-attachments/assets/1a9e4161-f9a5-44c5-b543-89194f5cdafd" /><br>
* display: grid Trabalha em duas dimenções como grades onde podem ocupar diferentes tamanhos em um layoult.<br>
<img width="500" height="300" alt="grid_layout" src="https://github.com/user-attachments/assets/72d89f9e-a249-4bd5-bd06-7020343c1f27" /><br>

### Posicionando os Elementos
#### position: static
O posicionamento Static é o simplesmente o ato de modificar no HTML, se eles estiverem na ordem 1, 2 ,3 você manipulando o HTML na ordem 1, 3, 2 os elementos apareceram na ordem que é colocado ou modificado no HTML ou seja 1, 3, 2. Por isso o nome Static.

#### position: relative
Usando a propriedade relativa e a direção top, right, bottom, left você vai alterar o posicionamento passando por cima de outros elementos sem respeitar o layoult.

#### position: absolute
Usando essa forma de propriedade ele não respeitara o posicionamento dos outros elementos porque estando no absolute os elementos nem saberão que existe esse elemento. Ou seja ele ficara com a configuração e tomara a posição do elemento entretanto o elemento que ele esta enbaixo não sumira. Para ele respeitar o elemento PAI devemos colocar o position: relative, que tem como relação o seu FILHO com propriedade absolute, assim suas movimentações fiucaram só no conteiner elemento PAI. Assim o exemplo abaixo de um texto em uma imagem.
<img width="800" height="450" alt="absolute" src="https://github.com/user-attachments/assets/b77c79eb-8547-43a2-9e09-a8912c7621f6" />

#### position: fixed
Usando o position: fixed no elemento ele muda as propriedades existente e se aloca com as posições top, rigth, left, bottom etc.. em conjunto ou separadamente. Por que FIXED do português FIXAR ficando fixo ao ROLAR o SCROLL, podendo haver alterações de fixação  dependente ao HEIGTH altura da página usando o JavaScript.

#### position: sticky
- Com essa posição o elemento fixa na parte superior indepedente de onde esteja ao rolar o scroll para baixo ou seja, por exemplo:
    - Um elemento esta no ponto 50,50 ao rolar o scroll para baixo 50,150 ele ficará no topo não rolando com o scroll por isso “sticky” - “pegajoso” colado ao topo.

#### z-index: ‘number’
Com essa propriedade você mexe na profundidade de seus elementos podendo um ficar em cima do outro sem alterar seus dados. O valor padrão é “z-index: 0” em uma lista de containers com o valor padrão os elementos se juntaram como uma pilha de baralho, e ao inserir o valor “z-index: 1” em um dos elementos ele ficara no topo. No JavaScript esse elemento pode se tornar um botão e ao clicar em cima, como listas de pastas com conteúdo, ela automaticamente aparecerá no topo exibindo seu conteúdo. Lembrando não esquecer de usar o posicionamento left, rigth…<br>
<img width="300" height="300" alt="Export-a8aa6cdb-94cd-48e4-a75a-a44b1d07dcafUntitled_138" src="https://github.com/user-attachments/assets/1a1f6219-7ffe-4036-bc21-028c2a248b28" />
<img width="300" height="300" alt="Export-a8aa6cdb-94cd-48e4-a75a-a44b1d07dcafUntitled_139" src="https://github.com/user-attachments/assets/9ef8aa14-005f-48c3-acca-4ab06ecd8491" /><br>
<img width="320" height="550" alt="Export-a8aa6cdb-94cd-48e4-a75a-a44b1d07dcafUntitled_140" src="https://github.com/user-attachments/assets/7f72141b-9cc9-4367-b787-08e143dc234d" /><br>

## Trabalhando com Flex no CSS
### Os Eixos do Flexbox
#### Eixo principal (main axis) e Eixo transversal (cross axis)<br>
<img width="800" height="200" alt="image (16)" src="https://github.com/user-attachments/assets/5d35e81c-418c-4e97-8c8c-4b0ecfee71dc" /><br>
<img width="800" height="200" alt="image (17)" src="https://github.com/user-attachments/assets/a8826c89-6f7d-4032-892e-f0522644689d" /><br>
<img width="800" height="200" alt="image (18)" src="https://github.com/user-attachments/assets/644b48f1-2e03-4c4a-9772-2d14281ca71b" /><br>

`/* Horizontalmente (em linha) and perpendicular (atravessa) */
#container-01 { flex-direction: row;}
/* Verticalmente (em coluna) and eixo principal */
#container-02 {
flex-direction: column;
}`<br>

### Definindo a Direção do Flexbox com a Propriedades Flex-Direction
<img width="800" height="300" alt="image (19)" src="https://github.com/user-attachments/assets/b610d3c5-1c9d-4775-a79d-9946c24e266e" />

### Quebra de Linhas e Colunas com Flex-Wrap
Quebra de linhas para os elementos dentro do container que terá seu limite estilizado com responsividade para quando a janela diminuir ocorrer a quebra de linha dos elementos.

### Juntando a Propriedade Flex-Direction e Flex-Wrap
#### Flex-Direction

```/* container principal que esta os elementos 01 e 02 */
#container-00 {
	display: flex;
	flex-wrap: wrap-reserve;
}
```


```/* Itens ficam em direção em row mas respeitando o tamanho */
#container-01 {
	flex-direction: row;
}
/* Itens ficam em colunas mas no limite de altura 300px */
#container-02 { flex-direction: column; height: 300px;
}
```

#### Flex-Wrap
```/* container principal sem flex-wrap que esta os elementos 001 e 002 */
#container-000 { 
  display: flex; 
}
   /* Itens ficam igual ao 01 acima, mas sem flex-direction */
#container-001 {
  flex-flow: row wrap; 
}
   /* Itens ficam igual ao 02 acima sem flex-direction, mas no limite de altura 300px */ 
#container-002 { 
  flex-direction: column;
  flex-flow: column wrap-reverse; 
}
```

#### Entendendo Os Conceitos do Flexbox

##### Conceitos do flexbox (Flexible Box Module)
Posiciona os elementos dentro de um container de maneira fácil e eficiente de organiza-los, mesmo se o elemento for dinâmico.

``` .container-01 {
	display: flex; /* Pula o container 1 para baixo de 2*/
}
.container-02 {
	display: inline-flex; /* Continua o container 1 e 2 na mesma linha */
}
```
<img width="500" height="150" alt="image (20)" src="https://github.com/user-attachments/assets/3dd150d2-1c9b-4ecf-93ff-c3c3ef5a156c" /><br>

##### Alinhando os Elementos no Eixo Principal com Justify-Content
<img width="500" height="300" alt="image (21)" src="https://github.com/user-attachments/assets/41d9fd71-5532-4abc-86bd-21a8630879bb" /><br>

##### Alinhamento de Elementos no Eixo Transversal com Align-Items
<img width="500" height="300" alt="image (22)" src="https://github.com/user-attachments/assets/0ab61b9d-668a-4c7e-bea0-a65ec3aa1e39" />

##### Alinhando as Linhas no Container com Align-Content
Tem a capacidade de alinhar os itens dentro do container de uma só vez <br>
<img width="800" height="300" alt="image (22)" src="https://github.com/user-attachments/assets/f143d1fe-c978-4bf8-8efe-957ce0c9623a" /><br>

##### Controlando os Espaços entre Itens com Gap

```/* 
A propriedade gap só é ativada no container pai quando o
 display: flex for ativado antes 
*/
.container-principal {
	background: #black;
	margin: 20px;
	width: 300px;
	height: 250px;
	padding: 10px;
	display: flex;
	flex-wrap: wrap;
	/* gap: linha coluna */
	gap: 30px 20px;
}
.item {
	background: #green;
}
/* Itens em linhas */
container-01 {
	flex-direction: row;
}
/* Itens em colunas */
container-02 {
	flex-direction: column;
}
```
 
#### Ordenando os Itens com a Propriedade Order

```/*
  Como veremos na lista do container PAI .ITEM devemos mencionar a quantidade de ORDER: 10.
*/
.item {
	padding: 8px;
	background: #yellow;
	order: 10;
	}
	
		/* Aqui ORDERNA o 'item-04' no lugar de 1 */
	.item-04 {
			order: 1;
	}
```

<img width="300" height="150" alt="image (24)" src="https://github.com/user-attachments/assets/713a470a-40a9-440e-a517-66f6aaab8e10" />

#### Propriedade Flex-Grow
Apesar de pensar que a propriedade flex-grow formaria um espaçamento igual, mas somente quando houver a quantia de letras iguais abaixo na segunda imagem não ficaria assim.<br>
<img width="350" height="60" alt="image (25)" src="https://github.com/user-attachments/assets/afe36574-1b2c-4b21-91be-11bce843a535" />
<img width="350" height="60" alt="image (26)" src="https://github.com/user-attachments/assets/f6938eb7-ffc3-4b41-9199-e7eefbd2ffb3" />

```.container {
	background: #blueviolet;
	padding: 10px;
	margin-bottom: 20px;
	height: 200px;	
	/* flex container props */
	display: flex;
	align-items: flex-start;
	gap: 10px;
}
.item {
	background: #yellow;
	/*
		Usando flex-grow para ficar um espaçamento bom o suficiente para leitura
	*/
	flex-grow: 1;
}
``` 

<img width="400" height="70" alt="image (27)" src="https://github.com/user-attachments/assets/351c8e3b-e02d-422b-8011-4a43f194fd95" />
<img width="400" height="70" alt="image (28)" src="https://github.com/user-attachments/assets/164eff7c-802e-418d-bc2a-dc0de8c74d6a" />

```.item {
	background: #yellow;
	/*
		Usando o numero maior que 1 ele daria um espaçamento DOBRADO em relação
		 ao menor ou TRIPLO se colocar o NÚMERO 3 somente se houver espaço no 
		 container PAI
	*/
	flex-grow: 2;
}
```

<img width="500" height="70" alt="image (29)" src="https://github.com/user-attachments/assets/6fbba018-b440-4a02-88fb-1fbba34a096d" /><br>
<img width="500" height="70" alt="image (16)" src="https://github.com/user-attachments/assets/be492ce2-6be5-45d4-8f94-20b6edafdeaa" /><br>
<img width="145" height="300" alt="image (31)" src="https://github.com/user-attachments/assets/46ba512c-5225-4fd3-80b7-f40705f37bbe" />
<img width="100" height="300" alt="image (32)" src="https://github.com/user-attachments/assets/28255662-496d-4ccd-a4ab-1631eb16ac04" />

```/*
	Espaçamento em colunas 
*/
.container {
	flex-direction: column;
}

.item {
	background: #yellow;
	flex-grow: 2;
}
``` 

#### Propriedade Flex-Shrik

A propriedade **Flex-Shrink** pode fazer com que o elemento **FILHO** possa caber no elemento **PAI** diminuindo assim a janela tornando o site responsivo, pode atribuir valores de tamanho com suas definidas propriedades de cada uma.

- **flex-shrik: 5**

- **flex-shrik: 3**

Se a propriedade tiver: 
- **min-width: 30px**

Ele respeitará essa medida mesmo se o elemento **PAI** for pequeno ultrapassando assim seu container.
<img width="500" height="500" alt="image (33)" src="https://github.com/user-attachments/assets/eea02163-09b4-4ba8-8779-51347c3c88ae" />

#### Propriedade Flex-Basis
<img width="500" height="500" alt="image (34)" src="https://github.com/user-attachments/assets/274696f8-3730-4291-ba28-e6e3bcf6511e" /><br>
- AUTO - Valor padrão
    
Essa propriedade pode ter um valor absoluto ou relativo você atribui nela o valor inicial:
- 50% - Metade do container
- 500px - Valor com precisão

flex-direction:
- column;
- row;

#### **Flex-Basis: distribuição do espaço**

Flex-Basis: 0; 

- espaço não será considerado

Flex-Basis: 1; 

- espaço será distribuído

##### **Com - Flex-direction: row**

Ele respeitara somente no item o máximo e não a largura **width**

- **max-width:** 100px;

<img width="800" height="400" alt="image (35)" src="https://github.com/user-attachments/assets/513d0632-32e2-46f9-b29c-80a842ab89a7" />

#### **Flex-basis no ITEM do elemento PAI**

- **flex-basis: max-content** - respeita o tamanho da maior frase do item
- **flex-basis: min-content** - respeita o tamanho da menor frase do item

#### Shorthand Flex

Com as propriedades

- **text-align: center;**
- **flex: 1;**

Os itens mantém o mesmo tamanho dependendo do item 1

<img width="800" height="500" alt="image (36)" src="https://github.com/user-attachments/assets/162864d3-5406-44cd-af27-f8fb057b8780" />

```.container {
	background: #blueviolet;
	padding: 10px;
	margin-bottom: 20px;
	width: 300px;
	height: 200px;
/* flex container props */
	display: flex
	flex-direction: row;
	align-items: flex-start;
	gap: 10px;
}

#container-1 {
	flex-direction: column;
}

.item {
	background: #yellow;
	text-align: center;
	flex: 1;
}

.tem-02 {
	align-self: flex-end;
} 
``` 

<img width="400" height="600" alt="image (37)" src="https://github.com/user-attachments/assets/064a4539-0d65-401c-b8a8-d63a111b8cb8" />

### Dominando Grid Layouts no CSS

#### Entendendo os conceitos do Grid Layout

CSS Grid é um recurso que permite construir layouts baseados em grades bidimensionais, em duas dimensões (linha e coluna), dividindo a página em regiões e definindo onde cada elemento deve ficar. <br>
<img width="600" height="600" alt="image (17)" src="https://github.com/user-attachments/assets/9fb36e34-bba5-48a7-b3f8-585758342c0a" />

#### Nomenclaturas do Grid

<img width="600" height="400" alt="image (16)" src="https://github.com/user-attachments/assets/80a3bbad-736c-4882-b0cb-39c6fb407b35" /> <br> 

Pode-se usar o elemento display-flex no elemento-pai e no elemento a dentro o grid item, portanto misturando os dois o display-flex, linhas, podendo mudar o grid-item a  esquerda, centro ou direita. <br>
<img width="480" height="300" alt="image (18)" src="https://github.com/user-attachments/assets/f6a94666-ace1-4824-ba06-a929ee3046f0" />

Abaixo dois exemplos que funciona o grid. Diferente do flex que é só em linha, no grid é linha e coluna.
Column Gap e Row Gap. Cada quadrado é chamdo de **grid cell (célula)** <br>
<img width="480" height="300" alt="image (19)" src="https://github.com/user-attachments/assets/558aa71c-a45a-41e8-8b0c-399a86dfefff" />

#### Adicionando colunas e linhas ao Grid

``` /* No container */
display: grid;
grid-template-columns: 200px 300px 100px;
/* Os itens são coloridos, não vou menciona-los */
````

<img width="800" height="100" alt="image (20)" src="https://github.com/user-attachments/assets/fd08a9c1-7f9d-4230-936c-4f10c2168227" />

``` /* No container */
display: grid;
grid-template-columns: 2fr 1fr 1fr 1fr;
grid-template-rows: 300px 200px
/* Os itens são coloridos,
 não vou menciona-los */
```
<img width="600" height="500" alt="image (21)" src="https://github.com/user-attachments/assets/2d2c0b2b-0072-458e-aa12-5ef6444c2db1" />

``` /* No container */
display: grid;
grid-template-columns: repeat(3, 1fr 2fr);
grid-template-rows: repeat(2, 1fr);
/* Os itens são coloridos, 
não vou menciona-los */
``` 
<img width="600" height="500" alt="image (22)" src="https://github.com/user-attachments/assets/2000c20f-ceaf-421f-901b-e9bba2f0586a" />

#### Função repeat: outros valores

<img width="700" height="400" alt="image (23)" src="https://github.com/user-attachments/assets/18aabd46-1a40-4c40-ac73-33400f272fcd" />

#### Grid implícito e explícito

No grid automatico ele preenche em seu container os elementos dentro de acordo com o que sobra do tamanho do container
<img width="400" height="250" alt="image (24)" src="https://github.com/user-attachments/assets/ce9d8ba5-c13b-4494-bbd4-347b4453ff4f" />
<img width="600" height="600" alt="image (25)" src="https://github.com/user-attachments/assets/b0265605-53f2-4cf6-ad6e-4e102f660504" />
Quando define-se as colunas e linhas através das propriedades das propriedades grid-template-columns e grid-template-rows, estamos criando um grid explícito.
Mas, se os itens não couberem, o grid colocará um item fora desse grid que definimos, criando o que chamamos de grid implícito.
<img width="800" height="450" alt="image (26)" src="https://github.com/user-attachments/assets/e91fc824-f551-45ba-aeb7-1d5f2a6b20a5" />

#### Definindo o tamanho mínimo e máximo das faixas

Auto é a definição que não atrapalha no seu desenvolvimento caso tenha muitos elementos para estilizar, mas se querer uma altura com scroll definido terá que além disso procurar outra forma para esconder o conteudo e definir seu scroll, ou definir como minmax !

<img width="800" height="180" alt="image (27)" src="https://github.com/user-attachments/assets/c1c7df48-00df-4a00-8333-019ec7a29bc3" />

<img width="800" height="300" alt="image (29)" src="https://github.com/user-attachments/assets/cdceb757-a0d4-4e6a-90fd-9182e00fba29" />

<img width="800" height="400" alt="image (30)" src="https://github.com/user-attachments/assets/8daca814-5428-4247-8276-3f42b60e056b" />

``` **.container** {
**display:** **grid;**
**grid-template-columns: minmax(50px, 100px) minmax(200px, 300px)**
}
``` 

#### Alocando os itens do Grid nas posições específicas

<img width="800" height="250" alt="image (31)" src="https://github.com/user-attachments/assets/dd979cf7-acb5-49ba-a9c1-08c23060087a" />

<img width="800" height="300" alt="image (32)" src="https://github.com/user-attachments/assets/9e962d81-8160-4e6a-8468-075838ec8ebb" />

Manipulação de alocação de linhas e colunas, abaixo vemos que o centro ocupa 5 colunas e as laterais 2 e o conteúdo é alocado aonde deseja!

<img width="800" height="450" alt="image (33)" src="https://github.com/user-attachments/assets/dd9b6cc6-6fe8-4e2a-8a6f-5ae6059b92f6" />

<img width="800" height="380" alt="image (34)" src="https://github.com/user-attachments/assets/1b1ad442-4c04-41e7-85fc-ec3b7adb6467" />

#### Areas do Grid

##### Shorthand de outras propriedades

Através da propriedade grid-area, nós conseguimos definir os valores das propriedades grid-row-start, grid-row-end, grid-column-start e grid-column-end de uma só vez.<br>
<img width="800" height="380" alt="image (35)" src="https://github.com/user-attachments/assets/1ce67737-e919-412e-ae71-ed649455299b" />

<img width="800" height="380" alt="image (36)" src="https://github.com/user-attachments/assets/d7d92afd-fa8d-487f-b7f6-c2f606fd8c24" />

<img width="800" height="450" alt="image (37)" src="https://github.com/user-attachments/assets/a6491ab9-daaa-496f-a8f8-6b2e7e0afd5a" />

<img width="800" height="450" alt="image (38)" src="https://github.com/user-attachments/assets/a7698f55-f448-4fe5-a04c-ed95f8117e50" />

#### Shorthand grid-template
<img width="400" height="350" alt="image (16)" src="https://github.com/user-attachments/assets/7aa1ceef-d539-45fd-8df3-913be79d3c1e" />
<img width="400" height="350" alt="image (17)" src="https://github.com/user-attachments/assets/4f1385fe-17de-465f-9595-07088724f9a4" />
<img width="400" height="350" alt="image (18)" src="https://github.com/user-attachments/assets/14e36fc5-45cc-49c1-a37f-d0adf04df587" />
<img width="400" height="350" alt="image (19)" src="https://github.com/user-attachments/assets/0d7ad00d-cc68-408d-aefb-6ae8a9b26144" />
<img width="400" height="350" alt="image (20)" src="https://github.com/user-attachments/assets/b33df4ce-76f1-42c8-a750-c0dcef326235" />
<img width="400" height="350" alt="image (21)" src="https://github.com/user-attachments/assets/fcc94065-63e3-44c9-a4e6-21da7393e8d0" />
<img width="400" height="350" alt="image (22)" src="https://github.com/user-attachments/assets/e53c4eff-d687-4215-ad99-7f5fa8a0575b" />
<br>

```body {
display: grid;
grid-template:
	"header header header header" 200px
	"main main . sidebar" 200px
	"footer footer footer footer" 200px;
}
```
<img width="800" height="500" alt="image (23)" src="https://github.com/user-attachments/assets/e3bfa3e8-6006-4ce2-8219-03ae87fbacc1" />

#### RESUMO do Alinhamento itens com justify-items e align-items

<img width="800" height="500" alt="image (24)" src="https://github.com/user-attachments/assets/c7fe1683-9494-444d-8528-0b774d510f37" />
<img width="800" height="500" alt="image (25)" src="https://github.com/user-attachments/assets/7f76c314-7229-47cf-b67a-21f918fb99a5" />

#### Alinhando os itens da linha e coluna com place-items

##### place-items

É uma forma de alinhar resumidamente  justify-items e align-items usando START, END CENTER, STRETCH <br>
<img width="800" height="500" alt="image (26)" src="https://github.com/user-attachments/assets/255bab3c-9b73-4c9f-ac5e-28029b93e19b" />

#### Alinhando o conteúdo do Grid com justify-content e align-content
Alinha conteúdos e não itens de um container

##### justify-content alinha colunas

<img width="800" height="500" alt="image (27)" src="https://github.com/user-attachments/assets/01ce49a7-7081-404c-b40e-0b8cbbd09537" />

##### aling-content alinha rows

<img width="800" height="500" alt="image (28)" src="https://github.com/user-attachments/assets/e8c85906-5a2f-4202-89e9-13373c90503f" />

##### RESUMO do alinhamento do conteúdo do Grid horizontalmente e verticalmente com place-content

``` place-items: center;
place-content: space-evenly space-between
``` 
<img width="800" height="500" alt="image (29)" src="https://github.com/user-attachments/assets/5e52ada4-6105-4a73-a98f-eabb7c458bac" />

##### Alinhando itens específicos com justify-self e align-self
<img width="800" height="500" alt="image (30)" src="https://github.com/user-attachments/assets/44f9be23-a7a7-412f-b067-3b7718938203" />
<img width="800" height="500" alt="image (31)" src="https://github.com/user-attachments/assets/31e2c34e-b2fb-474b-92e3-e945d926b33f" />

##### RESUMO do alinhamento dos itens específicos horizontalmente e vertificalmente com place-self
<img width="800" height="400" alt="image (32)" src="https://github.com/user-attachments/assets/32d5f2e1-1586-424c-85be-1b00354f6479" />

#### RESUMO Dominando GRID LAYOUTS no CSS
<img width="1000" height="2000" alt="bef13964-6ed2-4941-89ce-188b77e4f4f0" src="https://github.com/user-attachments/assets/6dbea13b-e94f-488f-8250-24dc67c2f253" />

[(https://cssgridgarden.com/)](https://cssgridgarden.com/)<br>
[https://www.w3schools.com/css/css_grid.asp](https://www.w3schools.com/css/css_grid.asp)<br>
[https://css-tricks.com/complete-guide-css-grid-layout/](https://css-tricks.com/complete-guide-css-grid-layout/)<br>
[https://developer.mozilla.org/pt-BR/docs/Web/CSS/Guides/Grid_layout](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Guides/Grid_layout)<br>

***

# Modulo 3 - Refinando os Estilos CSS das Nossas Páginas

## Pseudo Elementos e Pseudo Classes

Serve para adicionar ( objeto/imagem ) chamado pseudo elemento extra utilizando somente o CSS

### Pseudo-elementos

#### first-letter
Serve para modificar na primeira linha de um elemento sua primeira letra como se traduz first-letter
<img width="800" height="600" alt="image (16)" src="https://github.com/user-attachments/assets/e181f869-5c49-4018-af0d-4e7d821fb1f4" />

#### first-line
Serve para modificar a primeira linha de um elemento como se traduz first-line
<img width="800" height="450" alt="image (17)" src="https://github.com/user-attachments/assets/65ae9c9c-0fb9-42fb-85d4-f5805a0be333" />

#### backdrop
Estiliza o plano de fundo de elementos em modo de tela cheia, como dialog ou video.
<img width="800" height="500" alt="image (18)" src="https://github.com/user-attachments/assets/238aa26b-e03b-43b6-96ea-1404484296aa" />
<img width="400" height="350" alt="image (19)" src="https://github.com/user-attachments/assets/9c9b8855-41da-4118-b996-b4f340db90b9" />
<img width="400" height="350" alt="image (20)" src="https://github.com/user-attachments/assets/465fda03-6ebc-49d7-8325-7ca775b3a9de" />

#### marker
Permite estilizar os tópicos ou números de uma lista ( li ) ou então a flecha de um elemento summary
<img width="800" height="300" alt="image (21)" src="https://github.com/user-attachments/assets/dce6a388-7c12-4ce2-840a-66f5181810da" />

#### place-holder
Um placeholder é uma dica para ajudar no preenchimento de algum campo de formulário.
Serve como dica e não substitue o nome do input como abaixo em NOME e SENHA.<br>
<img width="900" height="500" alt="image (22)" src="https://github.com/user-attachments/assets/0cf24271-e64d-4056-b317-13c55f5d2a8a" />
<img width="900" height="300" alt="image (23)" src="https://github.com/user-attachments/assets/ceadb756-988d-4975-b1cf-35eea40fc5a5" />

#### selection
Permite estilizar a seleção de textos no navegador e quando passa o mouse em cima selecionando o texto.
<img width="800" height="350" alt="image (24)" src="https://github.com/user-attachments/assets/d9d7ade3-bc56-4149-8893-6b55c447f475" />

#### file-selection-button
Estiliza o botão escolher arquivo!<br>
<img width="800" height="300" alt="image (25)" src="https://github.com/user-attachments/assets/576ab6c5-a5ec-42a9-a538-bafd5e1bff48" />
<img width="800" height="200" alt="image (26)" src="https://github.com/user-attachments/assets/29f6ff64-1c90-4769-80c2-6dd3396b6a99" />

#### before e after
Criar elementos de forma dinamica antes ou depois
<img width="800" height="300" alt="image (27)" src="https://github.com/user-attachments/assets/fd53c917-cff2-469e-9380-967789600eaa" /><br>
USANDO BEFORE PARA OUTROS FINS COMO SOMBREAMENTO<br>
overflow: hidden; para esconder rebarbas dos cantos da imagem

<img width="800" height="350" alt="image (28)" src="https://github.com/user-attachments/assets/2e3d2f04-f458-4e92-8e11-a792545754b5" />

### Pseudo-classes
#### hover
Faz alterar as propriedades ao passar o mouse em cima do elemento
<img width="800" height="400" alt="image (29)" src="https://github.com/user-attachments/assets/d3ccc664-a97f-4961-b575-ee27dcfbf4b0" /><br>
DiCA USAR:
cursor: pointer;

#### active
O estado ativo de um elemento é quando você esta interagindo com ele, como segurar o botão direito do mouse sobre ele e segura!<br>
<img width="800" height="400" alt="image (30)" src="https://github.com/user-attachments/assets/118f7c17-224c-4b32-97a7-2fb219d44c54" />

#### focus
<img width="800" height="400" alt="image (31)" src="https://github.com/user-attachments/assets/5d92450c-60ec-4ce3-a7fe-61faba3dc7be" />

#### target
Faz com que a pagina desce ao texto selecionado pelo id quando tem muito conteúdo e quer uma coisa rápida e pratica, podendo ate estilizar o conteúdo ao ser direcionado<br>
<img width="800" height="400" alt="image (32)" src="https://github.com/user-attachments/assets/751512bf-cbc1-4ad2-be1c-b921245d4f1c" />

#### enable e disabled
<img width="800" height="400" alt="image (33)" src="https://github.com/user-attachments/assets/119d6dfc-58cb-43da-b337-76c00e965ca4" />

#### link e visited
<img width="800" height="400" alt="image (34)" src="https://github.com/user-attachments/assets/6928d49d-7621-4964-b8da-28b8ff1e35fa" />

#### place-holder-shown
<img width="800" height="225" alt="image (35)" src="https://github.com/user-attachments/assets/a2ec63dd-70c5-4b98-be03-2ea9e5810d95" />

#### Checked e indeterminate
<img width="800" height="300" alt="image (36)" src="https://github.com/user-attachments/assets/f4cd72f6-cb27-4600-978e-5b2b2b8a127a" />
<img width="800" height="280" alt="image (37)" src="https://github.com/user-attachments/assets/90005274-4e64-40c9-b697-4187c02c87a3" />
<img width="800" height="200" alt="image (38)" src="https://github.com/user-attachments/assets/c01d3094-fc41-4020-9aa6-7366fba60fe7" />
<img width="800" height="150" alt="image (39)" src="https://github.com/user-attachments/assets/ebef992d-40fd-492f-8a04-0aa4b2f66163" />

#### valid e invalid, in-range e out-ofrange
<img width="800" height="450" alt="image (40)" src="https://github.com/user-attachments/assets/ff00eead-0e01-4f39-b8d7-2850062e3f3b" />
<img width="800" height="600" alt="image (41)" src="https://github.com/user-attachments/assets/3de01ddd-521c-4685-95ae-0f1c7e0267f1" />

#### required e optional
<img width="800" height="480" alt="image (42)" src="https://github.com/user-attachments/assets/f14a4abc-7cd4-4537-85d5-c491a5d6add8" />

- min e max = não tem oque dizer
- pattern=[a-z]+ = vocabulario

Comando invalido abaixo mostrado com span
 
```<span class=”error”> Valor inválido.</span>
``` 

<img width="350" height="400" alt="image (43)" src="https://github.com/user-attachments/assets/59b0aad8-738e-48e9-8fe8-b11ff17c3ee1" />
<img width="800" height="400" alt="image (44)" src="https://github.com/user-attachments/assets/65bef746-a6f1-4f31-84e5-28373f93cbff" />

#### autofill
Uma pseudoclasse como essa conseguimos perceber que um dado da tabela foi preenchida automaticamente
<img width="800" height="325" alt="image (45)" src="https://github.com/user-attachments/assets/707c6274-7a0b-4c37-a43c-23534469622b" />

#### root
A pasta raiz do HTML é o ROOT onde podemos alterar umas variações de valores CSS
<img width="800" height="325" alt="image (46)" src="https://github.com/user-attachments/assets/53df2e1b-ef4a-49f9-8c34-440f9df44b24" />

#### nth-child e nth-of-type
Se expressarmos uma tag a seguir uma ordem de tags filhos selecionamos uma variação sem depender de classes ou ids para não sobrecarregar a pagina.

- **nth-child  tag (ordem)**

- **nth-of-type  tag (ordem)**

- **even (pares)**

- **odd (impares)**

<img width="800" height="220" alt="image (16)" src="https://github.com/user-attachments/assets/0ced8cb7-276c-4433-b2de-bfcec8034aae" />
<img width="800" height="400" alt="image (17)" src="https://github.com/user-attachments/assets/41d64b8c-b905-464e-acc6-c22391094bc0" /><br>
- li : nth-child (3n+1) { }
- em cada 1 é estilizado e dois não são posteriormente
<img width="800" height="400" alt="image (18)" src="https://github.com/user-attachments/assets/51c5e9a0-a602-477b-9b20-050e737f5260" />

#### first-of-type e last-of-type

**first-of-types**
- Os primeiros elementos tipos de tags

**last-of-types**
- Os ultimos tipos de tags

<img width="800" height="350" alt="image (19)" src="https://github.com/user-attachments/assets/859049bc-af36-4ff9-af50-39648f692072" />
<img width="800" height="350" alt="image (20)" src="https://github.com/user-attachments/assets/cfcd1454-95b7-4df3-97bd-d649eb326890" />

#### nth-last-child e nth-last-of-type

**nth-last-child** - pega o primeiro elemento filho de baixo para cima ou seja do ultimo 
**nth-last-of-type** - pega o primeiro tipo de baixo para cima ou seja do ultimo

<img width="900" height="450" alt="image (21)" src="https://github.com/user-attachments/assets/206c785b-7ef1-42cc-8d66-63750cf9cbb9" />

#### only-child
Aplicado apenas a um filho sendo único
<img width="900" height="450" alt="image (22)" src="https://github.com/user-attachments/assets/399efeb1-51c4-460f-8ad9-6c48d783f610" />

#### only-of-type
Aplica a apenas a um único de tipo de elemento entre varios outro
<img width="900" height="450" alt="image (23)" src="https://github.com/user-attachments/assets/1c7de1fb-42d6-4e04-8cbd-a42813df160d" />

#### empty
É aplicado para indentificar areas vazias em todo tipo de elemento
<img width="900" height="350" alt="image (24)" src="https://github.com/user-attachments/assets/baf4bf66-a919-4929-bd98-cddfe713a194" />

#### is
Aplicado a vários elemento de forma performatica resumindo em azul
<img width="900" height="500" alt="image (25)" src="https://github.com/user-attachments/assets/aa5d09a9-961a-4c9a-8903-4bd290a1388e" />
<img width="900" height="510" alt="image (26)" src="https://github.com/user-attachments/assets/3e0f3243-47bc-4357-858e-19ffff10a0ec" />

#### where
Where é usado em casos que não haja uma definição forte para ser estilizado como vemos mesmo sendo usado o where a forma mais forte de estilização foi vermelho e não rosa<br>
<img width="900" height="220" alt="image (27)" src="https://github.com/user-attachments/assets/ccc678e1-ff64-455c-a70e-f92992aa2aca" />

#### not
Not é uma forma de estilizar somente algo especifico como class, id ou tag em areas que são dificeis de seguir um caminho
<img width="900" height="240" alt="image (28)" src="https://github.com/user-attachments/assets/e8cd1a4b-0ff9-4b99-8517-bb0d42625a68" />
<img width="900" height="350" alt="image (29)" src="https://github.com/user-attachments/assets/41fec56c-69a2-477c-a626-85d6fa39ce3d" />

#### has
Serve para estilizar e torna-lo como elemento pai mudando totalmente a forma de estrutura abaixo você usa has ou seja a que estiver com a estilização.
<img width="900" height="450" alt="image (31)" src="https://github.com/user-attachments/assets/f8de4a99-d27f-4d6d-9d5c-bb5e489b316a" /><br>
Usando a logica não estilizar o elemento que has “tenha” figuration<br>
<img width="900" height="450" alt="image (32)" src="https://github.com/user-attachments/assets/08ff540a-e914-48ed-9cc5-403ee00a87be" />

### Transições Animações

#### Transformações 2D

##### translate()
Faz mover imagens 2D usando eixos ( x, y ) com isso dá para animar e mover objetos em tela com hover usando o mouse ou outro tipo de gatilho.
<img width="800" height="450" alt="image (33)" src="https://github.com/user-attachments/assets/2d12c065-7f14-4fb4-9603-278ac908cbff" />

##### rotate()
Como o nome diz rotaciona o elemento<br>
<img width="800" height="450" alt="image (34)" src="https://github.com/user-attachments/assets/c8711848-9704-46e4-9624-9d3ccfcb0a19" />

##### rotateX() rotateY()
Rotaciona tanto no eixo X e Y negativamente ou positivamente
<img width="800" height="400" alt="image (35)" src="https://github.com/user-attachments/assets/8cc4af2f-e018-4948-8736-b6ed977fa3d5" />

##### scale()
Multiplica a imagem de altura e largura de acordo com a escala, não só multiplica como subtrai ou acrescenta etc.
<img width="800" height="400" alt="image (36)" src="https://github.com/user-attachments/assets/8a40ac2e-f38e-44c8-bd75-9b984a3ab19a" />

##### skew()
Causa uma torção em imagem podendo fazer um efeito de espelhamento contorcendo e inclinando podendo ser aplicado tanto no eixo X e Y quanto em ambos
<img width="800" height="400" alt="image (37)" src="https://github.com/user-attachments/assets/6c458db5-2525-42e2-8460-7e20084e62f9" />

##### matrix()
Envolve todas as anteriores em uma só !
Ferramentas https://angrytools.com/
<img width="800" height="400" alt="image (38)" src="https://github.com/user-attachments/assets/3324b64b-54fb-49be-ae10-a506584d6e02" />

#### Transformações 3D
##### Perspectiva
Com perpectiva aplicada você dá uma ilusão de dimensionamento sendo capaz de transformar um ambiente 2d em 3d de forma que cada elemento se interaja de acordo com seu objetivo<br>
<img width="800" height="400" alt="image (39)" src="https://github.com/user-attachments/assets/49c1c215-326c-4137-9d47-0486ad255731" />
<img width="900" height="400" alt="image (40)" src="https://github.com/user-attachments/assets/31cb52c3-756f-40ac-96dd-ce784ec3bea5" />
<img width="900" height="400" alt="image (41)" src="https://github.com/user-attachments/assets/d4ff97a8-25c1-4cce-b079-d8c1e7b8ac34" />
<img width="900" height="400" alt="image (42)" src="https://github.com/user-attachments/assets/9a695b05-8739-4883-bc58-a747b4cd0702" /><br>
Com perspective-origin: center top; você vê ao centro e topo.
<img width="900" height="400" alt="image (43)" src="https://github.com/user-attachments/assets/556ba6e0-7532-4477-a2f7-d33553a653f1" />

#### Rotacionando e movendo elementos no eixo Z
##### transform: translatez(200px)
Dá Zoom ao elemento no eixo Z ou seja chega mais perto.
<img width="800" height="400" alt="image (44)" src="https://github.com/user-attachments/assets/01defe24-32e6-4786-b20f-f6b28e63f69d" />
<img width="800" height="200" alt="image (45)" src="https://github.com/user-attachments/assets/71228c96-1728-45a1-880f-b980a9c58f93" />
<img width="900" height="500" alt="image (46)" src="https://github.com/user-attachments/assets/64d62214-34bb-4c8d-8f7d-f4e10417259b" />

#### Escalando elementos de forma tridimensional
<img width="900" height="400" alt="image (47)" src="https://github.com/user-attachments/assets/cac9b6d4-1dc9-49e5-b148-b1404734210e" />

#### transform-origin
[https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform-origin(https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform-origin)]

Transformação rotate com escala <br>
<img width="700" height="250" alt="image (48)" src="https://github.com/user-attachments/assets/2e20f863-e4b1-41c2-bfa1-7665bf0e078b" />
<img width="800" height="400" alt="image (49)" src="https://github.com/user-attachments/assets/ea03fafe-476b-4a76-9f1f-6b62a97dbbc3" />

#### transform-style
Faz com que preserve o estilo de transformação de sua forma em 3d
<img width="800" height="400" alt="image (50)" src="https://github.com/user-attachments/assets/ae01bcaf-84cb-4ddf-a3ad-f2bc3da2304c" />

#### Matrix3d
[https://ramlmn.github.io/visualizing-matrix3d/ (https://ramlmn.github.io/visualizing-matrix3d/)]
Varias formas ao ser alterado em um ambiente tridimensional

#### backface-visibility
Rotação ao eixo 3d em determinado grau<br>
<img width="800" height="400" alt="image (51)" src="https://github.com/user-attachments/assets/c24dc5c5-6222-45e5-bebc-e3ba1ce6ca22" />

### Animações

#### Transições
transition-duration: 2.5s; dá noção de tempo a cada animação que você queira animar <br>
<img width="346" height="225" alt="image (17)" src="https://github.com/user-attachments/assets/bcdcb789-9cf6-4490-a9e0-e5ec125d9111" />
<img width="425" height="240" alt="image (16)" src="https://github.com/user-attachments/assets/8404e533-18ca-4d7d-968a-d45d97334388" /> <br>

Animações cubic-bezier para desenhos e orientações de eixos <br>
<img width="1298" height="524" alt="image (18)" src="https://github.com/user-attachments/assets/885542d7-703b-449e-9038-89a5eec4bb14" /> <br>

ease-in-out faz animações em escala de tempo determinado por você ao gatilho como o mouse por exemplo. <br>
<img width="1692" height="543" alt="image (19)" src="https://github.com/user-attachments/assets/d875b10e-3cec-4dbf-9330-b2f42bf8e4e0" /> <br>

#### Exemplo prático - transições e pseudo-elementos
``` 
<ul class="list">
  <li><label><input type="checkbox"> <span>Tomate</span></label></li>
  <li><label><input type="checkbox"> <span>Cogumelo</span></label></li>
  <li><label><input type="checkbox"> <span>Pães</span></label></li>
  <li><label><input type="checkbox"> <span>Pêssego</span></label></li>
  <li><label><input type="checkbox"> <span>Macarrão</span></label></li>
  <li><label><input type="checkbox"> <span>Leite Condensado</span></label></li>
  <li><label><input type="checkbox"> <span>Carne Moída</span></label></li>
</ul>
``` 
```
body {
  margin: 0;
  height: 100vh;
  background: #fefefe;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial;
}

.list {
  background-color: #d53369;
  padding: 20px;
  border-radius: 4px;
  box-shadow: 20px 20px 10px lightgray;
}

.list li {
  list-style: none;
  color: white;
  font-weight: bold;
  padding: 12px 32px;
  transition: background 1s;
  margin-bottom: 4px;
}

.list li:hover {
  background-color: #b02151;
}

.list input {
  accent-color: #daae51;
}

.list input + span {
  transition: background 2s, color 2.5s;
}

.list li:has(input:checked) {
  background: #f0ab1a;
  color: #d53369;
  border-radius: 4px;
}

.list li:has(input:checked) input {
  accent-color: #d53369;
}

.list input:checked + span {
  text-decoration: line-through;
}
``` 
<img width="984" height="427" alt="image (20)" src="https://github.com/user-attachments/assets/8edfdb01-63e1-4d6c-bbb1-d744aece0b18" /> <br>

#### Iniciando com animações
Muda conforme a intercalação de porcentagens que você menciona <br>
<img width="300" height="300" alt="image (21)" src="https://github.com/user-attachments/assets/1a3e531b-cae8-4de5-97f3-2529ced91173" />
<img width="300" height="200" alt="image (22)" src="https://github.com/user-attachments/assets/c50f7368-0254-4522-b31b-7400cdbf2f8f" />
<img width="300" height="150" alt="image (23)" src="https://github.com/user-attachments/assets/f9b08533-d999-4d64-980d-a0311fef9277" />

<img width="450" height="550" alt="image (25)" src="https://github.com/user-attachments/assets/b9b9a260-e16a-4dcb-afd6-8c66e935b76b" />
<img width="450" height="400" alt="image (26)" src="https://github.com/user-attachments/assets/0cdcc52c-80e2-41ed-8402-ef1752b40bc0" />

#### Definindo atraso e número de interações de uma animação
A alteração de atraso você menciona no estilo animation-delay:
- animation-delay: -5s ;
A alteração de repetição você menciona no estilo:
- animation-iteration-count: 3 ;
A alteração de animação infinita é
- animation-iteration-count: infinite ;

#### Direção da reprodução e curva de velocidade de animação
Para animação em ordem normal:
- animation-iteration-count: infinite;
Para animação em ordem inversa:
- animation-iteration-count: reverse;
Para animação em ordem alternada:
- animation-iteration-count: alternate;
Velocidade da animação:
- animation-timing-function:
  - ease
  - ease-in
  - ease-in-out
  - ease-out

#### Propriedade animation-fill-mode
Para ficar no fim da ultima animação mais seguindo todas e parando na ultima:
- animation-fill-mode: forwards;

### Pausando a animação e shorthand animation
Para pausar a animação na exata animação do momento dela: 
- .box : hover { animation-play-state: paused; }

O resumo da animação em um único estilo
``` 
.box {
animation-name : change-background;
animation-duration : 5s;
animation-timing-function : linear;
animation-delay : 2s;
animation-iteration-cout : infinite;
animation-direction : alternative;

// Todos os resultados em um único estilo resumido
animation: change-background 5s linear 2s infinite alternate
}
```

#### Exemplo prático de animação 1

<img width="234" height="98" alt="image (24)" src="https://github.com/user-attachments/assets/e5a5e8f6-3ac3-48d3-8c25-02ded24ce2dd" /> <br>

``` <button>clique aqui</button>

 
```
body {
  margin: 0;
  height: 100vh;
  background: #fefefe;
  display: flex;
  justify-content: center;
  align-items: center;
}

button {
  padding: 12px 24px;
  background: linear-gradient(90deg, #d53369 0%, #daae51 100%);
  border: none;
  color: white;
  box-shadow: 8px 12px 7px lightgrey;
  font-size: 1.5rem;
  border-radius: 4px;
  transition: .5s;
  animation: wiggle 2.2s linear infinite;
}

button:hover {
  cursor: pointer;
  filter: brightness(1.1);
}

@keyframes wiggle {
  0%, 10% {
    transform: rotate(0);
  }
  15% {
    transform: rotate(-15deg);
  }
  20% {
    transform: rotate(10deg);
  }
  25% {
    transform: rotate(-10deg);
  }
  30% {
    transform: rotate(10deg);
  }
  35% {
    transform: rotate(-10deg);
  }
  40%, 100% {
    transform: rotate(0);
  }
} ``` 

#### Exemplo prático de animação 2

<img width="125" height="55" alt="image (20)" src="https://github.com/user-attachments/assets/e4912419-e36f-483d-b1dc-a167cf5773d0" /> <br>

```
<span class="loader"></span>
<span class="loader"></span>
<span class="loader"></span>

body {
  margin: 0;
  height: 100vh;
  background: #fefefe;
  display: flex;
  justify-content: center;
  align-items: center;
}

.loader {
  border: 5px solid #d53369;
  border-radius: 50%;
  margin: 8px;
}

.loader:nth-child(1) {
  animation: loader .8s ease-in-out alternate infinite;
}

.loader:nth-child(2) {
  animation: loader .8s ease-in-out alternate .3s infinite;
}

.loader:nth-child(3) {
  animation: loader .8s ease-in-out alternate .6s infinite;
}

@keyframes loader {
  to {
    transform: scale(1.8);
  }
}
```

#### Exemplo prático de animação 3
<img width="376" height="588" alt="image (16)" src="https://github.com/user-attachments/assets/6df2d10e-e224-4516-94d6-b6699927ff32" />

<img class="rocket" src="https://cdn3d.iconscout.com/3d/premium/thumb/rocket-launch-5743393-4846835.png" alt="rocket">

```
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(180deg, rgba(34,34,34,1) 0%, rgba(34,13,80,1) 50%, rgba(74,153,230,1) 100%);
}

.rocket {
  animation: take-off-rocket 6s ease-in-out infinite alternate;
}

@keyframes take-off-rocket {
  0% {
    transform: translateY(20vh);
  }
  50% {
    transform: translateY(-80vh);
  }
  100% {
    transform: translateY(20vh);
  }
}
```

#### Exemplo prático de animação 4

<img width="702" height="164" alt="image (17)" src="https://github.com/user-attachments/assets/9419562a-9029-4ce8-97f2-2d45c7517f19" />

```
<blockquote>
  <p class="gradient-word">michele ambrosio</p>
  <h1>show me the code</h1>
</blockquote>
```

```
@import url('https://fonts.googleapis.com/css2?family=Pacifico&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@500&display=swap');

body {
  font-family: 'Quicksand', sans-serif;
  margin: 0;
  height: 100vh;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(-45deg, #d53369, #daae51);
  background-size: 400% 400%;
  animation: gradient 5s ease infinite alternate;
}

h1 {
  font-size: 3rem;
  margin: 0;
  position: relative;
  bottom: 60px;
}

.gradient-word {
  font-family: 'Pacifico', cursive;
  margin: 0;
  font-size: 4.5rem;

  background: linear-gradient(0deg, transparent, rgba(24, 24, 24, .4));
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
}

@keyframes gradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% { 
    background-position: 0% 50%;
  }
}
```

#### Exemplo prático de animação 5

<img width="1143" height="315" alt="image (18)" src="https://github.com/user-attachments/assets/7b106d0b-9357-438e-8107-861e657c6a17" />

```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="assets/css/styles.css">
  <title>Trilha de CSS</title>
</head>

<body>
  <div class="box"></div>
  <h1>michele ambrosio</h1>
  <p>show me the code | trilha de css</p>
</body>

</html>

``` @import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@500&display=swap');

body {
  margin: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: #222;
  perspective: 300px;
  font-family: 'Quicksand', cursive;
}

h1 {
  font-size: 4rem;
  text-align: center;
  margin: 0;
}

p {
  color: white;
}

.box {
  position: absolute;
  background: linear-gradient(90deg, #FC466B, #3F5EFB);
  border-radius: 50%;
  width: 300px;
  height: 300px;
  animation: example 5s infinite alternate;
  filter: blur(100px);
}

@keyframes example {
  0% {
    transform: rotateY(30deg) rotate(-25deg) translateZ(100px);
  }
  25% {
    transform: rotateY(-30deg) translateZ(100px);
  }
  50% {
    transform: rotateX(-50deg) translateZ(-100px);
  }
  75% {
    transform: rotateX(-50deg) translateZ(-100px);
  }
  100% {
    transform: rotateX(20deg) translateZ(0);
  }
} 
```

### Boas Práticas e Convenções no CSS
#### Hierarquia e Especialidade

##### Hierarquia do efeito em cascata
Estabelece uma prioridade para aplicação de uma regra de estilo, caso se tenha mais de uma regra para um mesmo seletor CSS.
1. **!important**
2. **Estilo Inline**
3. **#ID**
4. **.Classes**
5. **Tags**

##### Especificidade
Se houverem duas regras de igual origem e importância, o seletor mais específico ganha. A ordem é:
1. **ID Selector (`#id`):** Mais específico.
2. **Classes, pseudo-classes e atributos (`.class``:hover``[type]`):** Intermediário.
3. **Seletores de tipo e pseudo-elementos (`h1``div``::before`):** Menos específico.
4. ◦ **Seletor universal (`*`):** Sem peso específico.

##### !important
!important (Importância): Declarações marcadas com !important têm a maior prioridade e sobrescrevem quase todas as outras regras, independentemente da especificidade.

##### Herança
Se nenhuma regra for definida para um elemento, ele pode herdar estilos de seu elemento pai, o que tem a prioridade mais baixa.
- inherit;

#### Compatibilidade entre Navegadores
##### Motores de Renderização
Motores de renderização (ou rendering engines) são componentes essenciais dos navegadores web, responsáveis por interpretar códigos HTML, CSS e JavaScript, transformando-os em páginas visuais interativas. Eles processam estilos CSS para definir o layout, cores e posicionamento, criando o "box model" para desenhar o conteúdo na tela.

##### Principais Motores de Renderização e Browsers:
- **Blink**: Usado pelo Google Chrome, Opera e navegadores baseados em Chromium.
- **WebKit**: Utilizado pelo Safari e todos os navegadores no iOS.
- **Gecko**: O motor do Firefox.
- **EdgeHTML**: Antigo motor do Edge, hoje o Edge usa o Blink.

##### Como Funciona a Renderização com CSS:
1. **DOM Tree**: O motor analisa o HTML e cria uma árvore do documento.
2. **CSSDOM**: O motor analisa o CSS e cria a árvore de objetos do modelo CSS.
3. **Render Tree**: Combina DOM e CSSOM, ignorando elementos ocultos (como display: none).
4. **Layout (Reflow)**: Calcula a posição e o tamanho exato de cada elemento.
5. **Pintura (Painting)**: Desenha os pixels na tela.

##### Navegadores que não suportam recursos modernos
Pesquisa quais navegadores são compativel com determinadas tecnologias
[https://caniuse.com](https://caniuse.com/)
<img width="1698" height="820" alt="image (19)" src="https://github.com/user-attachments/assets/fe87ab9b-5e67-4d41-b19d-eb5c476f0c6a" />

##### Prefixos no CSS “alguns navegadores precisam usar”
Exemplos de prefixos:
- **-moz-:Firefox**
- **-webkit-: Chrome/Edge/Opera/Safari**
- **-ms-: IE (versões antigas)**
- **-o-: Opera (versões antigas)**

Exemplos de uso:
- **-webkit-background-clip: text;**
- **-ms-background-clip: text;**

#### Organizando os Estilos CSS

##### Definindo variáveis
Customiza e organiza uma estilização grande para ser mencionada e repetida em varios lugares dando um nome a essa variavel como se fosse uma classe do JS mas em CSS <br>

<img width="1235" height="577" alt="image (16)" src="https://github.com/user-attachments/assets/76ba36c1-8f2b-497c-a80d-af211d7022b1" />

Também pode ser usado para configurar tema claro e escuro <br>

<img width="700" height="215" alt="image (17)" src="https://github.com/user-attachments/assets/63c601e3-b711-481d-9142-48b8ee3ee4d7" />

##### BEM ( Block, Element, Modifier )

[https://en.bem.info/methodology/?utm_source=chatgpt.com(https://en.bem.info/methodology/?utm_source=chatgpt.com)

``` 
BEM CSS.md

[B] Bloco
[E] Elemento
[M] Modificador

*"BEM faz alusão a Programação Orientada a Objetos (POO), uma maneira de 
 descrever a realidade no código, com uma variedade de padrões e uma
 maneira de pensar nas entidades do programa."*
 > - Varga Stepanova, desenvolvedora front-end do projeto

- Bloco (Bloco):
	- Entidade indepedente (bloco de construção)
	- Elemento pai
	- [BLOCO] (.btn)
	
- Elemento (Elements)
  - Elemento filho
  - Não independente
  - Vinculado a um bloco
  - [BLOCO]__[ELEMENTO] (.btn__price)
  
- Modificador (Modifier)
  - Modificador um bloco ou elemento
  - Variante para alterar a aparência
	  - Variar uma propriedade
	  - Atribuir um estado
	- [BLOCO]__[ELEMENTO]--[MODIFICADOR]
		.menu--dark
		.btn--orange
		.menu__link--disabled
``` 

<img width="923" height="532" alt="image (18)" src="https://github.com/user-attachments/assets/51ee4bbb-1fab-42c3-9e9c-9eb77892d011" />

<img width="477" height="615" alt="image (19)" src="https://github.com/user-attachments/assets/4f9245c4-df0a-40d3-8faa-846ab2295e1d" />

##### SMACSS ( Scalable and Modular Archtecture for CSS )
```
MACSS.md
[S] Scalable and 
[M] Modular
[A] Architecture for
[C]
[S]
[S]

1. Base
2. Layout
3. Module
4. State
5. Theme
``` 
Codifica padrões que se repetem ao longo da estilização:
[https://smacss.com/book](https://smacss.com/book)

Verifique no site os tipos de exemplos que tem: <br>
<img width="600" height="400" alt="image (20)" src="https://github.com/user-attachments/assets/5ed28b92-410b-4970-9055-4e4761e84f64" />

<img width="600" height="300" alt="image (21)" src="https://github.com/user-attachments/assets/2c7918d3-3eaf-4512-b3e6-fdabe00274e1" />

##### OOCSS ( Object Oriented CSS )

```
OOCSS - Object Oriented CSS

- Obter os elementos usados e repetidos dentro da página como um objeto e usá-los
quando necessário.

- Estrutura: *width, height, padding, margin, position...*
- Design: *border, color, font, background...*
``` 

<img width="800" height="500" alt="image (22)" src="https://github.com/user-attachments/assets/b6646fc7-5759-48f4-9094-294fdd306633" />

**ANTES**

<img width="300" height="500" alt="image (23)" src="https://github.com/user-attachments/assets/ccadde47-4aeb-477a-ab51-f948bdbfad1c" />

**APLICANDO O SMACSS**

<img width="400" height="500" alt="image (24)" src="https://github.com/user-attachments/assets/aa9338a4-9180-46cc-a033-184fc54efb62" />

**ANTES**

<img width="400" height="500" alt="image (26)" src="https://github.com/user-attachments/assets/88bc20d5-e4fe-4f17-b9d1-db4758f51677" />

**APLICANDO O CSS**

<img width="400" height="500" alt="image (27)" src="https://github.com/user-attachments/assets/11dbb77c-65a1-469e-9940-3f4858d378fe" />

## Iniciando com seu primeiro Framework em CSS: Bootstrap

### Framework CSS

#### Oque é um Framework
É um código já pronto que vai permitir a implementação de funcionalidades mais especificas e repetitivas, agilizando assim os processos de desenvolvimento de software, sites ou aplicativos. Pode ser criado pela própria equipe, comunidades ou empresas como Facebook, Twiter ou Microsoft.

#### Frameworks CSS
Basicamente é para agilizar a produção de forma simples eficiente e confiável, fazendo organização de layout, uso de componentes personalizados e responsividades. Para isso você deve analisar qual o melhor frameworks que encaixa melhor no proposito de cada aplicativo desenvolvido:
- Tailwind - [https://tailwindcss.com/](https://tailwindcss.com/)
- Materializer - [https://materializecss.com/](https://materializecss.com/)
- Bulma - [https://bulma.io/](https://bulma.io/)
- Bootstrap - [https://getbootstrap.com/](https://getbootstrap.com/)
