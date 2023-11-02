## Server Config
**Available since Biomancy v2.2.3.0**

```toml
# biomancy-server.toml

[recipes]
	#Determines if the BioForge recipes need to be unlocked to be able to craft them
	doBioForgeRecipeProgression = true

[trades]
	#Determines if villagers will sell biomancy items
	addTradesToVillagers = true
	#Determines if wandering traders will sell biomancy items
	addTradesToWanderingTrader = true
```
Please note that server configs are world specific (and synced from server to client). To apply the same config to each newly created world (in singleplayer) add a `biomancy-server.toml` config into the global `defaultconfigs` folder.