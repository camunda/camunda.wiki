# Running JMH benchmarks from within IDE (without full Maven build)

(**Tested with Eclipse but probably works with other IDEs too.**)

## Eclipse

Steps:

1. Install Eclipse plugin [Maven Integration for Eclipse JDT Annotation Processor Toolkit](https://marketplace.eclipse.org/content/m2e-apt) (might already be installed in the default Eclipse distro)
1. Activate annotation processing for the Maven project (See https://immutables.github.io/apt.html and the part on auto-configuration of Maven projects)
1. Add an applicable main method to one of your classes (see https://github.com/camunda-tngp/camunda-tngp/commit/e96014ac2af803f9069999d509c5a56283af431e#diff-514acad58dfcba82d9af2184dea50314)