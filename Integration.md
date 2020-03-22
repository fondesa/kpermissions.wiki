You can download a jar from GitHub's [releases page](https://github.com/Fondesa/KPermissions/releases) or grab it from ```jcenter()``` or ```mavenCentral()```.

### Gradle ###

```gradle
dependencies {
    // The core artifact.
    implementation 'com.github.fondesa:kpermissions:3.1.0'
    // If you want the extensions for RxJava 2.
    implementation 'com.github.fondesa:kpermissions-rx2:3.1.0'
    // If you want the extensions for RxJava 3.
    implementation 'com.github.fondesa:kpermissions-rx3:3.1.0'
    // If you want the extensions for the Kotlin coroutines.
    implementation 'com.github.fondesa:kpermissions-coroutines:3.1.0'
}
```

### Maven ###

```xml
<!-- The core artifact. -->
<dependency>
  <groupId>com.github.fondesa</groupId>
  <artifactId>kpermissions</artifactId>
  <version>3.1.0</version>
  <type>pom</type>
</dependency>
<!-- If you want the extensions for RxJava 2. -->
<dependency>
  <groupId>com.github.fondesa</groupId>
  <artifactId>kpermissions-rx2</artifactId>
  <version>3.1.0</version>
  <type>pom</type>
</dependency>
<!-- If you want the extensions for RxJava 3. -->
<dependency>
  <groupId>com.github.fondesa</groupId>
  <artifactId>kpermissions-rx3</artifactId>
  <version>3.1.0</version>
  <type>pom</type>
</dependency>
<!-- If you want the extensions for the Kotlin coroutines. -->
<dependency>
  <groupId>com.github.fondesa</groupId>
  <artifactId>kpermissions-coroutines</artifactId>
  <version>3.1.0</version>
  <type>pom</type>
</dependency>
```