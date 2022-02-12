Welcome to the bridge wiki!

## Get started
````gradle
repositories {
    maven {
        url('http://repo.byncing.eu/snapshots')
        allowInsecureProtocol(true)
    }
}

dependencies {
    implementation('eu.byncing:bridge-driver:1.0.2-BETA')
}
````
&nbsp;
&nbsp;
## EventManager
### Custom listener

#### How to create a listener class.
````java
public class BridgeListener implements IBridgeListener {

    @BridgeHandler
    public void handle(PlayerConnectEvent event) {
        IBridgePlayer player = event.getPlayer();
    }

}
````
&nbsp;
&nbsp;
### Custom event

#### How to create an event classe yourself.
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

### Register Listener, Call Event

#### How to register a listener class.
````java
BridgeDriver.getInstance().getEventManager().register(new BridgeListener());
````
#### How to call an event
````java
BridgeDriver.getInstance().getEventManager().call(new BridgeEvent(service));
````
&nbsp;
&nbsp;
## PacketManager
### Create a Handler

#### You can create a packet handler and intercept all incoming packets.

````java
public class TestHandler implements IPacketHandler<PacketPlayerConnect> {
    
    @Override
    public void handle(IChannel iChannel, PacketPlayerConnect packet) {
        System.out.println("packet handle player connect: " + packet.getName());
    }

    @Override
    public Class<? extends Packet>[] getClasses() {
        return new Class[]{PacketPlayerConnect.class};
    }
}
````

### Register Handler

````java
BridgeDriver.getInstance().getPacketManager().register(new TestHandler());
````
&nbsp;
&nbsp;
## PlayerManager

### Fetch a player
#### So you can fetch bridge player.
````java
IBridgePlayer player = BridgeDriver.getInstance().getPlayerManager().getPlayer("byncing");
````
&nbsp;
&nbsp;
## ServiceManager
### Fetch a service
````java
IBridgeService service = BridgeDriver.getInstance().getServiceManager().getService("Lobby");
````
#### Send a packet via the service
````java
service.sendPacket(new TestPacket("byncing", 19));
````