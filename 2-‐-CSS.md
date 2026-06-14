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
<img width="1678" height="534" alt="unidades" src="https://github.com/user-attachments/assets/53f38344-c23a-4f3e-9299-885418d03f81" />
Pixel é um quadrado (red, green, blue) de resolução, quanto mais nítido a imagem maior a resolução, pois terá mais quadrado dentro do pixel tornando a imagem nítida.

### Unidades de Medidas Relativas
Unidades de Medidas Relativas mudam seus valores, pois são calculadas com base em unidades já conhecidas de um **outro elemento.**

- **Porcentagem**
    - Faz referência utilizando com base no elemento pai
- **Unidade de Medida em**
    - Pega o tamanho do elemento pai em PX e converte para EM, nessa conversão ele multiplica o PX do elemento pai pois cada EM equivale ao dobro do elemento pai PX. E não para por ai, se o elemento tiver uma **“font-size: 2em”** ele duplicara o valor da fonte e a largura WIDTH como abaixo será duplicada. Dessa forma toda FONT tera o dobro de espaço.
<img width="558" height="428" alt="unidade de medida" src="https://github.com/user-attachments/assets/a4b15354-978b-4a20-aae3-8c31af39a550" />

        
- **Unidade de Medida rem**
    - Semelhante ao EM no entanto ele pegara o valor na raiz do **<html>** podendo fazer assim um root para criar sua própria cor, ou uma função que duplica o PX, e utilizando ela fica mais fácil para usar REM pois a unidade de medida REM é de melhor manuseio facilitando a responsividade.
- **Unidade de Medida rem e em**
    - HTML RAIZ Amarelo é = 8px + 8px = 16px = 2rem
        - Rosa 16px * 2 = 32px = 2em
            - Azul 32px * 200% = 64px
<img width="1126" height="414" alt="font_size" src="https://github.com/user-attachments/assets/b3cf100e-7b4d-4dc5-b3f6-4b7558c1795b" />
    
    - HTML RAIZ Amarelo é = 16px + 16px = 32px = 2rem
        - Rosa 32px * 2 = 64px = 2em
            - Azul 200% = 64px
        - Rosa 32px * 2 = 64px = 2rem
<img width="840" height="277" alt="font_size_rem" src="https://github.com/user-attachments/assets/be065ba3-caf1-4c27-b63c-730bab756b12" />
<img width="1819" height="850" alt="vantagens" src="https://github.com/user-attachments/assets/9a8e813e-2344-4259-9199-ac8e638ae905" />

Os trabalhos e projetos no mercado de trabalho usam mais o REM do que o EM pois temos mais controle nos resultados que nosso projeto vai ter na hora de aplicar os nossos valores.
<img width="1805" height="706" alt="uso_rem" src="https://github.com/user-attachments/assets/fc169737-3c87-4f35-8bfa-7302cf8ae144" />

- **Viewports -**  é a unidade da área visível de uma página web variando de dispositivos a dispositivo, por exemplo em uma tela de celular de 365 a 812:
    - **width: 10vw** em uma área de **365px** de largura então teremos **36,5px**
    - **width: 10vh** em uma área de **812px** de altura então teremos **81,2px**
    - Outro exemplo abaixo usamos um container com os valores em porcentagens
        - **width: 50%** mantem as margens dentro do container indepentende do seu valor
        - **vw** ou **vh**: ignora as margins do container que estão inseridas
<img width="727" height="136" alt="vw_ou_vh" src="https://github.com/user-attachments/assets/d08b2160-2bf7-49a4-81be-fe4b7bdabaee" />
        - **width: 10vmin** ou **width: 10vmin**
            - minimo e maximo não tem oque falar em relação a isso
- **Unidade de Medida ex e ch**
    - **EX** - usa a altura do caracteres minúscula do caracteres **> x <** da fonte que está usando:
<img width="966" height="316" alt="ex" src="https://github.com/user-attachments/assets/2bb99899-18e6-43f2-ba3d-a24e9c598d98" />

- **CH** - usa a altura do caracteres minúscula do caracteres **> 0 <** da fonte que está usando:
<img width="919" height="386" alt="largura_letra" src="https://github.com/user-attachments/assets/c17913d2-2130-4fcd-baa3-a0412cb89bb3" />

- **Calculando Valores com CSS**
    - **(box-sizing: border-box) -** pega a mesma caracteristicas de tamanho do estilo box(container) do pai para “o filho” mas terá que ter o estilo nos dois blocos.

***

# Modulo 2 - Trabalhando com Layouts no CSS
## Posicionamentos e Exibição de Elementos com CSS
O HTML já vem com um DISPLAY PADRÃO em todos os ELEMENTOS por isso usamos * reset se quisermos RESETAR qualquer tipo que atrapalhe nosso desenvolvimento. Os mais comuns são:
### Propriedades Display
- **block -** Ocupa todo o espaço de WIDTH e empilhado um encima do outro, menos o elemento SPAN tendo que estilizar como BLOCK
- **inline -** Ocupa apenas a largura necessaria em relação ao seu conteúdo na ficando na MESMA LINHA
- **inline-block -** Pode definir a largura e altura de sua linha respeitando a quebra de linha ***flex-wrap: wrap*** . 1 figura
    - Podendo fazer um menu facilmente com links - 2 figura e 3 figura
<img width="834" height="501" alt="block" src="https://github.com/user-attachments/assets/69fa7ff7-2c21-46af-9273-fc9a716c3eb0" />
<img width="336" height="168" alt="menu" src="https://github.com/user-attachments/assets/547c6543-4524-4cc2-8559-935973e73cdf" />
<img width="938" height="165" alt="nav" src="https://github.com/user-attachments/assets/aa4a78f7-7c20-4ffe-a7c4-6adc550a85ca" />
- **display: none VS visibility: hidden**
    - **display: none** Esconde o elemento para quando for fazer responsividade dê para manejar a estrutura organizando para uma melhor visualização entre os dispositivos.
    - **visibility: hidden** O elemento desaparece mais continua com sua estrutura ocupacional, porém somente em branco.
<img width="1759" height="519" alt="none_vs_visibility" src="https://github.com/user-attachments/assets/0de1079a-236c-43b6-bc4c-c125710b848e" />
- **Alinhamento de Elementos Inline**
    - **height: 30px;**
    - **vertical-align: middle**
<img width="962" height="158" alt="alinhado" src="https://github.com/user-attachments/assets/f8282499-9e1f-431e-a266-8763db2ec633" />
- **Flexbox VS Grid Layout**
    - **display: flex-box** uma forma de organização alinhando verticalmente ou horizontalmente
<img width="548" height="334" alt="flexbox" src="https://github.com/user-attachments/assets/1a9e4161-f9a5-44c5-b543-89194f5cdafd" />
    - **display:** grid Trabalha em duas dimenções como grades onde podem ocupar diferentes tamanhos em um layoult.
<img width="552" height="337" alt="grid_layout" src="https://github.com/user-attachments/assets/72d89f9e-a249-4bd5-bd06-7020343c1f27" />



