##Welcome to the [TEALS](http://www.tealsk12.org/) wiki!##

This repository contains coding solutions for chapters 2 thru 4 that were covered in the first Semester of AP Computer Science at [John Champe High School](http://www.loudoun.k12.va.us/jch), taught by Bruce Buskey.

**Synopsis of this repository:**  
- Packaging \- Chapter solutions are packaged under *edu.loudoun.jchs*, and AP practice exam solutions under *jchs2*  
- Build \- Directory structure follows the [maven](https://maven.apache.org/) convention, and the [build file](https://github.com/rsnestor/TEALS/blob/master/pom.xml) file references all dependencies required to build and execute unit tests  
    <code>mvn clean test</code>  
    <code>mvn clean install</code> 
- JGrasp \- Port to [JGrasp] (http://www.jgrasp.org/) is best accomplished by exporting the repo <code>git clone https://github.com/rsnestor/TEALS</code> and importing the code manually