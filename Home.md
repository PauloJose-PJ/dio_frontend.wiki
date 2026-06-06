# Front-End
## HTML
### Modulo 1 - Fundamentos HTML

- Linguagens de programações são executadas no cliente ou no servidor
- HTML não é Linguagem de Programação mas sim um Linguagem de Marcação
- CSS é a parte de Estilo Visual
- JS é uma linguagem de programação e uma elaboração do funcionamento entre ambas as partes como comunicação, estrutura, funções e animações referente a HTML/CSS ou servidor.

#### Front-End:

- **HTML**
- **CSS**
- **JS**

#### Back-End

- **C++**
- **JS**
- **Python**
- **Java**

#### Explicando HTML

HTML tem algumas TAGs voltada: 

- texto,
- tabela,
- cabeçalho,
- artigo

Em que cada uma tem suas devidas utilidades, entende-las e sabendo utiliza-las é o ponto chave de manter a organização e também aumentar a performace para tanto carregar rápido, ser achado em meios de buscas e ser utilizado por deficiêntes.

1. **Inspetor de elementos**
    - No Google Chrome se tem o DOM (**F12)** nele especionamos o próprio projeto em execução interativamente causando uma melhor debbugação isso é muito útil pois no navegador podemos alterar de forma rápida e saber a melhor maneira para solucionar o problema., apesar que dentro da **IDE VScode** já tem uma forma de debbugação própria.
2. Para identificar e estilizar um bloco ou elemento no **HTML** usamos nas **TAGs** independente se for semantica ou não
    - id - Pode conter só uma em cada página.
    - class - Pode ter em vários elementos.
3.  Antes eram só divs com **classes** ou **ids** para indentifica-los.
    `<div id=”main”;>`
    `<div id=”article”>`
    `<div id=”footer”>`
    `<div class=”section”>`
    `<div class=”header”>`
4. **Tags Semanticos** - são aquelas que foram introduzidas nas ultimas atualizações para melhor performace e organização, com classes ou ids para indentifica-los.
    - `<main>`
    - `<article>`
    - `<footer>`
    - `<section>`
    - `<header>`
5. **Textos** - `<h1> vai ate 6, <p>, *, bold, <u>, <i>… etc…`
6. **Listas** - 
    1. **UL** - Númerica
        1. **LI**
    2. **OL** - Caracteres
        1. **LI**
7. **Links**
    - ancora que faz links direcionados dinamicamente a outra area do site, web, email ou arquivo.
    - *target = “_blank” - ** faz o conteúdo do link abrir em uma nova aba do navegador

### TAGs
#### Formulário - form

Quanto mais performatico for suas Tags como a formação da estrutura de um formulário maior será a forma de requisição e entendimento do Servidor ao Banco de Dados, por exemplo:

- **action** - Indica o gatilho de ação
- **method**
    - **post** - É o melhor método de enviar ao banco de dados anônimamente na url e assim ser mais seguro.
    - **get** - No get é passado na url ou seja sendo visto creio que o get sirva para mostrar e gerar dados não anônimamente
- **name** - É a indentificação do item mencionado como “opção”, “index”,  “salada” ou “tempero”, portanto **name** é a **categoria**.
- `**não performatico -** é inserir dentro em sequência **<form><p><input>** mas sim **<form><label><input> etc…**`

#### Vídeo
`- **<video controls></video> -**` com essa tag você coloca oque está em sua maquina e não no youtube, aconselho para não ficar pesado sempre cola-la em ambiente publico ou local de armanezamento privado que dê para carregar online, pois pode pesar na hora de carregar.
`- **<iframe></iframe> -**` com essa tag você pode colocar ou direcionar o iframe de um site que esteja armazenado na internet como mencionei acima.

#### Table

- Não é aconselhavel fazer um site só de tabela pois o carregamento será longo na medida do possível não exagere. As tags da tabela são:

