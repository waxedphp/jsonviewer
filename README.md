# JSON viewer for WaxedPHP

Shows PHP data as readable, colored JSON in your [WaxedPHP](https://github.com/waxedphp/waxedphp) application. Handy for API responses, logs, settings and debugging.

![Colored JSON with one part closed](doc/screenshot.png)

```php
$waxed->pick('main')->display(['order' => $order], 'order');
```

```html
<!-- order.html -->
<div class="jsonviewer" data-name="order"></div>
```

- **Any PHP value:** arrays, objects, text, numbers, `true`, `false` and `null`
- **Opens and closes:** click `+` or `-` next to an object or a list
- **Links work:** addresses starting with `http://` or `https://` can be clicked
- **Safe with foreign data:** HTML inside your data is shown as text and never run

## Installation

You need a working WaxedPHP application.

```bash
composer require waxedphp/jsonviewer
vendor/bin/wax --install=jsonviewer
```

The second command downloads the JSONView library from npm. It comes from [waxedphpdev](https://github.com/waxedphp/waxedphpdev), which you need only for development and building.

Then add the plugin to your page:

```php
$waxed->plugin->uses('base', 'jsonviewer')->inMethod(__CLASS__, __FUNCTION__);
```

## Usage

### Choose what to show

| Attribute | What is shown |
|---|---|
| `data-name="order"` | One item of your data |
| `data-name="order.customer"` | An item inside another one |
| `data-names="order, customer"` | Several items together |
| none of them | **Everything** the template received |

Always set one of the first three on a public page. Without them, the viewer also shows values you didn't mean to show, such as a CSRF token from `setDefaults()`.

### Open or closed

Inner objects and lists are closed at first. To show them open:

```html
<div class="jsonviewer" data-name="order" data-collapsed="false"></div>
```

### Update it later

`inspire()` shows new data without loading the template again:

```php
$waxed->pick('main')->inspire(['order' => $order]);
$waxed->flush();
```

The viewer changes only when its own data arrives. After an update, inner parts return to how they were at first, open or closed.

### JSON you already have

Text that contains a JSON object or list is formatted too, so you can pass an API response as it is:

```php
$response = file_get_contents('https://api.example.com/orders/1');
$waxed->pick('main')->display(['order' => $response], 'order');
```

Any other text is shown as ordinary text in quotes.

## Colors

Change them in your own CSS:

```css
.jsonviewer .jsonview .prop   { color: #6a1b9a; } /* names */
.jsonviewer .jsonview .string { color: #2e7d32; }
.jsonviewer .jsonview .num    { color: #1565c0; }
.jsonviewer .jsonview .bool   { color: #ef6c00; }
.jsonviewer .jsonview .null   { color: #c62828; }
```

## Good to know

- **Don't send secrets.** Everything you pass to the viewer reaches the browser, including the closed parts. Remove passwords and keys in PHP first.
- **Very large numbers** lose precision in JavaScript, above about 9 quadrillion (16 digits). Send such IDs as text.
- **Empty PHP arrays** are shown as `[ ]`. Use `(object) []` if you want `{ }`.
- **For production,** run `vendor/bin/wax --compile` after every update of this package.

## License

This plugin is available under the MIT license.

It uses the [jquery-jsonview](https://github.com/yesmeck/jquery-jsonview) library by yesmeck, also under the MIT license, which is based on Ben Hollis's [JSONView](https://jsonview.com) extension for Firefox.
