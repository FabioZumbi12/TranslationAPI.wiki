## Hook into Translation API


**plugin.yml**:  
Add this to your plugin.yml
```yml
softdepend: [TranslationAPI]
```


**In your main class**:  
```java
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


**Using API**:  
```java
    String translateItemName(String name) {
        if (tapi != null) {
            try {
                // Try to translate from material name
                return tapi.translateItem(Material.valueOf(name.toUpperCase()), "en-us", true);
            } catch (Exception ex1) {
                try {
                    // If is not a material, try to translate a Entity name
                    return tapi.translateEntity(EntityType.valueOf(name.toUpperCase()), "en-us", true);
                } catch (Exception ex2) {
                    // If is not an entity, translate the text as custom type
                    return tapi.translateCustomType(name.toUpperCase(), "en-us", true);
                }
            }
        }
    }
```