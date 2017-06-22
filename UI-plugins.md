# General
UI looks for plugins (directories containing an index.js file) in specified directories. By default directory `UI/client/plugins` is searched. More directories to look in can be added by command-line argument `--pluginSearchPath`.

The `index.js` files of the found plugins is added as entry-points in the webpack config, and thus they will be added to the JS bundle sent to the client browser.

# Architecture
`UI/client/lib/plugin_util.js` is the interface between the UI and the plugins and vice versa.
1. Each plugin must call `registerPlugin()` from `plugin_util` to register itself.
2. UI `client.js` will start all plugins by calling `startPlugins()` from `plugin_util`.
3. Now the plugin is ready to be used by UI client components. Currently the client components uses `getPluginProp(key)` for getting plugin properties.

## Plugin API
### `registerPlugin(name, PluginClass)`
Register plugin.

Caller: plugin

### `getRegisteredPluginNames() -> [string]`
Get names of all registered plugins

Caller: UI

### `startPlugins()`
Start registered plugins, called once during UI startup.

Caller: UI

### `getPluginProp(key) -> [object]`
Query plugins for a specific property indexed by parameter key.

For example the UI TypeCard component queries the plugins for the key `ui.type_card.component.TYPE_ID` where `TYPE_ID` is for example `artifactrepo.artifact`. If any external artifactrepo backend stores additional properties in an artifact a plugin can implement a DataCard for this and return the specific card component for `ui.type_card.component.artifactrepo.artifact`. 

Caller: UI