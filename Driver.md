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
public class BridgeListener implements IBridgeListener {

    @BridgeHandler
    public void handle(PlayerConnectEvent event) {
        IBridgePlayer player = event.getPlayer();
    }

}
````

````java
BridgeDriver.getInstance().getEventManager().register(new BridgeListener());
````

### Call Event

## PacketManager
### Register Handler
## PlayerManager
### Fetch Player
## ServiceManager
### Fetch Service