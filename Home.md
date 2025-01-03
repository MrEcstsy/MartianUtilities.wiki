**This is a walkthrough for each class and how to utilize them.**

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

## General Utilities 
This section will go over the methods in `GeneralUtils.php` and how to use them.

```php
use ecstsy\MartianUtilites\GeneralUtils;
```

### getConfiguration
This is an optimized way of obtaining a configuration from your plugin, normally when calling a config, it would open a new instance, and in most cases this increases server load. This caches the config's for later use

```php
$config = GeneralUtils::getConfiguration(MyPlugin::getInstance(), "config.yml");
$player->sendMessage($config->getNested("welcome.message");
```

### addParticleToPosition
This creates a particle using the `SpawnParticleEffectPacket` this is used to spawn particles in a position using the string name

```php
$position = new Position($x, $y, $z, $world);
GeneralUtils::addParticleToPosition($position, 'minecraft:endrod');
```

### translateTime
This converts the time (seconds) to a more readable format (1w, 2d, 3h, 4m, 5s)

```php
$seconds = 120;
echo GeneralUtils::translateTime($seconds);
```

prints 2m

### getRomanNumeral
Converts the number to a roman numeral

### hasTag
This function checks if an item has a specific named tag with a matching value. It returns true if the tag exists and its value matches the provided value, and false otherwise. The default value to match is "true"

```php
$item = VanillaItems::DIAMOND_SWORD();
if (self::hasTag($item, "enchanted", "true")) {
    echo "The item is enchanted!";
} else {
    echo "The item is not enchanted.";
}
```
