Welcome to the TranslationAPI wiki!

This plugin allow other plugins to translate everything to server language, all online with auto translation system using google and save system for only one time translation, other requests will get from saved strings.

## Maven Setup

**Repository:**  
TranslationAPI is hosted on Maven Central

```xml
<dependencies>
    <dependency>
        <groupId>io.github.fabiozumbi12</groupId>
        <artifactId>TranslationAPI</artifactId>
        <version>1.2</version>
    </dependency>

    <!-- Import Javadocs -->
    <dependency>
        <groupId>io.github.fabiozumbi12</groupId>
        <artifactId>TranslationAPI</artifactId>
        <version>1.2</version>
        <classifier>javadoc</classifier>
    </dependency> 
</dependencies>  
```

### Gradle:
```
repositories {
    mavenCentral()
    maven { url = 'https://s01.oss.sonatype.org/content/repositories/snapshots/' } // Only for snapshots
}

dependencies {
    compileOnly ("io.github.fabiozumbi12:TranslationAPI:1.2")
}
```