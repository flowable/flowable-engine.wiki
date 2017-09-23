_Development notes wrt JKD9 compatibility:_

Branch: see https://github.com/flowable/flowable-engine/compare/jdk9

* The engines (bpmn/cmmn/dmn) work without problems when using JDK 9, as-is.
  * The only exception being the rules task, for which dependencies had to be upgraded (which require JDK 8 minimally)
* Some fixes for certain tests had to be made to run properly on JDK 9, see the branch, especially around the REST tests (which needed an embedded Jetty upgrade which also required JDK 8 at minimum).
  * Currently, the command to run the default test suite needs to have an extra system property: _mvn -Pcheck -DargLine="--add-modules java.xml.bind" clean install_. The reason is that some classes from Spring (e.g. the parent class of our DispatcherServletConfigurations) reference JAXB classes which are not by default on the classpath anymore.
* Most of the modules work properly on JDK 9 (some tweaks sometimes needed, see the branch referenced above), however the following modules that integrate with 3th party systems currently do not run. Any PR that fixes these modules, are more than welcome!
  * cxf : references various com.sun classes. Even when running with java.se.ee module on the classpath, odd errors are thrown in the test suite.
  * camel : upgrade to java 8 as minimum JDK needed (mvel error that should be resolved by using a more recent version)
  * mule : probably also a version upgrade needed. Some maven dependencies have moved to somewhere else, apparantly.
  * osgi (maybe, as the test currently also fails on master and needs fixing)
