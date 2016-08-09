### General info
MaleOrang provides access to MailChimp API [v3.0](http://developer.mailchimp.com/documentation/mailchimp/reference/overview/) methods from Java code. (It's written on [Kotlin language](https://kotlinlang.org/) itself)

Refer to the [javadoc pages](http://www.javadoc.io/doc/com.ecwid/maleorang/) to learn how to use MaleOrang.

Currently MaleOrang itself has wrappers for a limited number of MailChimp API methods, namely:
* [Members](http://developer.mailchimp.com/documentation/mailchimp/reference/lists/members/) methods
* [Batch Operations](http://developer.mailchimp.com/documentation/mailchimp/reference/batches/) methods

However, it is very easy to [[extend|Extending-API]] the API and add support for any method you need.

### Sample code

[TODO]

### Maven integration

MaleOrang is accessible as maven artifact, just add the following dependency declaration to your pom:

    <dependency>
        <groupId>com.ecwid</groupId>
        <artifactId>maleorang</artifactId>
        <version>3.0-0.9.2</version>
    </dependency>
