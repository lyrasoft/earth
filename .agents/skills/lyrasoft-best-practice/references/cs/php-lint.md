# PHP Lint (PHP-CS-Fixer)

## Introduction

Windwalker projects typically use `php-cs-fixer` to check and fix code style.

Projects generally have `friendsofphp/php-cs-fixer` preinstalled, with a `.php-cs-fixer.dist.php` configuration file in the project root. Composer scripts are also typically preconfigured:

```json
"cs-check": "bash bin/php-cs-fixer check --diff",
"cs-fix": "bash bin/php-cs-fixer fix",
```

If these scripts are unavailable, try running `vendor/bin/php-cs-fixer` directly.

LYRASOFT uses PER coding style. For details, see `./php-cs.md`

## Usage

```bash
# Check code style
composer cs-check

# OR
php ./vendor/bin/php-cs-fixer check --diff

# -------

# Fix code style
composer cs-fix

# OR
php ./vendor/bin/php-cs-fixer fix
```

Specify individual files:

```bash
composer cs-check -- --path-mode=intersection packages/cache/src/CachePool.php
composer cs-fix -- --path-mode=intersection packages/cache/src/CachePool.php
```

`--path-mode=intersection` preserves Finder's exclusion settings. After fixing, run the check again and inspect the diff. Running `composer cs-check` / `composer cs-fix` directly scans the entire configured scope; do so only when necessary.

## Configuration

Our PHP-CS-Fixer configuration may look like the following. It supplements conventions that PER does not cover:

```php
return [
    '@PER-CS' => true,

    // Project conventions on top of PER Coding Style
    'declare_strict_types' => true,
    'new_expression_parentheses' => true,
    'new_with_parentheses' => [
        'anonymous_class' => true,
        'named_class' => true,
    ],
    'nullable_type_declaration_for_default_null_value' => true,
    'no_unused_imports' => true,
    'single_quote' => true,
    'trailing_comma_in_multiline' => false,
    'method_argument_space' => [
        'on_multiline' => 'ensure_fully_multiline',
    ],
    'concat_space' => [
        'spacing' => 'one',
    ],
    'array_syntax' => [
        'syntax' => 'short',
    ],
    'phpdoc_align' => [
        'align' => 'vertical',
        'spacing' => 2,
    ],
    'phpdoc_summary' => false,
    'phpdoc_to_comment' => false,
    'yoda_style' => false,
    'increment_style' => false,
    'global_namespace_import' => [
        'import_classes' => null,
        'import_constants' => null,
        'import_functions' => null,
    ],
];
```
