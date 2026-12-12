# PHP Code Style

# Introduction

LYRASOFT uses [PER](https://www.php-fig.org/per/coding-style/) as its primary coding standard.

The remainder of this document adds conventions that are not covered by PER. For any convention not listed here, or whenever this document conflicts with PER, follow PER.

This Markdown file lists only conventions that PHP-CS-Fixer does not handle automatically.

# Formatting

## Line breaks

### Blank line before `return`

Always leave a blank line before the `return` keyword.

```php
$result = $db->loadObject();

return $result;
```

### Program logic

During development, it is recommended to leave a blank line between different logical operations. Also leave blank lines immediately before and after a parenthesized scope.

Do not add blank lines between consecutive variable assignments.

Example:

```php
if ($avoid) {
    $filter = $this->getState('filter', []);
    $search = $this->getState('search');
    $data   = $this->getState('data', []);
    $table  = $this->getTable();

    $table->bind($data);

    $table->check();

    $table->store();
}
```

## Trailing commas on multiline constructs

Trailing commas are allowed in multiline arrays, function arguments, and parameter declarations:

```php
$array = [
    'foo',
    'bar',
];
```

# Conditional syntax

## Strict comparisons

Use the triple-equals operators (`===` or `!==`) whenever the type is known to be stable; they are more performant. Use `==` or `!=` only when the variable being checked may have a changing type (for example, `'1'` versus `1`).

Use `$var === null` instead of `is_null()` for better performance.

When you know a value is an array, use `$var === []` instead of `!count($var)` or `empty($var)` to check for an empty array; this is also more performant.

Use this rule for other cases not listed here.

### Keep it simple

Avoid confusing users with multiple negations:

```php
if (!$allowNull && !(($value !== null) && ($value !== ''))) {
}
```

## Line wrapping

For most function calls, function declarations, and similar constructs, it is recommended to wrap lines longer than 120 characters and put each argument on its own line.

```php
$foo = $this->getFoo(
    $bar,
    $baz,
    $qux
);
public function getFoo(
    string $bar,
    string $baz,
    string $qux
): string {}
```

PER allows the following style, but we prefer the version below:

```php
// OK
foo($aLongParameter1, $aLongParameter2, [
    'a' => 1,
    'b' => 2,
], $aLongParameter3);

// Better
foo(
    $aLongParameter1,
    $aLongParameter2,
    [
        'a' => 1,
        'b' => 2,
    ],
    $aLongParameter3
);
```

## PHP-CS-Fixer

See `./php-lint.md`.

## Original sources

(Use Atlassian MCP)

- <https://lyrasoft.atlassian.net/wiki/x/h4BNbg>
