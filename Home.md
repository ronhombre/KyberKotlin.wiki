# Welcome to the KyberKotlin repository

## Get Started

KyberKotlin is a serious project, and special care and attention needs to be given to it, just like having your own child. If you want to contribute, be prepared to be a parent! That goes the same way when using it. Library users must ensure they update regularly to mitigate security-related risks. Your child ~~KyberKotlin~~ needs to learn how to protect itself against bad people and ~~hackers~~.

### Recommendations

* Kotlin 2.2.21 (Preferably. Will work with older Kotlin versions.)
* Java 8+ (Has not been tested below Java 8. It may work at your own risk.)
* Gradle 8.0+ (Should work with any Gradle Version)

### [Installation](./Installation)

If you're here to use a Kotlin Multiplatform library for ML-KEM(Kyber), here are the steps to install it as a dependency.

### [Documentation](./Documentation)

After installation, please view the docs to get a good grasp of how the KyberKotlin library works. We are confident you don't need to because of the intuitive design of the methods and classes, but if you have doubts, go read it.

### [Building](./Building)

All the source codes for KyberKotlin are readily available in the repository. You may build it however you want as long as you abide by our [Apache v2 License](https://github.com/ronhombre/KyberKotlin/blob/master/LICENSE.txt).

## Standard vs Master

There are two releasing branches for KyberKotlin; "standard" and "master". These two have different yet similar code bases. They do the same thing, but they do it differently.

> [!NOTE]
> At the moment, the standard branch has not been updated. It still follows the initial public draft.

### Standard

* Follows [NIST FIPS 203 ipd](https://csrc.nist.gov/pubs/fips/203/ipd) Standard.
* No optimizations.
* Less secure.

The "standard" branch best suits those who want to implement or study NIST FIPS 203 ipd as it works out of the box.

### Master

* Works like [NIST FIPS 203 Final](https://csrc.nist.gov/pubs/fips/203/final).
* Greatly optimized.
* Security fixes.
* Before any changes are released, this is tested against Bouncy Castle's Java implemention of ML-KEM 1 million times or more for each parameter set.

The "master" branch is best suited for real-world use cases as it is faster and better in every way. The downside is that "master" code is harder to read as optimization and security fixes are added.

## Contributing

KyberKotlin may seem like a simple and small library, but it deals with security, and no one will use it if it is vulnerable to malicious attacks. Thus, we need many people who have different ideas, views, and experiences to make this library as secure and performant as possible.

### [Guide to Contributing](./Contributing)

As its own repository, KyberKotlin has its own rules regarding contribution. These rules may not be strictly implemented, but it's best if everyone abides by them to keep the codebase clean and maintainable for the foreseeable future.

### [Security Contribution](<./Security Contribution>)

Coders are humans. We make mistakes. All codebases will inevitably experience their fair share of security-related problems; the bigger they grow, the more sensitive they become. Please follow the guidelines on privately reporting security-related problems to speed up their resolution.

### [Feature Requests](<./Feature Requests>)

If you have a neat idea and think KyberKotlin needs to have it, don't be afraid to create a discussion post.

## Supporting the Project

This project is run by real people who have responsibilities in real life. If you want to show your appreciation, please contact [Ron Lauren Hombre](https://www.linkedin.com/in/rlhombre/) on Linkedin.
