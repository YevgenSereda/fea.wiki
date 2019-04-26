# :mortar_board: Текст

**CSS-текст** представляет набор свойств для форматирования текстового содержимого веб-страниц.

Использование CSS-стилей для форматирования текста позволяет придать HTML-элементам желаемый вид, благодаря чему HTML-теги могут применяться только по своему прямому назначению — для определения структуры документа.

***

### :mortar_board: Горизонтальное выравнивание 

###### text-align

Свойство выравнивает строки текста внутри блока по ширине относительно его границ.

```css
p {text-align: left;}
p {text-align: right;}
p {text-align: center;}
```

***

### :mortar_board: Размер шрифта и высота строки 

###### font-size / line-height

Свойство задаёт расстояние между базовыми линиями строк текста, определяя величину, на которую увеличивается или уменьшается высота блока каждого элемента.

```css
h1 {
    font-size: 16px;
    line-height: 20px;
}
```

***

### :mortar_board: Вертикальное выравнивание 

###### vertical-align

Применяется только к строчным элементам, к изображениям и полям форм.

Не выравнивает содержимое блочного элемента.

```css
span {vertical-align: top;}
span {vertical-align: middle;}
span {vertical-align: bottom;}
```

***

## ![ico20] Шрифты

### [![link-20] Google Fonts](https://fonts.google.com/)

##### Show fonts

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-1.gif?raw=true" width="550"/> |
|-|

##### Select fonts

| <img src="https://github.com/garevna/wiki/blob/master/media/text-11-2.gif?raw=true" width="550"/> |
|-|

_____________________________________________________________________

#### ![ico20] Google Fonts

```html
<html>
  <head>
    <link href="https://fonts.googleapis.com/css?family=Cute+Font|Montserrat|Roboto" 
          rel="stylesheet">
    <style>
        body {
            font-family: Roboto;
            font-size:16px;
        }
        h1 {
            font-family: "Cute Font";
            font-size: 3em;
        }
        h2 {
            font-family: Montserrat;
            font-size: 1.5em;
        }
    </style>
  </head>
  <body>
    <h1>Google Fonts</h1>
    <h2>Google Fonts</h2>
    <p>Google Fonts Google Fonts Google Fonts 
       Google Fonts Google Fonts Google Fonts 
       Google Fonts Google Fonts Google Fonts
    </p>
  </body>
</html>
```

| <img src="http://icecream.me/uploads/b69291f1d9a1dd84aafa34dd61e5c9a1.png" width="500" /> |
|-|

____________________________________________________________________________________________


### :mortar_board: Шрифты и единицы измерения
 
CSS-шрифты — набор свойств для управления внешним видом текста веб-страниц.

Используя различные шрифты для заголовков, абзацев и других элементов, можно задавать определенный стиль письменных сообщений, передавая желаемые эмоции и настроение.

### :mortar_board: Единицы измерения

-   **px** – абсолютные, чёткие, понятные;

-   **em** – относительно размера шрифта;

-   **rem** - задаёт размер относительно размера шрифта элемента \<html\>;

-   **%** – относительно такого же свойства родителя;

-   **vw** – 1% ширины окна;

-   **vh** – 1% высоты окна.
