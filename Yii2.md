###  Добавление Javascript кода во вьюхе
```php 
<?php
$js=<<<JS
$('#myTabs a').click(function (e) {
    e.preventDefault();
    $(this).tab('show');
  });
JS;
$this->registerJs($js);
?>