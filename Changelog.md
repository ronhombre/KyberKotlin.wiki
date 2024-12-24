# Changelog

* Update is from the master branch unless it has the suffix 'standard'

## v1.0.0 (LATEST)
* API improvements and removed deprecated methods and classes.
* Finalized with the release of NIST FIPS 203 final document.
* Uses the 1.0.0 version of KeccakKotlin.
* Uses the 0.3.2 version of the KotlinCrypto/SecureRandom library.
* Kotlin 2.0.20.

## v0.9.0
* Deprecated toHex(), toBase64(), toString(), KyberAgreement.encapsulate(), KyberAgreement().decapsulate, and the KyberAgreement class.
* In preparation for the 1.0.0 release, the documentation has been updated to match NIST FIPS 203.

## v0.8.1
* Faster by 14-20% compared to previous version.
* Optimized multiplyNTTs with Karatsuba Multiplication.
* Optimized bitsToBytes and bytesToBits.
* Reduced Barrett Reduction Operations in NTT and invNTT.
* Lazy Montgomery Reduction.

## v0.8.0
* Updated keccak to 0.2.0 which greatly boosted performance by 50-70%! This performance difference is too big to stay in 0.7.x.

## v0.7.1
* Fix non-JvmStatic KyberAgreement.encapsulate.
* Updated keccak to 0.1.3.

## v0.7.0
* Fix unable to use externally generated Kyber keys with KyberAgreement.
* Breaking changes to KyberAgreement constructor and KyberAgreement.encapsulate() is now a static/companion method.

## v0.6.1
* Removed LittleEndians.
* Fixed bug with zero filling in samplePolyCBD. The last byte was not getting zero filled.

## v0.6.0
* Replace KotlinCrypto SHA3 and SHAKE functions with KeccakKotlin.
* Significant performance improvement!

## v0.5.1
* Removed explicit modulus and key length checks for encapsulation and decapsulation.
* Moved modulus check to KyberEncryptionKey's init function.
* Made value classes copyable.
* Implemented .equals().
* Implemented .hashCode().
* Improved documentation.
* Updated secure-random to 0.3.1 to fix bunjs issue.
* Removed unneeded exception classes.
* Improved security by copying mutable byte arrays to prevent malicious modifications.

## v0.5.0
* Raise version number from 0.4.10 to 0.5.0.
* Include NPM package source.
* Gradle build process for NPM.
* Improved test cases for NPM.
* Add custom footerMessage for Dokka.
* Moved package.json to project directory as npm.json.
* Updated my email in pom.xml.
* Automated pom.xml updating of versions to always stay consistent with the Gradle build.
* Moved version numbers into the gradle.properties file.
* Updated dependencies.
* Better build processes.


## v0.4.10
* Sealed KyberKeyGenerator class.
* Updated keyBytes to 'internal' to prevent unwanted modifications.
* Added explicit JvmName for parameters of KyberEncapsulationResult.

## v0.4.9
* BROKEN! I FORGOT TO RUN TEST CASES.

## v0.4.8

* KDocs made for all methods, classes, and parameters.
* Hid sensitive parameters for classes like KyberEncryptionKey.
* Added new KDocs as javadocs. Deleted emptyjavadocs.zip.
* Explicitly reset digests.
* toHex(format: HexFormat) added.
* Added explicitly @throws for methods using external methods that can throw exceptions.
* Change size to length for KyberParameter find methods.
* Explicitly say that Encapsulation Key size was invalid.
* Removed testReturn for Native.
* Explicitly define the gpg key to be used when signing.

## v0.4.7

* Fixed unexposed KyberKeyGenerator.generate() static method for Java.

## v0.4.6

* Fixed duplicate dependencies for dependents.
* jvmFullJar

## v0.4.5

* Zero-fill sensitive data to improve security.

## v0.4.4

* Fixed unexposed encapsulate() and decapsulate() methods in KyberAgreement.

## v0.4.3 (BROKEN)

* Added dependencies for pom file.
* qodana.yaml for Code Analysis.

## v0.4.2

* Faster.
* Replaced SecureRandom.kt with a dedicated external library.

## v0.4.1

* Faster.
* Removed all Double usages.
* Fixed build.gradle.kts.
* Reduced type conversions.
* Q_HALF constant.
* Optimized byteDecode().
* Removed sumOf() and diffOf().
* Longer test for Encrypt/Decrypt.

## v0.4.0

* Edited some comments.
* Improved benchmarks.
* Added new test cases.
* Montgomery Forms and Montgomery Reduction.
* Barrett Reduction.
* Zetas now in Montgomery Form.
* Optimized single bit decompress.
* Negated Q_INV constant.
* More constants

## v0.3.1-standard

* Branchless code where it mattered.

## v0.3.0-standard

* Convert KyberEncryptionKey, KyberDecryptionKey, KyberEncapsulationKey, KyberDecapsulationKey, and KyberCipherText to HEX, BASE64, and BYTES vice-versa.
* Reverted SecureRandom update. #4d08b5f4
* Added tests for conversions.
* KyberEncryptionKey, KyberDecryptionKey, KyberEncapsulationKey, KyberDecapsulationKey, and KyberCipherText all have the fullbytes attribute or getFullBytes() for Java.
* Moved interfaces to their own folder to clean up src directory.
* New KyberParameter fields.
* The standard branch is now a version.

## v0.2.6
* Improved library encapsulation. Hidden internal functions.
* Sealed interfaces.
* Properly set constant values as Inlines.

## v0.2.5
* Use native SecureRandom() for JVM.
* Added JVM-specific Benchmarks.
* Made Key Generation static. No need to instantiate.
* Compiled with Java 1.8.
* Made KeyAgreement.kt and KyberKeyPairGenerator.kt internal.
* Added KDocs for KeyAgreement.
* Updated benchmarks.

## v0.2.4

* Cleaned up and formatted code.
* Optimized minor code.
* Made KyberParameter the central basis for the lengths of ciphertext, encaps key, and decaps key.
* Gradle jvmJar.
* Added warning for use of internal/SecureRandom.

## v0.2.3

* Cleaned up code.
* Added exceptions for encapsulation and decapsulation.

## v0.2.2

* Added parameter values for lengths of cipher, encaps key, and decaps key.
* Added copyright notices.

## v0.2.1

* Code optimizations.
* Benchmarks are added.
* Reorganized Generators.

## v0.2.0

* Encapsulation and Decapsulation succeeds.
* New test cases for algorithms.
* Removed old code based from kyberJCE.

## v0.1.0

* Preparing for transition to debasing from kyberJCE.
* New codes directly derived from FIPS 203 ipd.
* NTT Zetas generator.
* Inverse EXP generator.
* Kotlin Multiplatform capabilities.

## v0.0.1

* It's working a little. Based on kyberJCE.