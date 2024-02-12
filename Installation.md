# Installing KyberKotlin

As a Kotlin Multiplatform(KMM) library, KyberKotlin has many ways it can be installed. As of now, we support JVM(Kotlin, Java, Android).

## JVM (Kotlin, Java, Android)

**Requirements: JAVA 8+**

NOTE: if _implementation_ does not work, replace with _compile_.

### Gradle through Maven

`build.gradle`

```groovy
dependencies {
    implementation 'asia.hombre:kyber:0.4.7'
}
```

### Gradle Kotlin through Maven

`build.gradle.kts`

```kotlin
dependencies {
    implementation("asia.hombre:kyber:0.4.7")
}
```

### Gradle as a JAR

`build.gradle`

```groovy
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
}
```

**NOTE: If you already have this line of code, you can omit it and skip to copying the JAR file into the correct directory.**

Download a JAR file from [Releases](https://github.com/ronhombre/KyberKotlin/releases) and copy it into `libs/` of your project directory. Bonus points if you can change the directory to wherever you want.

### Gradle Kotlin as a JAR

`build.gradle.kts`

```kotlin
dependencies {
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.jar"))))
}
```

**NOTE: If you already have this line of code, you can omit it and skip to copying the JAR file into the correct directory.**

Download a JAR file from [Releases](https://github.com/ronhombre/KyberKotlin/releases) and copy it into `libs/` of your project directory. Bonus points if you can change the directory to wherever you want.

### Maven

`pom.xml`

```xml
<dependency>
    <groupId>asia.hombre</groupId>
    <artifactId>kyber</artifactId>
    <version>0.4.7</version>
</dependency>
```

## Hello World for KyberKotlin

Now that you are done with the installation, you may move on to testing if the library works for you.

### Kotlin

```kotlin
import asia.hombre.kyber.KyberAgreement
import asia.hombre.kyber.KyberKeyGenerator
import asia.hombre.kyber.KyberParameter

//Generate keys
//This would be done in their own systems
val keyPairAlice = KyberKeyGenerator.generate(KyberParameter.ML_KEM_512)
val keyPairBob = KyberKeyGenerator.generate(KyberParameter.ML_KEM_512)

val agreementAlice = KyberAgreement(keyPairAlice)

//Bob sends his encapsulation key to Alice
//Alice uses it to encapsulate a Secret Key
val cipherTextAlice = agreementAlice.encapsulate(keyPairBob.encapsulationKey)

val agreementBob = KyberAgreement(keyPairBob)

//Alice sends the Cipher Text to Bob
//Bob decapsulates the Cipher Text
val secretKeyBob = agreementBob.decapsulate(cipherTextAlice.cipherText)

//Alice generated the Secret Key
println("[" + cipherTextAlice.secretKey.joinToString(", ") + "]")
//Bob decapsulated the same Secret Key
println("[" + secretKeyBob.joinToString(", ") + "]")

//secretKeyBob == cipherTextAlice.secretKey
```

### Java

```java
import asia.hombre.kyber.KyberKeyGenerator;
import asia.hombre.kyber.KyberKEMKeyPair;
import asia.hombre.kyber.KyberParameter;
import asia.hombre.kyber.KyberAgreement;
import asia.hombre.kyber.KyberEncapsulationResult;

//Generate keys
//This would be done in their own systems
KyberKEMKeyPair keyPairAlice = KyberKeyGenerator.generate(KyberParameter.ML_KEM_512);
KyberKEMKeyPair keyPairBob = KyberKeyGenerator.generate(KyberParameter.ML_KEM_512);

KyberAgreement agreementAlice = new KyberAgreement(keyPairAlice);

//Bob sends his encapsulation key to Alice
//Alice uses it to encapsulate a Secret Key
KyberEncapsulationResult encapsResult = agreementAlice.encapsulate(keyPairBob.getEncapsulationKey());

KyberAgreement agreementBob = new KyberAgreement(keyPairBob);

//Alice sends the Cipher Text to Bob
//Bob decapsulates the Cipher Text
byte[] decapsSecretKey = agreementBob.decapsulate(encapsResult.getCipherText());

//Alice generated the Secret Key
System.out.println(Arrays.toString(encapsResult.getSecretKey()));
//Bob decapsulated the same Secret Key
System.out.println(Arrays.toString(decapsSecretKey));

//encapsResult.getSecretKey() == decapsSecretKey
```

### Expected Similar Output:

```
[91, 119, -51, 71, -106, 30, -66, 47, 53, -7, -119, -38, -78, 61, -27, 44, -15, -47, -115, -92, -26, -120, 124, -17, -121, 83, 0, -57, -71, 118, 2, -31]
[91, 119, -51, 71, -106, 30, -66, 47, 53, -7, -119, -38, -78, 61, -27, 44, -15, -47, -115, -92, -26, -120, 124, -17, -121, 83, 0, -57, -71, 118, 2, -31]
```

Of course, your output will vary, but these two output values should be 100% the same for you. Otherwise, something went wrong. Please review the [Documentation](https://kyber.hombre.asia) or [Open an issue](https://github.com/ronhombre/KyberKotlin/issues) for us to fix it.

## Conclusion

If everything looks good, you may use KyberKotlin as you may deem fit. ~~Notice how Java code is more verbose than Kotlin code. I hate it.~~

For more examples, visit our [Documentation](https://kyber.hombre.asia) website.
