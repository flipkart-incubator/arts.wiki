**Test module**
Create a maven module named "component-test" in the project with service as its parent

**POM**
Add service/container jar
Add dependency with groupId com.flipkart and artifactId component-testing-core
Add the following test dependencies depending upon the service requirement  

| GroupId | #ArtifactId |
| :---: | :---: |
| com.flipkart | component-testing-aerospike |
| com.flipkart | component-testing-elasticsearch |
| com.flipkart | component-testing-hazelcast |
| com.flipkart | component-testing-hbase |
| com.flipkart | component-testing-hbase-0.94.27 |
| com.flipkart | component-testing-http-api |
| com.flipkart | component-testing-kafka |
| com.flipkart | component-testing-mysql |
| com.flipkart | component-testing-redis |
| com.flipkart | component-testing-rmq |
| com.flipkart | component-testing-s3 |
| com.flipkart | component-testing-solr |
| com.flipkart | component-testing-zookeeper |


Add the following artifactory (repositories) URL  for test-dependencies 

| RepoId | #RepoName |Artifactory URL
| :---: | :---: | :---: |
|fk-art-snapshot|Flipkart-Artifactory|http://artifactory.fkinternal.com/artifactory/v1.0/artifacts/libs-snapshots-local
|fk-art-releaset|Flipkart-Artifactory|http://artifactory.fkinternal.com/artifactory/v1.0/artifacts/libs-snapshots-local


**Service configuration for Test**
* Add a yml file named " config.yml "  in the resource folder for service-test.
* List down all the service configurations in the config.yml file (as present in dev/stage environment) but with localhost(or 127.0.0.1) IP.
* Change the ports of all the services to be mocked for the test-cases later to 7777. For eg: url: mydependency.com/abc to localhost:7777/abc


**Base test runner**
Create a class named "BaseTestRunner.java"  under src/test/java folder and create a '@Before' block that will be applicable for all the test-cases in the suite.
Code for the '@Before' tag looks as below : 

```
public class BaseTestRunner {

  protected static SpecificationRunner  specificationRunner;

  @BeforeClass
  public static void suiteRunner(){
    String configPath = "relative path of file config.yml ";
    String serviceUrl = "http://localhost:servicePort/serviceName";
    if(specificationRunner==null)
      specificationRunner =  SpecificationRunner.getInstance(configPath, serviceUrl, Service/Container.class)
  }
}
```


**Test-Case**
* Create a test package
* Create a test class and add a test-case under '@Test' annotation as follows:

```
public class TestClass extends BaseTestRunner {

  private List<Observation> observations;

  @Test
  public void test() throws Exception {
    String specFile = "path to test specification (json) file";
    observations = specificationRunner.runLite(specFile);
    Assert.assertEquals(expectedStatusCode,((HttpObservation) observations.get(0)).getStatuscode());
  }
}
```


**Test-Specification file**
* Create a test specification file (.json) under  the folder src/test/resources as per the test-case. The specification file has following 4 main components : 
  * Direct Input : For the api under test.
  * Indirect Inputs : For the data to be loaded in different databases before hitting the api under test.
  * Observations : For the expected internal/external changes that happens once api under test is hit.
Clean : Its a boolean value which if set true will clean up all the indirect inputs loaded after the test execution. By default it will be true


* A sample of the test specification file is in the link : [Sample Test Specification](https://github.fkinternal.com/Flipkart/component-blackbox-testing/wiki/Sample-Test-Specification)
* Sample of each indirect input is given in the link : Indirect input list
* Sample of each observation is given in the link  : Observation list

