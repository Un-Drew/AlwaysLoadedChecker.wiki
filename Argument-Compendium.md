This tool also has a few launch/shortcut arguments that you can use. Each one of these are available both in the UI app, as well as the CLI.

> [!WARNING]
> The syntax of these may change in future versions, and the older syntax may end up being deprecated.

# Mode arguments
Arguments for configuring the mode in which the tool launches.

### Simple mode
`-GAME "Path\To\HatinTime"`

If possible, launches checker in Simple mode using the specified game directory.

### Advanced mode
`-COOKED "Path\To\CookedPackage.u" -COMPILED "Path\To\CompiledPackage.u"`

If possible, launches checker in Advanced mode using the specified cooked & compiled packages.

> [!NOTE]
> The whole `-COMPILED` argument can be omitted, but will prevent the tool from figuring out some things (such as the names of Non-AlwaysLoaded classes).

# Action arguments
Arguments that tell the tool to do something on launch. The checker has to be launched in one of the modes for these to work.

> [!NOTE]
> Unlike the UI, with which the user can interact, the CLI requires one of these for it to be able to do something.

### Class logging
`-LOGCLASSES "Path\To\FileToCreateOrReplace.txt" -CLASSLOGFILTER YourFilterHere`

Once it's done loading, log the classes to the given file path, using the specified filter. The valid filters are `ALL`, `ALWAYSLOADED` and `NONALWAYSLOADED`.