```html
  <!-- Embaixo estão algumas tags que foram tiradas e somente usadas no CSS -->
  <table summary="Esta tabela se refere as idades da turma A da DIO" border="i" widht="250" cellspacing="5" cellpadding="25">
    <tr>
      <td>Nome</td>
      <td>Idade</td>
    </tr>
    <tr>
      <td>Diogo</td>
      <td>37</td>
    </tr>
    <tr>
      <td>Maria</td>
      <td>34</td>
    </tr>
    <tr>
      <td>João</td>
      <td>32</td>
    </tr>
    <tr>
      <td>Walter</td>
      <td>24</td>
    </tr>
    <tr>
      <td>Manoela</td>
      <td>28</td>
    </tr>
    <tr>
      <td>Michele</td>
      <td>26</td>
    </tr>
  </table>
```

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/657eeb93-0f05-442b-b576-88217bde888e/f833d664-93e2-4208-a7b2-428f55374e7a/Export-a8aa6cdb-94cd-48e4-a75a-a44b1d07dcafimage_1249.png)

### Primeiramente oque é o DOM

O **DOM (Document Object Model)** é uma representação estruturada da página HTML carregada no navegador. Ele transforma o HTML em uma árvore de elementos, permitindo que JavaScript acesse e manipule o conteúdo da página dinamicamente. 

### Árvore do DOM
<img width="503" height="367" alt="image (6)" src="https://github.com/user-attachments/assets/ed454f14-1eee-44d0-8d02-d91f01473420" />

<img width="949" height="471" alt="image (7)" src="https://github.com/user-attachments/assets/8dd6c671-6504-4c5f-aa11-684d0cb87478" />

### Semântica

Antes do lançamento as tags eram DIVs e para organiza-las davamos o nome que era a função para a organização como:  

**<div class=”section”>**

Com o lançamento da **HTML5** a leitura se tornou mais coerente e organizada, pois as tags em cada sistema de bloco construida ajudaram a dar **Performace** para ser encontrado nos mecanismos de buscas e possíveis facilidades entendidas na hora das manuntenções, deram espaço também para pessoas com deficiência visual.

- `[<header>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/header)`
- `[<nav>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/nav)`
- `[<section>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/section)`
- `[<main>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/main)`
- `[<aside>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/aside)`
- `[<article>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/article)`
- `[<summary>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/summary)`
- `[<details>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/details)`
- `[<figure>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/figure)`
- `[<figcaption>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/figcaption)`
- `[<mark>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/mark)`
- `[<time>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/time)`
- `[<footer>] (https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/footer)`
- etc.…


## Recursos Especiais

Alguns recursos que iremos aplicar e utilizar de forma certa que são muito importantes em algumas situações. A duas fomas de utilizarem **MENU** só usando **HTML:**

- **selectbox** - Faz uma lista de itens, mas se for muito grande é difícil a procura
<img width="879" height="328" alt="image (8)" src="https://github.com/user-attachments/assets/2ee4a0e0-5d57-4600-a3ee-261010cc3887" />

- **datalist** - Em ambiente onde contenha várias opções você tem a opção de apertar uma letra e ir direto a letra do alfabeto. Todos os browser funcionara sugerindo a primeira letra e complementando, no entanto nem todos os navegadores/browsers terão os estilos iguais a opção é mudar o estilo no CSS.
<img width="940" height="346" alt="image (9)" src="https://github.com/user-attachments/assets/d7263ad3-54ad-44e4-9c01-e19012f4ef3b" />

Algumas citações que devem ser detacadas como um comando feito, teremos a possibilidades para esse fim como:

- **kdb -** Para input de teclado também muda a formatação
- **code -** Para comando CSS automaticamente muda a formatação
- **pre -** Pode agrupar varios code dentro
<img width="1027" height="477" alt="image (10)" src="https://github.com/user-attachments/assets/bc5b2b00-aa14-43b3-8e25-181030101c6c" />
<img width="1217" height="405" alt="image (11)" src="https://github.com/user-attachments/assets/75166252-b514-4b2a-9fd2-367abd87b1af" />

Interessante é usar o **DETAILS** pois ele faz coisa que não depende do JS como uma pergunta uidando dentro de **DETAILS>SUMMARY** clicar e aparecer o conteúdo.

