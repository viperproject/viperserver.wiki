# Setting up Viper IDE

## Caching

By-default, Viper IDE tries to cache verification results obtained for each method. When the verifier re-uses verification errors from the cache, it adds the label "(cached)" to the corresponding message. Because the cache is stored in program memory (not on the disk), it will be lost as soon as you close VS Code. 

### Managing the cache

In order to make sure that the most-recent version of the Viper program types into VS Code produces an expected result, it is sometimes convenient to run verification without consulting the cache. For this reason, Viper IDE provides the following two commands: 

* Viper: flush the cache
* Viper: flush the cache for this file

The first command will discard the cache for all Viper files that have been verified in the current VS Code window. The second command will discard the cache only for the currently active Viper file. Note that verification results obtained after flushing the cache will start being cached again. 

### Disabling caching

In some scenarios, it is desirable to entirely switch off caching. This can be done by ensuring the following VS Code settings: 

```json
    "viperSettings.viperServerSettings": {
        "v": "674a514867b1",
        "disableCaching": false,
    }
```

After saving these settings, Viper IDE will not consult the cache anymore, for all new verification requests. 