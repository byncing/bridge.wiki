## Get started
````gradle
repositories {
    mavenCentral()
    maven { url('https://byncing.eu/repository/betas/') }
}

dependencies {
    implementation('eu.byncing:bridge-driver:1.0.0-BETA')
}
````

## EventManager
### Register Listener

````java
BridgeDriver.getInstance().getEventManager().register();
````

### Call Event

## PacketManager
### Register Handler
## PlayerManager
### Fetch Player
## ServiceManager
### Fetch Service