Não tem  aquelas barras de carregamento  **CSS** e **JS ?**, esse é simples mais funcional usando **HTML. e JS:**
- `<details>, <summary>` -
<img width="936" height="323" alt="image (12)" src="https://github.com/user-attachments/assets/fdbaf4ca-d824-4c7c-a083-5219d6082755" />
<img width="1050" height="125" alt="image (13)" src="https://github.com/user-attachments/assets/3a8c8b8c-97a1-4575-9f7e-6f8d2e9d5af2" />

- **Progress -** Devine o progresso de uma ação como o carregamento de uma página.
- **Meter -** É um medidor como medir o armazenamento de uma SSD, podendo de animação entre no começo azul, amarelo metade e cheio vermelho.
<img width="1041" height="563" alt="image (14)" src="https://github.com/user-attachments/assets/dbd19e92-e0f0-414e-91d4-c8d7492670c0" />
Na tag **Mark** de marcação você também pode destaca uma letra com javascript e modelo de busca podemos então buscar um texto marcando o achado pelo conteúdo buscado.
<img width="997" height="423" alt="image (15)" src="https://github.com/user-attachments/assets/bafe6141-1dd5-48fd-9bd6-1c50b30a4083" />

Com a tag **CANVAS** você pode usar para fazer animação, jogos, interação com o decorrer do conteúdo uma animação a cada interação.

### Tags novas do HTML5

- `<placeholder></placeholder>`
    - Usado para aparecer dentro do input para saber oque inserir
- **required**
    - Dentro do campo `<input required>` você pode definer colocando **required** como um campo obrigatório
- **disable**
    - Dentro do campo `<fieldset disabled>` o campo
- **minlength e maxlength**
    - Define a quantidade de caracteres no textarea
- **contenteditable**
    - Editar o titulo do formulario tornando ele dinâmico.
#### Projeto 1
https://github.com/user-attachments/assets/0906e75f-909b-461e-aa37-2d87bfb8f5cf

-----------------------------------------------------------------------------------------------------

### Projeto 2
https://github.com/user-attachments/assets/0d7fe85e-40ea-4553-b5b7-651f7d01f4ab

## Modulo 2 Abreviações
### O ChatGPT
HTML (HyperText Markup Language) tem diversas abreviações e siglas utilizadas dentro da linguagem e no contexto do desenvolvimento web. Aqui estão as principais:
Tags HTML Abreviadas
- `<a> – Anchor (link)`
- `<abbr> – Abbreviation (abreviação)`
- `<b> – Bold (negrito)`
- `<br> – Break (quebra de linha)`
- `<div> – Division (divisão)`
- `<em> – Emphasis (ênfase, itálico)`
- `<h1> a <h6> – Heading (títulos)`
- `<hr> – *Horizontal Rule (linha horizontal)`
- `<i> – Italic (itálico)`
- `<img> – Image (imagem)`
- `<li> – List Item (item de lista)`
- `<ol> – Ordered List (lista ordenada)`
- `<p> – Paragraph (parágrafo)`
- `<pre> – Preformatted text (texto pré-formatado)`
- `<small> – Small text (texto pequeno)`
- `<span> – Span (espanha, usado para estilização)`
- `<strong> – Strong emphasis (negrito com importância)`
- `<sub>** – Subscript (subscrito)`
- `<sup> – Superscript (sobrescrito)`
- `<table> – Table (tabela)`
- `<td>** – Table Data (célula de tabela)`
- `<th>** – Table Header (cabeçalho de tabela)`
- `<tr>** – Table Row (linha de tabela)`
- `<ul>** – Unordered List (lista não ordenada)`

Todos os tipos de Emmet Abbreviation Expansion?
### O ChatGPT disse:
O Emmet é uma ferramenta poderosa que permite expandir abreviações em HTML e CSS rapidamente. Aqui estão os principais tipos de expansões possíveis com **Emmet Abbreviation**
Esses são os principais tipos de expansão do **Emmet**! Se precisar de mais detalhes, me avise! 🚀
### Você disse:
### O ChatGPT disse:
Aqui está uma visão detalhada de **todas** as principais funcionalidades do **Emmet Abbreviation Expansion**, organizadas por categorias:

