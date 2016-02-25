##Welcome to the [TEALS](http://www.tealsk12.org/) wiki!##

This repository contains Java code examples and solutions written by [Scott Nestor](http://scottnestor.com) for AP Computer Science at [John Champe High School](http://www.loudoun.k12.va.us/jch), taught by [Bruce Buskey](http://www.wcps.k12.va.us/wchs/components/com_jtagmembersdirectory/assets/profile_pictures/small/80ae9b3f9efba4a6916d24af54ef702d.JPG) (2015-16).

**Synopsis of this repository:**  
- Packaging \- Chapter solutions are packaged under *edu.loudoun.jchs*, and AP practice exam solutions under *jchs2*  
- Build \- Directory structure follows the [maven](https://maven.apache.org/) convention, and the [build file](https://github.com/rsnestor/TEALS/blob/master/pom.xml) references all dependencies required to build and execute unit tests  
    `mvn clean test`  
    `mvn clean install` 
- JGrasp \- Port to [JGrasp] (http://www.jgrasp.org/) is best accomplished by exporting the repo (`git clone https://github.com/rsnestor/TEALS`) and importing the code manually