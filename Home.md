## Creating a configuration file

```java
YamlConfiguration configuration = new YamlConfiguration(new File("src/main/resources"), "test.yaml");
configuration.load();
```

## Getting values from the configuration file

```yaml
parent:
  key: "value"
```

```java
YamlConfiguration configuration = new YamlConfiguration(new File("src/main/resources"), "test.yaml");
configuration.load();

Object object = configuration.get("parent.key");
```

## Setting values in the configuration file

```java
YamlConfiguration configuration = new YamlConfiguration(new File("src/main/resources"), "test.yaml");
configuration.load();

configuration.set("parent.key", "value");

configuration.save();
```