#### 1. Elementos HTML Simples
```div → <div></div>
p → <p></p>
span → <span></span>
ul → <ul></ul>
li → <li></li>

2 . Aninhamento (Child Elements: > )
div>p
<div>
<p></p></div>nav>ul>li
<nav>
<ul><li></li></ul>
</nav>

3. Irmãos (Sibling Elements: + )
h1+h2+h3
 → <h1></h1><h2></h2><h3></h3>
div+p+span
 → <div></div><p></p><span></span>

4. Multiplicação (Multiplication:  )
ul>li*3
<ul><li></li><li></li><li></li></ul>
table>tr*2>td*3
<table><tr><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td></tr></table>

5. Agrupamento (Grouping: () )
div>(header>h1)+footer
<div>
    <header><h1></h1></header>
    <footer></footer>
</div>

6. Classes e IDs (. e # )
div.box
 <div class="box"></div>
p#paragrafo
 <p id="paragrafo"></p>
section.container
 <section class="container"></section>

7. Texto Automático ({} )
{Olá, Mundo!}
<p>Olá, Mundo!</p>
h1{Título Principal}
<h1>Título Principal</h1>

8. Atributos ([] )
f="https://google.com"]
<a href="https://google.com"></a>
input[type="text" placeholder="Digite aqui"]
<input type="text" placeholder="Digite aqui">

9. Elementos Auto-Fechados (/ )
input/
<input> 
img[src="imagem.jpg"]/
<img src="imagem.jpg">

10. Uso com CSS (Expansão de Propriedades)
m10
 margin: 10px;
p20-10
 padding: 20px 10px;
w100
 width: 100px;

11. Expansão de Tabelas
table>tr*3>td*4 →
<table>
    <tr><td></td><td></td><td></td><td></td></tr>
    <tr><td></td><td></td><td></td><td></td></tr>
    <tr><td></td><td></td><td></td><td></td></tr>
</table>

12. Expansão de Listas
ul.lista>li.item${Item $}*5 →
<ul class="lista">
    <li class="item1">Item 1</li>
    <li class="item2">Item 2</li>
    <li class="item3">Item 3</li>
    <li class="item4">Item 4</li>
    <li class="item5">Item 5</li>
</ul>
Explicação:
- O **`$`** numera automaticamente os itens.

13. Expansões para Formulários
form[action="submit.php"]>input:text+input:password+button{Enviar} →
<form action="submit.php">
    <input type="text">
    <input type="password">
    <button>Enviar</button>
</form>
Explicação:
- `:text` = `<input type="text">`
- `:password` = `<input type="password">`
- `:submit` = `<input type="submit">`

14. Expansões para CSS (Propriedades Rápidas)
m10 → margin: 10px;
p20-10 → padding: 20px 10px;
w100 → width: 100px;
h50 → height: 50px;
d:n → display: none;
Explicação:
- Abreviações CSS para código mais rápido.
Você pode personalizar **atalhos no Emmet** para criar suas próprias abreviações.
Exemplo no VS Code:

1. Abra as configurações do Emmet (`Preferences > Settings > Emmet: Extensions Path`).
2. Adicione seu próprio snippet:
    ```json
    {
        "html": {
            "snippets": {
                "btn": "button.btn{Clique Aqui}"
            }
        }
    }
    ```
3. Agora, digite `btn` e pressione `TAB` para expandir para:
btn+tab
<button class="btn">Clique Aqui</button>

Conclusão
O Emmet é uma ferramenta poderosa para acelerar o desenvolvimento web. Ele permite criar estruturas complexas de HTML e CSS rapidamente usando abreviações.

🔹 **Principais Comandos para Lembrar:**
✅ `>` (Filho)
✅ `+` (Irmão)
✅ `*` (Multiplicação)
✅ `{}` (Texto)
✅ `[]` (Atributos)
✅ `.` (Classe)
✅ `#` (ID)

### Projeto 3
https://github.com/user-attachments/assets/b84075e1-ae6a-4f2b-96f4-ca6c5b3fda82
Se precisar de mais exemplos ou explicações, é só perguntar! 🚀

