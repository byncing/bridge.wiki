Welcome to the bridge wiki!

## Get started
````gradle
repositories {
    mavenCentral()
    maven { url('https://byncing.eu/repository/betas/') }
    maven { url('https://byncing.eu/repository/snapshots/') }
}

dependencies {
    implementation('eu.byncing:bridge-driver:1.0.0-BETA')
    implementation('eu.byncing:net-api:1.0.0-SNAPSHOT')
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
### Custom Packet
````java
public class TestPacket extends Packet {

    private String name;
    private int age;

    public TestPacket() {
        super();
    }

    public TestPacket(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public void write(IPacketBuffer buffer) {
        buffer.write("name", name);
        buffer.write("age", age);
    }

    @Override
    public void read(IPacketBuffer buffer) {
        name = buffer.read("name", String.class);
        age = buffer.read("age", Integer.class);
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
````

### Create a Handler

#### You can create a packet handler and intercept all incoming packets.

````java
public class TestHandler implements IPacketHandler<TestPacket> {
    
    @Override
    public void handle(IChannel iChannel, TestPacket packet) {
        System.out.println("name " + packet.getName() + ", age " + packet.getAge());
    }

    @Override
    public Class<? extends Packet>[] getClasses() {
        return new Class[]{TestPacket.class};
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