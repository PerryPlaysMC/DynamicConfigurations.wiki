# DynamicConfigurations wiki
This is the DynamicConfigurations Wiki, it will not cover _everything_ in DynamicConfigurations<br>
but it will cover the custom features in DynamicConfigurations
<br>
***
<br>

# Serialization

**ConfigurationSection Serialization**
```java
DynamicConfigurationManager.registerSerializer(new IDynamicConfigurationSerializer<Location>() {
  @Override
  public Class<Location> type() {
    return Location.class;
  }

  @Override
  public void serialize(IDynamicConfigurationSection configuration, Location o) {
    configuration.set("world", o.getWorld().getName());
    configuration.set("x",o.getBlockX())
      .set("y",o.getBlockY())
      .set("z",o.getBlockZ());
  }

  @Override
  public Location deserialize(IDynamicConfigurationSection configuration) {
    return new Location(Bukkit.getWorld(configuration.getString("world")),configuration.getDouble("x"),configuration.getDouble("y"),
      configuration.getDouble("z"));
  }
});
```
<br>

**String Serialization**

```java
DynamicConfigurationManager.registerSerializer(new IDynamicConfigurationStringSerializer<Location>() {
  @Override
  public Class<Location> type() {
    return Location.class;
  }

  @Override
  public String serialize(Location location) {
    return location.getWorld().getName() + "/" + location.getBlockX() + "/" + location.getBlockY() + "/" + location.getBlockZ();
  }

  @Override
  public Location deserialize(String configuration) {
    String[] split = configuration.split("/");
    return new Location(Bukkit.getWorld(split[0]),Double.parseDouble(split[1]),Double.parseDouble(split[2]),Double.parseDouble(split[3]));
  }
});
```

How to use:
```java
Location location = IDynamicConfigurationSection#get(Location.class, "path");
```

***

<br>

# Configuration options
<br>

`indent` - How many SPACES before each key/section ID (json/yml)
<br>
`autoSave` - Should it save after each #set (json/yml)
<br>
`appendMissingKeys` - [Applys only if a resource exists in the jar] Add missing keys to the user file (json/yml)
<br>
`stringWrap` - [options: ', ", none] The character type for what strings are wrapped in (yml)
