[ico25]: https://github.com/garevna/js-course/raw/master/ico/a-level-25.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

# ![ico25] Bootstrap
Bootstrap - популярнейшая библиотека компонентов интерфейса, включающая в себя HTML, CSS и JS компоненты. Bootstrap написан с использованием CSS препроцессора Sass, благодаря чему достигается высокий уровень кастомизации и масштабирования проектов.
[Официальная документация](https://getbootstrap.com/)

## ![ico25] Подключение
Bootstrap поддерживает несколько различных способов подключения CSS, описанных в [документации](https://getbootstrap.com/docs/4.3/getting-started/introduction/) . Самый простой - подключение готового CSS файла с CDN:

```html
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
```

JavaScript модули требуют подключения библиотеки jQuery и в некоторых случаях Popper.js:

```html
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
```

## ![ico25] Основные компоненты Bootstrap

### ![ico25] Сетка

Сетка Bootstrap имеет 12 колонок и реализована на флексах, что позволяет гибко управлять расположением контента на любых разрешениях. 
Базовая структура сетки:

```html
   <div class="container">
      <div class="row">
         <div class="col-sm">
             One of three columns
         </div>
         <div class="col-sm">
             One of three columns
         </div>
         <div class="col-sm">
             One of three columns
         </div>
      </div>
   </div>
```
* Инструмент для центровки контента сайта. Используйте класс *`.container`* для фиксированной ширины или *`.container-fluid`* для 100%-ной ширины.
* Ряды – это обертка для колонок. Каждая колонка имеет горизонтальный padding (называемый gutter) для контроля пространства между колонками. Этот padding (паддинг) влияет на ряды с отрицательным марджином. В этом случае все содержимое ваших колонок будет визуально центрировано внизу с левой стороны.
* Содержимое должно быть расположено в колонках, и только колонки могут быть расположены в рядах.
* Благодаря флексбоксу колонки сетки без установленного атрибута «ширина» автоматически получают равную ширину. Например, четыре экземпляра класса *`.col-sm`* автоматически (на малых контрольных точках) получат ширину одной колонки = 25%.
* Цифры в наименовании классов колонок показывают, сколько колонок из 12-ти возможных в ряду вы бы хотели использовать. Так, если вы хотите использовать три колонки одной ширины, используйте *`.col-sm-4`*.
* Ширина колонок width задана в процентах, что позволяет колонкам быть гибкими и изменять размер относительно их родительского элемента.
* Колонки имеют горизонтальный паддинг padding для создания отступов между отдельными колонками, но вы можете удалить марджины margin из рядов и паддинги padding из колонок, добавив класс *`.no-gutters`* в *`.row`*.
* Есть 5 «ярусов» сеток, по одному для каждого «брейкпойнта»: все контрольные точки (экстра маленький), маленький, средний, большой и экстрабольшой.
* Ярусы сетки основаны на минимальной широте, т.е. они подходят для каждого вышестоящего яруса (т.е., .col-sm-4 подходит для маленьких, средних, больших и XL девайсов).

______________________________________________________________________________

### ![ico25] Цвета

[https://getbootstrap.com/docs/4.3/utilities/colors/](https://getbootstrap.com/docs/4.3/utilities/colors/)
В Bootstrap существует набор цветов (primary, secondary, success, danger и др.), которые можно использовать для стилизации практически любых элементов и компонентов: текста, кнопок, панелей и т.д.

______________________________________________________________________________

### ![ico25] Navbar

Полностью респонсивная панель навигации: [https://getbootstrap.com/docs/4.3/components/navbar/](https://getbootstrap.com/docs/4.3/components/navbar/) . Для работы бургер-меню требует подключения jQuery

______________________________________________________________________________

### ![ico25] Формы

[https://getbootstrap.com/docs/4.3/components/forms/](https://getbootstrap.com/docs/4.3/components/forms/)
Bootstrap позволяет быстро выстраивать формы по сетке, управлять размерами полей ввода. Также доступна стилизация состояний валидации формы.
