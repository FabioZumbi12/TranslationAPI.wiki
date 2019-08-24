Welcome to the TranslationAPI wiki!

This plugin allow other plugins to translate everything to server language, all online with auto translation system using google and save system for only one time translation, other requests will get from saved strings.

## Maven Setup
Repository:
```
<repositories>  
  <repository>  
    <id>translationapi-repo</id>  
    <url>https://raw.githubusercontent.com/FabioZumbi12/TranslationAPI/mvn-repo/</url>  
  </repository>  
</repositories>  
```
Dependency:
```
<dependencies>   
  <dependency>  
    <groupId>br.net.fabiozumbi12</groupId>  
    <artifactId>TranslationAPI</artifactId>  
    <version>LATEST</version>  
    <scope>provided</scope>  
  </dependency>   
</dependencies>  
```

## API Methods
```
    /**
     * Translation for custom Texts or Messages like a plugin or specific messages
     * @param category The plugin name or category
     * @param text The text to translate
     * @param from Translate from (e.g. "en-us")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateCustomText(String category, String text, String from, boolean save)

    /**
     * Translation for custom Texts or Messages like a plugin or specific messages
     * @param category The plugin name or category
     * @param text The text to translate
     * @param from Translate from (e.g. "en-us")
     * @param to Translate to (e.g. "pt-br")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateCustomText(String category, String text, String from, String to, boolean save)

    /**
     * Translate some text
     * @param text The text to translate
     * @param from Translate from (e.g. "en-us")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateText(String text, String from, boolean save) 

    /**
     * Translate some text
     * @param text The text to translate
     * @param from Translate from (e.g. "en-us")
     * @param to Translate to (e.g. "pt-br")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateText(String text, String from, String to, boolean save)

    /**
     * Translate material name
     * @param material The Material
     * @param from Translate from (e.g. "en-us")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateItem(Material material, String from, boolean save)

    /**
     * Translate material name
     * @param material The Material
     * @param from Translate from (e.g. "en-us")
     * @param to Translate to (e.g. "pt-br")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateItem(Material material, String from, String to, boolean save) 

    /**
     * Translate entity types
     * @param entityType The entity type
     * @param from Translate from (e.g. "en-us")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateEntity(EntityType entityType, String from, boolean save)

    /**
     * Translate entity types
     * @param entityType The entity type
     * @param from Translate from (e.g. "en-us")
     * @param to Translate to (e.g. "pt-br")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateEntity(EntityType entityType, String from, String to, boolean save)

    /**
     * Translate some custom type, normally separated with _ (underline)
     * @param typeName The custom type name
     * @param from Translate from (e.g. "en-us")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateCustomType(String typeName, String from, boolean save)

    /**
     * Translate some custom type, normally separated with _ (underline)
     * @param typeName The custom type name
     * @param from Translate from (e.g. "en-us")
     * @param to Translate to (e.g. "pt-br")
     * @param save Save translation on Database
     * @return Translated text
     */
    public String translateCustomType(String typeName, String from, String to, boolean save)

```