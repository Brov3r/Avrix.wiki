# Patches

Avrix implements a system for making changes to game files in runtime. This mechanics is very similar to the implementation of [MC Mixin](https://github.com/SpongePowered/Mixing ), but it works at the expense of the `Java Agent` + [`Javassist`](https://github.com/jboss-javassist/javassist)

## Create patch

To start modifying game files, first of all you need to create a class, for example, `PatchGameServer`, which extends the abstract class `ClassTransformer` from the Avrix package. Let's create it in the 'patches' directory:

```java
/**
 * Game file patch class main entry point
 */
public class PatchGameServer extends ClassTransformer {
    /**
     * Constructor for creating a {@link ClassTransformer} object.
     * It is necessary to specify the constructor without arguments.
     */
    public PatchGameServer() {
        super("zombie.network.GameServer"); // the full name of the class being modified
    }

    /**
     * Method for performing class modification.
     * The implementing method must contain the logic for modifying the target class.
     */
    @Override
    public void modifyClass() {
        getModifierBuilder().modifyMethod("main", (ctClass, ctMethod) -> {
            try {
                ctMethod.insertBefore("{System.out.println(\"Inject from example plugin!\");}");
            } catch (CannotCompileException e) {
                throw new RuntimeException(e);
            }
        });
    }
}
```

Now it needs to be registered. This can be done by specifying the path to `metadata.yml`:
```yaml
name: "Example plugin"
id: "example-plugin"
description: "Example plugin description."
author: "Brov3r"
version: "%PROJECT_VERSION%" # Do not change it, as it is inserted automatically when building the project
environment: "server" # or client, or both
license: "MIT"
contacts: "https://github.com/brov3r/"
patches:
  - "com.example.plugin.patches.PatchGameServer" # The full path of the package is specified without the file extension
entrypoints:
  - "com.example.plugin.Main"
dependencies:
  pz-core: ">=41.78.16"
  avrix-loader: ">=1.3.0"
```

Now, when the server is loaded, before the main initialization of the plugin, all patches specified in `patches` in `metadata.yml` will be applied. In our case, when initializing the server, a message will be displayed: `Inject from example plugin!`

## More about modifications

Any modification of the class occurs in the `public void modify Class()` method, which is redefined from the abstract parent. To modify the methods, you need to get the `ModifierBuilder` by calling the `getModifierBuilder` method. 

**IMPORTANT!** Don't call the `build` method! It is called automatically! 

In addition to calling the `modifyMethod` method for modification, you can also save an intermediate modified file via `saveFile`, it will be saved in the root directory of the game/server in the `debug` folder. This is useful when developing and tracking changes.

Learn more about how to modify a class/method via javassist [here](https://www.javassist.org/tutorial/tutorial.html )