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

# Events
## User Events
### UserAddedEvent
[UserAddedEvent](https://github.com/ItsHeroPH/HewoSleep/blob/2.0.0/src/main/java/com/github/itsheroph/hewosleep/api/events/user/UserAddedEvent.java#L5) fires when user is added to the [UserManager](https://github.com/ItsHeroPH/HewoSleep/blob/2.0.0/src/main/java/com/github/itsheroph/hewosleep/models/managers/UserManager.java#L18)

[SleepUser](https://github.com/ItsHeroPH/HewoSleep/blob/2.0.0/src/main/java/com/github/itsheroph/hewosleep/models/SleepUser.java#L15) **getUser()**

returns the user that added to the manager


***

### UserBuffsReceivedEvent
[UserBuffsReceivedEvent](https://github.com/ItsHeroPH/HewoSleep/blob/2.0.0/src/main/java/com/github/itsheroph/hewosleep/api/events/user/UserBuffsReceivedEvent.java#L8) fires when user received a buff after the night skipped.

`SleepUser` **getUser()**

returns the user that received a buff

`List<PotionEffect>` **getBuffs()**

returns the list of buff that user received
