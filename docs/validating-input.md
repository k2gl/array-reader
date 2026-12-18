# Reading untrusted input

For incoming request data, require values that must be present, and apply defaults
only where the application can safely continue with a missing or invalid value.

```php
use K2gl\ArrayReader\ArrayReader;

$input = ArrayReader::of(['page' => '2', 'limit' => '25']);
$page = $input->int('page');
$limit = $input->intOr('limit', 20);

if ($page < 1 || $limit < 1 || $limit > 100) {
    throw new InvalidArgumentException('Invalid pagination');
}
```

Conversion and domain validation are separate operations. The reader can detect
missing keys and invalid integer representations. The application still defines
the allowed numeric range and other business constraints.

Use `StrictArrayReader` for decoded JSON when a JSON string such as `"2"` must be
rejected as an integer. Use `has()` to distinguish missing keys from present
values, including `null`, before choosing a default. Treat an `Or` accessor as
an explicit policy to accept either missing or incompatible input.

See the [casting reference](../README.md#safe-casting-reference-arrayreader) and
[error handling](../README.md#error-handling) for conversion behavior.
