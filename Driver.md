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

#### How to create a listener class
````java
public class BridgeListener implements IBridgeListener {

    @BridgeHandler
    public void handle(PlayerConnectEvent event) {
        IBridgePlayer player = event.getPlayer();
    }

}
````

#### How to create an event classe yourself
````java
public class BridgeEvent implements IEvent {

    private final IBridgeService service;

    public BridgeEvent(IBridgeService service) {
        this.service = service;
    }

    public IBridgeService getService() {
        return service;
    }
}
````
#### How to register a listener class
````java
BridgeDriver.getInstance().getEventManager().register(new BridgeListener());
````
#### How to call an event
````java
BridgeDriver.getInstance().getEventManager().call(new BridgeEvent(service));
````

### Call Event

## PacketManager
### Register Handler
## PlayerManager
### Fetch Player
## ServiceManager
### Fetch Service