# AWZ: Перевод Markdown (.md) разметки в Html (awz.gitmd)

### [Установка модуля](https://github.com/azahalski/awz.gitmd/tree/main/docs/install.md)

<!-- desc-start -->

Модуль позволяет перекодировать текст из Markdown в html.

Api модуля позволяет также получать контент по ссылке с кешированием в базу данных;

Markdown — простой и удобный язык разметки, который можно использовать для форматирования практически любого документа.

**Например, Markdown используется:**
* при генерации текста большими языковыми моделями;
* написании документации к программным решениям;

**Поддерживаемые редакции CMS Битрикс:**<br>
«Первый сайт», «Старт», «Стандарт», «Малый бизнес», «Эксперт», «Бизнес», «Корпоративный портал», «Энтерпрайз», «Интернет-магазин + CRM»

<!-- desc-end -->

<!-- dev-start -->
## Документация для разработчиков

### \Awz\GitMd\Helper::getHtml

| Параметр            | Описание                  |
|---------------------|---------------------------|
| `url` `string`      | Ссылка на raw MD разметки |
| `expiredTime` `int` | Время кеша в секундах     |

```php 
if(\Bitrix\Main\Loader::includeModule('awz.gitmd')){
    $url = 'https://raw.githubusercontent.com/azahalski/awz.gitmd/refs/heads/master/docs/install.md';
    echo \Awz\GitMd\Helper::getHtml($url);
}
```

### Перевод текста из md в html

```php 
use Bitrix\Main\Loader;
if(Loader::includeModule('awz.gitmd')){
    $textMd = ''; //тут md разметка, котрую выдал chat gpt
    $parser = new \Awz\GitMd\Parsedown();
    $html = $parser->text($textMd);
}
```

<!-- dev-end -->

<!-- cl-start -->
## История версий

https://github.com/azahalski/awz.gitmd/blob/master/CHANGELOG.md

<!-- cl-end -->