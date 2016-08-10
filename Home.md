### General info
MaleOrang provides access to [MailChimp API v3.0](http://developer.mailchimp.com/documentation/mailchimp/reference/overview/) methods from Java code. It is a replacement for [ecwid-mailchimp](https://github.com/Ecwid/ecwid-mailchimp/) which has now been deprecated.

MaleOrang is written in [Kotlin language](https://kotlinlang.org/) and can be used with any language which runs on JVM. Refer to the [javadoc pages](https://ecwid.github.io/maleorang/site/javadoc/index.html) for details.

Currently MaleOrang itself has wrappers for a limited number of MailChimp API methods, namely:
* [Members](http://developer.mailchimp.com/documentation/mailchimp/reference/lists/members/) methods
* [Batch Operations](http://developer.mailchimp.com/documentation/mailchimp/reference/batches/) methods

However, it is easy to [[extend|Extending-API]] the API and add support for any method you need.

### Sample code

* [Using an existing method implementation (Java)](https://github.com/Ecwid/maleorang/blob/master/src/test/java/com/ecwid/maleorang/examples/ExistingMethodExample.java) (Java)
* [Using a custom method implementation (Java)](https://github.com/Ecwid/maleorang/blob/master/src/test/java/com/ecwid/maleorang/examples/CustomMethodExample.java) (Java)
* [Using an existing method implementation (Kotlin)](https://github.com/Ecwid/maleorang/blob/master/src/test/java/com/ecwid/maleorang/method/v3_0/members/MembersTest.kt)

### Maven integration

MaleOrang is accessible as maven artifact, just add the following dependency declaration to your pom:

    <dependency>
        <groupId>com.ecwid</groupId>
        <artifactId>maleorang</artifactId>
        <version>3.0-0.9.2</version>
    </dependency>
