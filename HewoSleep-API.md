HewoSleep V2 introduce the HewoSleep API so can other developers can use our API for their plugin.

# HEWOSLEEP API
## INSTALLATION GUIDE
### MAVEN
If you are using maven then add this to your `pom.yml`.
```
<repositories>
      <repository>
          <id>jitpack.io</id>
          <url>https://jitpack.io</url>
      </repository>
</repositories>
```
```
<dependency>
       <groupId>com.github.ItsHeroPH</groupId>
       <artifactId>HewoSleep</artifactId>
       <version>2.0-RELEASE</version>
       <scope>provided</scope>
</dependency>
```

### GRADLE
If you are using gradle, just add this to your `build.gradle`.
```
        dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
````
```
        dependencies {
	        implementation 'com.github.ItsHeroPH:HewoSleep:2.0-RELEASE'
	}
```
