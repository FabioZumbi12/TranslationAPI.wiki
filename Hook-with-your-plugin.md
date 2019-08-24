## Hook into Translation API


**plugin.yml**:  
Add this to your plugin.yml
```
softdepend: [TranslationAPI]
```


**In your main class**:  
```
import br.net.fabiozumbi12.translationapi.TranslationAPI;
import br.net.fabiozumbi12.translationapi.TranslationCore;

private static TranslationCore tapi;

    @Override
    public void onEnable() {

        Plugin p = Bukkit.getPluginManager().getPlugin("TranslationAPI");
        if (p != null && p.isEnabled()) {
            tapi = TranslationAPI.getAPI();
            getLogger().info("Translation API found. We will use for translations.");
        }

    }
```