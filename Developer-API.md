**HewoSleepV2** introduce Developer API. This API allows other developers create a plugin with our plugin

# Installation
## Maven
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
	    <version>2.0.0</version>
	</dependency>
```

## Gradle
```
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
```
```
	dependencies {
	        implementation 'com.github.ItsHeroPH:HewoSleep:2.0.0'
	}
```