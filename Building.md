# # How to build KyberKotlin

### Requirements

* Java 8 JDK
  * [Amazon Corretto](https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/downloads-list.html)
  * [Azul](https://www.azul.com/downloads/?version=java-8-lts&package=jdk#zulu)
  * [Oracle](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html)
* Kotlin 2.2.21
* Gradle 8.0+
  * Gradle 8.2
    * For compatibility, use the same Gradle version we use. (Though, you are free to test other Gradle versions. If there's any issues, please tell us!)
* [Git](https://www.git-scm.com/downloads)

### Recommendations

* [IntelliJ Idea Ultimate / IntelliJ Community Edition](https://www.jetbrains.com/idea/download/)
  - This is the IDE used to develop KyberKotlin. It's best you use it to have the same experience as the developers.

## Building

### Cloning the repository

To clone *master* branch:

```bash
git clone https://github.com/ronhombre/KyberKotlin.git
```

To clone *standard* branch:

> [!NOTE]
> I don't recommend this unless you are a researcher.

```bash
git clone -b standard https://github.com/ronhombre/KyberKotlin.git
```

If you don't have git, please download it in your system.

**For IntelliJ users:**

Click **`Get from VCS`** or **`Get from Version Control`** and put in the KyberKotlin repository `https://github.com/ronhombre/KyberKotlin.git`.

To switch to the *standard* branch, open the Git tab and **`Checkout`** the *standard* branch.

### Running Tests

Run this command in the project directory:

```bash
./gradlew :cleanJvmTest :jvmTest --tests "asia.hombre.kyber.Tests"
```

Or you can add `:cleanJvmTest :jvmTest --tests "asia.hombre.kyber.Tests"` to your Run Configurations under Gradle.

### Building a JVM Jar

Run this command in the project directory:

```bash
./gradlew :jvmJar
```

Or you can directly run `jvmJar` using Gradle.

This creates a JAR file in `build/libs/`.

### Building a JVM Maven Bundle

**NOTE: THIS PROCESS REQUIRES A GPG SECRET KEY. IF YOU DON'T KNOW WHAT THAT IS, YOU DON'T HAVE TO BUILD A MAVEN BUNDLE.**

1.) Add your GPG values in `gradle.properties` file:

```
signing.keyId=YOUR_ID
signing.password=YOUR_PASSWORD
signing.secretKeyRingFile=LOCATION_OF_YOUR_SECRETKEY.kbx
```

**DO NOT FORGET TO EXCLUDE YOUR CHANGES TO `gradle.properties` WHEN SUBMITTING A PULL REQUEST!**

2.) Modify the `pom.xml` file to fit your needs. As of the moment, it has values for the default KyberKotlin maven package.

3.) To make the bundle, run this command in the project directory:

```bash
./gradlew :bundleMaven
```

Or you can directly run `bundleMaven` using Gradle.

This creates a maven bundle zip file in `maven/`. It automatically runs the `jvmJar` as part of its process so any recent changes will be included into the bundle. Everything is handled perfectly by the Gradle Task.

4.) Submit the bundle to your maven repository of choice.
