## Registering
Register the library.

```php
use ecstsy\MartianUtilities\UtilityHandler;

public function onEnable(): void {
    if (!UtilityHandler::isRegistered()) {
        UtilityHandler::register($this);
    }
}
```