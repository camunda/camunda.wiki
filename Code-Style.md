The Zeebe code style is a fork of the [Google Java Style](https://google.github.io/styleguide/javaguide.html); it is essentially a direct copy with a few modifications; for anything not mentioned here, refer to their original guide.

## Zeebe Java Code Style

### Logging

Refer to https://github.com/camunda-cloud/zeebe/wiki/Logging for logging guidelines.

### Source File Structure

#### Ordering of Class Content

Top-level class/interface/enum contents should be ordered according to a slightly modified version of the [Oracle Java Convention](https://www.oracle.com/technetwork/java/codeconventions-141855.html#1852), that is:

1. Static fields, in order of visibility
1. Static initialization block
1. Instance fields, in order of visibility
1. Instance initialization block
1. Constructors
1. Methods
    1. Overridden methods must be grouped together
1. Inner static classes, in order of visibility
1. Inner interfaces, in order of visibility 
1. Inner enums, in order of visibility
1. Inner classes, in order of visibility

Note that while we don't enforce an ordering for instance methods, it's recommended to group them together based on functionality.

### Programming Practices

#### Favor final modifier

To be consistent and to make it easy, we decided to mark everything as final, if possible.
This includes concrete classes, fields, parameters, local variables.
For classes, we prefer composition over inheritance. For fields/parameters/variables, we prefer immutability over mutability.

#### Var keyword usage

We consider `var` a useful keyword. Use it according to the [recommended guidelines](https://openjdk.java.net/projects/amber/LVTIstyle.html).

#### This keyword usage

We don't use `this` when it is not required.

#### Default/Package-Private visibility

We consider default (package-private) visibility of classes as useful to limit the visibility within a module and from other modules (as long as we find something better like Java's Jigsaw). 

Be careful when using the default visibility for testing purposes. It can couple tests too close to the implementation. 

#### Equals/Hashcode implementations

We use the IntelliJ IDEA [default template](https://www.jetbrains.com/help/idea/generating-code.html#generate-equals-hashcode) to generate the `equals()` and `hashcode()` methods.

#### Garbage free

Favor maintenance over performance.
In the beginning of the project, Zeebe followed a garbage-free approach (pre-allocating objects and re-using these).
With the evolution of Java and garbage-collection, we realized this is no longer necessary.
Since, we've stepped back from this approach.
However, we still do this for heavy objects (i.e. it takes a long time to create these objects, e.g. Record objects, big buffers, etc).

#### Deprecate home grown solutions

Favor mature well-maintained solutions over homegrown code.
Historically, Zeebe tried to be dependency-free.
This is hard to maintain and takes focus away from what matters.
When we find well-maintained mature solutions, we deprecate our home grown solution and document how to replace it.

#### Given-When-Then Tests

We structure our tests according to Given-When-Then.
See: https://martinfowler.com/bliki/GivenWhenThen.html

#### Descriptive tests

Carefully consider assertion failure messages when writing tests.
AssertJ supports adding custom failure messages to assertion statements to help with this.

#### Module-specific

##### Atomix-style

Since Atomix is a hard fork, the style guide is not applied comprehensively. We try to improve the situation step-by-step.

##### Engine

Favor functional-style in the engine.
To support this, we implemented our own `Either` type.
If we need more we can always enhance it, or switch to a library.

# Integration with IntelliJ

You can find an IntelliJ code style scheme in our [here](https://github.com/zeebe-io/zeebe/blob/develop/build-tools/src/main/resources/intellij/ZeebeStyle.xml). Follow [these instructions](https://www.jetbrains.com/help/idea/copying-code-style-settings.html#c369696a) on how to import code style settings. Then when hacking on Zeebe make sure to use the `ZeebeStyle` scheme.

## Rearranging code and optimizing imports

As formatting in IntelliJ does not automatically rearrange code or optimize imports, there are two options: use the format dialog (`Ctrl+Alt+Shift+L` on Linux) and check `Rearrange Code` and/or `Optimize Imports`. 

Alternatively, you can use the [save-actions](https://plugins.jetbrains.com/plugin/7642-save-actions) plugin, which can be configured to reformat and rearrange code, as well as optimize imports on every save.
This tool also allows to automatically apply several of the code style rules:
- Add final modifier to field
- Add final modifier to local variable or parameter
- Add this to field access
- Add this to method access
- Remove unnecessary this to field and method