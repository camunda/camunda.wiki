The following sections describe how backwards compatibility is maintained in our Java and Go public API, to what extent it is maintained and what you must do if you want to break backwards compatibility.

### Java

Currently, there are four modules that comprise our public API in Java: zeebe-client-java, zeebe-test, zeebe-protocol and zeebe-exporter-api. Breaking changes in any of these modules will be detected by the clirr plugin and fail the build. If these changes are intentional, then you can make clirr ignore them by adding a `<difference>` tag to an XML file titled `ignored-changes.xml`. If there isn't one already, this file should be placed in the module where you want to add the breaking changes. The following is an example of what it can look like:
```xml
<differences>
  <difference>
    <className>io/zeebe/client/ZeebeClient</className>
    <method>void newMethod()</method>
    <differenceType>7012</differenceType>
  </difference>
  ...
</differences> 
```

This would ignore the addition of a method called `newMethod` to the `io.zeebe.client.ZeebeClient` class. The `differenceType` is an error code you can find in clirr's error message. You can see an explanation of each code as well as a larger example of ignoring changes [here](https://www.mojohaus.org/clirr-maven-plugin/examples/ignored-differences.html) and more examples can be found [here](https://github.com/mojohaus/clirr-maven-plugin/blob/master/src/it/MCLIRR-99-skip-ignored/predefined-ignored-differences.xml).

At each release, the `ignored-changes.xml` files will be deleted and the version against which clirr compares the current state will be updated to the release version. If, for some reason, you wish to change the name of the XML file, you must change the `ignored.changes.file` property in `parent/pom.xml` but not in the release scripts.

### Go

In the Go client, every exported symbol in a non-internal package is a part of our public API. It's worth mentioning that Zeebe does not forbid every type of breaking change in its Go code. The reasoning for this can be found [here](https://blog.merovius.de/2015/07/29/backwards-compatibility-in-go.html) but for the purposes of this wiki suffice it to say that we try to provide the [Go1 compatibility guarantee](https://golang.org/doc/go1compat#expectations). Notably, this allows adding fields to structs and method to types. 

Breaking changes are detected with the `gocompat` tool which also allows you to easily ignore changes that fall into the Go1 compatibility guarantee. To use it, you can run the following command in the `clients/go` directory:
```go
gocompat compare --go1compat ./...
```

The previous command will compare the current set of exported symbols against the `.gocompat.json` file present in `clients/go`. This file is re-generated during every release and whenever someone wants to merge backwards-incompatible API changes. You can regenerate it by running the following command in the `clients/go` directory:
```go
gocompat save ./...
```