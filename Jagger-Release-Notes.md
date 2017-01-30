# Jagger release notes
[Our compatibility policy](Compatibility policy)

## Jagger 2.0 Release Notes
January 13, 2017

[Release presentation](https://drive.google.com/file/d/0Bx47TRb7Nm4DYVBPa0JDTVk3clk/view?usp=sharing)
![](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4Da0ZFMlEtV2Z2VFE)

[Video: main features overview (RUS)](https://drive.google.com/open?id=0Bx47TRb7Nm4DUUpCRlQyOGIzbFE)
![](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DVkM0eE1fTEliQVk)

We are pleased to announce the release of Jagger 2.0, an open source framework for Continuous Performance Testing developed by Grid Dynamics. 

The main theme of this release is usability, which breaks down into the following areas:
- Simplified framework deployment using Docker containers
- Simplified programming model for load test development 
- Better out-of-the-box HTTP protocol testing support
- Introduction of REST API for accessing test results 
- Jagger as a test service
- Reworked documentation

## Framework deployment

From now on, deployment of the full Jagger framework in Docker containers will only take a few minutes. [Documentation](http://griddynamics.github.io/jagger/doc/Installation.html#section_installation_local)

## Load test development

We have prepared a new test project template. Now you can develop your tests in pure Java. [Documentation](http://griddynamics.github.io/jagger/doc/WritingTest.html)

## HTTP protocol support

We put extra effort into simplifying the http load test implementation. [Documentation](http://griddynamics.github.io/jagger/doc/WritingTest.html#section_writing_http_test_definition)

## Jagger as a Service

Our new JaaS component -- [Jagger as a Service](http://griddynamics.github.io/jagger/doc/JaasMain.html) -- lets you submit new load scenarios via REST API to the running framework on either one or multiple environments. You can send new tests to the environment without restarting the framework and control execution flow via API.

The new [Jenkins JaaS plugin](http://griddynamics.github.io/jagger/doc/CIMain.html) allows you to build CI pipelines with JaaS.
JaaS exposes REST API for test results access and pdf report generation.

## Documentation

[New documentation](http://griddynamics.github.io/jagger/doc/index.html) covers all aspects of the load test development, test results management, and building Continuous Performance Testing.

# Previous releases
+ [Release 2.0-m1](https://github.com/griddynamics/jagger/wiki/Release-2.0-m1)
+ [Release 1.2.6](https://github.com/griddynamics/jagger/wiki/Release-1.2.6)
+ [Release 1.2.5](https://github.com/griddynamics/jagger/wiki/Release-1.2.5)
+ [Release 1.2.4](https://github.com/griddynamics/jagger/wiki/Release-1.2.4)
+ [Release 1.2.3](https://github.com/griddynamics/jagger/wiki/Release-1.2.3)
+ [Release 1.2.2](https://github.com/griddynamics/jagger/wiki/Release-1.2.2)
+ [Release 1.2.1](https://github.com/griddynamics/jagger/wiki/Release-1.2.1)
+ [Release 1.2.0](https://github.com/griddynamics/jagger/wiki/Release-1.2.0)
+ [Release 1.1.3](https://github.com/griddynamics/jagger/wiki/Release-1.1.3)