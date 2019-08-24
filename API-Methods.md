## API Methods

Available Methods to translate your texts.

```java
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