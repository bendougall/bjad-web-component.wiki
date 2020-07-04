# BJAD Web Component
This component is a wrapper of the Apache HTTP Client library that allows for calling web servers to download content (html content, images, etc...) as well as perform CRUD operations against RestAPIs and/or Web Services. 

# Usage
1. [Understanding the parameters of the BJADWebRequest](https://github.com/bendougall/bjad-web-component/wiki/Usage:-BJADWebRequest-parameters) 
2. [Creating the BJADWebRequest object](https://github.com/bendougall/bjad-web-component/wiki/Usage:-Creating-BJADWebRequest-objects)
3. [Instantiate the component with the request object](https://github.com/bendougall/bjad-web-component/wiki/Usage:-Instantiate-the-component-with-the-request-object)
4. (Optional) [Call performWebCall passing the return data type (and body parameters if necessary)](https://github.com/bendougall/bjad-web-component/wiki/Usage:-Applying-a-body-within-the-BJADWebRequest)
   - Needed for the operations that call the following HTTP Methods: POST, PUT, and PATCH 
5. [Executing the call to the Web Server](https://github.com/bendougall/bjad-web-component/wiki/Usage:-Executing-the-call-to-the-Web-Server)

# Building
Assuming Maven is setup on your machine and has access to the MVN Central repository, the following build options can be used to build the component:
- Build without dependency reports: `mvn clean install site`
- Build with dependency reports: `mvn clean install site -DdependencyReport=true`

Latest auto build result: https://github.com/bendougall/bjad-web-component/runs/813853528?check_suite_focus=true

# Dependencies
_Excludes the commons-codec that comes with httpclient 4.5.12 in favour of the newest version_
```
- bjad:bjad-web-component:jar:1.0.0-SNAPSHOT [Information]
    - org.apache.httpcomponents:httpclient:jar:4.5.12 (compile) [Information] 
    - org.apache.httpcomponents:httpcore:jar:4.4.13 (compile) [Information]
    - commons-codec:commons-codec:jar:1.14 (compile) [Information]
    - commons-logging:commons-logging:jar:1.2 (compile) [Information]
    - com.fasterxml.jackson.core:jackson-databind:jar:2.11.1 (compile) [Information]
    - com.fasterxml.jackson.core:jackson-annotations:jar:2.11.1 (compile) [Information]
    - com.fasterxml.jackson.core:jackson-core:jar:2.11.1 (compile)
```