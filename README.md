# davidlienhard/convert

PHP library for converting values to strict scalar and array types.

[![Latest Stable Version](https://img.shields.io/packagist/v/davidlienhard/convert.svg?style=flat-square)](https://packagist.org/packages/davidlienhard/convert)
[![Source Code](https://img.shields.io/badge/source-davidlienhard/convert-blue.svg?style=flat-square)](https://github.com/davidlienhard/convert)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://github.com/davidlienhard/convert/blob/master/LICENSE)
[![Minimum PHP Version](https://img.shields.io/badge/php-%3E%3D%208.5-8892BF.svg?style=flat-square)](https://php.net/)
[![CI Status](https://github.com/davidlienhard/convert/actions/workflows/check.yml/badge.svg)](https://github.com/davidlienhard/convert/actions/workflows/check.yml)

## Requirements

- PHP 8.5 or newer
- Composer

## Installation

Install the package with Composer:

```bash
composer require davidlienhard/convert:^1
```

## Usage

Import the `DavidLienhard\Convert\Convert` class and use one of the static conversion methods:

```php
use DavidLienhard\Convert\Convert;

$string = Convert::toString(123);
$integer = Convert::toInt("123");
$float = Convert::toFloat("12.34");
$boolean = Convert::toBool(1);
$array = Convert::toArray("value");
```

Available methods:

| Method | Return type | Accepted input types |
| --- | --- | --- |
| `toString(mixed $input)` | `string` | string, bool, int, float, null |
| `toInt(mixed $input)` | `int` | string, bool, int, float, null |
| `toFloat(mixed $input)` | `float` | string, bool, int, float, null |
| `toBool(mixed $input)` | `bool` | string, bool, int, float, null |
| `toArray(mixed $input)` | `array` | array, object, string, bool, int, float, null |

Each conversion method uses PHP's native type conversion. If an unsupported input type is provided, such as a resource or callable, the library throws `DavidLienhard\Convert\Exceptions\Convert`.

```php
use DavidLienhard\Convert\Exceptions\Convert as ConvertException;

try {
    Convert::toString(fopen("php://memory", "r"));
} catch (ConvertException $exception) {
    echo $exception->getMessage();
}
```

## Development

Run the quality checks locally:

```bash
composer test
```

The CI workflow also validates the package with Composer, runs a PHP syntax check, and analyzes changed PHP files.

## License

The MIT License (MIT). Please see [LICENSE](https://github.com/davidlienhard/convert/blob/master/LICENSE) for more information.
