# Inn (tax reference number) Parser (Ukraine)

[![Latest Stable Version](https://poser.pugx.org/horat1us/inn-parser/version)](https://packagist.org/packages/horat1us/inn-parser)
[![Total Downloads](https://poser.pugx.org/horat1us/inn-parser/downloads)](https://packagist.org/packages/horat1us/inn-parser)
[![Test & Lint](https://github.com/horat1us-oss/inn-parser/actions/workflows/php.yml/badge.svg?branch=master)](https://github.com/horat1us-oss/inn-parser/actions/workflows/php.yml)
[![codecov](https://codecov.io/gh/horat1us-oss/inn-parser/branch/master/graph/badge.svg)](https://codecov.io/gh/horat1us-oss/inn-parser)
[![License](https://poser.pugx.org/horat1us/inn-parser/license)](https://packagist.org/packages/horat1us/inn-parser)

Simple parser that allows to decode ukranian tax reference number information

Парсер позволяет расшировывать ИНН (Украина) для получения даты рождения, пола и контрольной суммы.

## Installation
Using composer:
```bash
composer require horat1us/inn-parser
```

## Usage

```php
<?php

use Horat1us\Inn;

$inn = 3184710691;

$parser = new Inn\Parser($inn);
$info = $parser->parse();

$info->isValid(); // is control sum match
$info->getGender(); // male
$info->getBirthDate(); // \DateTime
$info->getBirthDate()->format('Y-m-d'); // 1987-03-12
```

## Contributors
- [Alexander Letnikow](mailto:reclamme@gmail.com)

## License
[MIT](./LICENSE)
