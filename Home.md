Welcome to the bridge wiki!


### Driver
### Gradle
````gradle
repositories {
    mavenCentral()
    maven { url('https://byncing.eu/repository/betas/') }
}

dependencies {
    implementation('eu.byncing:bridge-driver:1.0.0-BETA')
}
````