# Configuration files

Avrix provides a configuration file system built in YAML that is very similar to the implementation in [MC Fabric](https://bukkit.org/).

You have the opportunity to use the default `config.yml` and create your own, either using a template or dynamically. `config.yml` must be created from a template. To do this, create a `config.yml` file in the resource root of your project and fill it in, observing the language syntax. The structure should look something like this:

```
PluginProject
└── src
    └── main
        └── resources
            └── config.yml
            └── another_config.yml
            └── ...
```

As an example, let's create and fill in these configuration files. `config.yml`:

```yml
message: Welcome!
```

and `another_config.yml`:

```yml
example: Test example!
```

Now, to load these configs, you need to execute the appropriate methods in the plugin initialization method:

```java
/**
 * Main entry point of the example plugin
 */
public class Main extends Plugin {
    /**
     * Constructs a new {@link Plugin} with the specified metadata.
     * Metadata is transferred when the plugin is loaded into the game context.
     *
     * @param metadata The {@link Metadata} associated with this plugin.
     */
    public Main(Metadata metadata) {
        super(metadata);
    }

    /**
     * Called when the plugin is initialized.
     * <p>
     * Implementing classes should override this method to provide the initialization logic.
     */
    @Override
    public void onInitialize() {
        loadDefaultConfig(); // Loading the configuration file 'config.yml'

        YamlFile anotherConfig = loadConfig("another_config.yml");
        YamlFile testConfig = loadConfig("example/test.yml"); // The object will be created. Without a subsequent call to the 'save' method, the file will not be saved in the directory

        testConfig.save(); // Saving the config to the config directory

        System.out.println("[$] config.yml: " + getDefaultConfig().getString("message")); // Output: [$] config.yml: Welcome!
        System.out.println("[$] anotherConfig.yml new key: " + anotherConfig.getString("example")); // Output: [$] another_config.yml: Test example!

        getDefaultConfig().setString("test", "Hello!"); // Updating the text value using the 'test' key or creating a key with a new value
        getDefaultConfig().save(); // Saving the config to the config directory

        System.out.println("[$] config.yml new key: " + getDefaultConfig().getString("test")); // Output: [$] config.yml new key: Hello!
    }
}
```

All configs are loaded via the `loadConfig(file_path_resource)` method. The exception is the default config `config.yml` it is loaded using the `loadDefaultConfig` method. In the future, the default config can be obtained from the plugin instance by calling the `getDefaultConfig` method.

`loadConfig` and `loadDefaultConfig` perform a similar function - they try to copy a file from the Jar archive to the plugin directory, if it fails, a new 'YamlFile` object is created. If the file exists in the directory, it is loaded without copying. [More YamlFile methods](https://brov3r.github.io/Avrix/com/avrix/utils/YamlFile.html)

`YamlFile` supports nested keys, they are specified with a dot, that is, `server.port` will be equivalent to:

```yml
server:
    port: 27015
```

If you don't want to create templates and do everything dynamically, then the declaration of the config object will remain the same, but the rest will be a little different. Creation occurs through `YamlFile.create(path)`.