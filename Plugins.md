Custom plugins can be added to Kotahi, to extend the functionality of the platform. 

## Define Plugin
In order to register and define your Plugin with Kotahi, the plugin manifest (`packages/server/config/plugins/plugins_manifest.json`) needs to be updated with the target `groupName` and relevant plugin details. Here is an example plugin manifest (which is also provided at `packages/server/config/plugins/example_plugins_manifest.json`):
```
[
  {
    "groupName": "kotahi",
    "plugins": [
      {
        "name": "Example Plugin 1 (a Wax Editor plugin)",
        "folderName": "example_plugin_1",
        "targetWaxEditors": ["manuscript", "production", "form", "chat"]
      },
      {
        "name": "Example Plugin 2 (a mauscript-import plugin)",
        "folderName": "example_plugin_2"
      }
    ]
  }
]
```

The `folderName` is relative to the current `/plugins` folder.

## Mounting Plugin
With Docker, your plugin can be mounted as a volume, and placed at the target `folderName`. The plugin must be accessible locally from your working machine. 

In your `docker-compose.yml`, add the following line:
```
services:
  server:
    volumes:
      ...
      - <path to local plugin>:/home/node/app/config/plugins/<target folderName>
```