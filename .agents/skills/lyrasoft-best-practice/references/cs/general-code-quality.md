# LYRASOFT General Code Quality Standards

These baseline standards are language-agnostic. Apply them according to the language being reviewed. Unless a rule specifies a language, it applies to all languages.

## Add comments for behaviors and code blocks

Even if most of the code is not human-written, add comments where possible to clarify its intent and behavior. Prefer English.

Comments may be used to:
- Clearly separate large scopes; a long divider such as `------` may be used.
- Describe the behavior and intent of individual small or medium-sized blocks.
- Explain the reason for complex logic or regular expressions and the problem they solve.
- Use a simple noun phrase to label a medium or large block.
- Explain complex logic in detail, including its reason, purpose, and intent.

Avoid:
- Overly detailed, elementary-style comments.
- Commenting every line.

```scss
// Features
// ------------------------------
.l-section--features {
    // The background pattern
    &::after {
        background: url('...') repeat; // <-- the background image's purpose is unclear, so add a brief comment
    }

    header .title {} // <-- no need to comment on every element

    // Feature Sliders <-- A small or medium-sized block may use a simple noun phrase as its label.
    .c-feature-sliders {
      &__title {}
      &__previous {}
      &__next {}
      &__pagination {}
    }
}
```

```scss
// This is the logo and navigation under the header section

// This is 1 + 2 = 3

// Add a background image here
```

## Avoid compressing logic into a single line

Write the logic clearly, one step at a time. Do not omit variables just to save lines unless the logic is simple:

```php
// Bad
foreach ([
    'foo',
    'bar',
    'baz',
    'qux',
] as $item) { ... }

// OK
foreach ([3, 7, 9, 11] as $id) { ... }

// Good
$items = [...];

foreach ($items as $item) { ... }
```

Similar logic does not need to be forced into a loop; write it clearly, one line at a time:

```php
// Bad
foreach (['tab1', 'tab2', 'tab3'] as $tab) {
    $tabManager->createTab(id: $tab, title: ucfirst($tab), icon: 'icon-' . $tab);
}

// Good
$tabManager->createTab(id: 'tab1', title: 'Tab 1', icon: 'icon-tab1');
$tabManager->createTab(id: 'tab2', title: 'Tab 2', icon: 'icon-tab2');
$tabManager->createTab(id: 'tab3', title: 'Tab 3', icon: 'icon-tab3');
```

## Avoid nested ternary operators

```php
// Bad
$foo = $bar ? ($baz ? 'foo' : 'bar') : 'baz';

// Good
if ($bar) {
    $foo = $baz ? 'foo' : 'bar';
} else {
    $foo = 'baz';
}
```

## Avoid operations when types are unclear

```php
// In PHP, use PHPDoc where appropriate

/** @var FooType $foo */
$foo = $bar->getFoo(); // <-- when the return type may be dynamic

/** @var array{ id: int, title: string } $details */
$details = $baz->details; // <-- prefer array shapes for array types
```

```ts
// In TypeScript, use type definitions where appropriate
interface FooType { id: number; title: string };

type ExtendedFooType = FooType & { description: string };
```
