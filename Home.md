Welcome to the TranslationAPI wiki!

This plugin allow other plugins to translate everything to server language, all online with auto translation system using google and save system for only one time translation, other requests will get from saved strings.

## Maven Setup
Repository:
```xml
<repositories>  
  <repository>  
    <id>translationapi-repo</id>  
    <url>https://raw.githubusercontent.com/FabioZumbi12/TranslationAPI/mvn-repo/</url>  
  </repository>  
</repositories>  
```
Dependency:
```xml
<dependencies>   
  <dependency>  
    <groupId>br.net.fabiozumbi12</groupId>  
    <artifactId>TranslationAPI</artifactId>  
    <version>LATEST</version>  
    <scope>provided</scope>  
  </dependency>   
</dependencies>  
```