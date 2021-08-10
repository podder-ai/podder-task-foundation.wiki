The Podder Task Foundation has a plugin system. Currently, the Podder Task Foundation supports the following 2 types of plugins.

- Object: Add new file/data type support, such as images.
- Command: Add new command to `manage.py`, such as HTTP APIs.

## Get plugin list

The Podder Task Foundation has an [official plugin registry](https://github.com/podder-ai/podder-task-foundation-plugin-registry). You can get the available plugin list and currently installed plugins by Podder CLI.

```
podder plugin list
```

## Install official plugins

If you want to install plugins available on the official registry, you can just use `plugin install` command as following.

```
podder plugin install podder-task-foundation-commands-http
```

Currently, it just does install the specified plugin from the git repository as follows.

```
poetry add git+ssh://git@github.com:podder-ai/podder-task-foundation-commands-http#main
```
