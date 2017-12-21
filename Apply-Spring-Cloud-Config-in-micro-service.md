To apply Spring Cloud Config in each micro service please for these steps:
* Create new configuration files in config server to store configurations for this service
* Remove all configuration file in the micro-service 
* Add bootstrap.yml with content as below




       spring:
        application:
         name: {applicarion name} => point to name of configuration files in config server
        profiles:
         active: {active profile} => point to suffix of onfiguration files in config server

        cloud:
         config:
           uri: http://localhost:8888 => config server
       management:
        security:
         enabled: false => disable security of spring cloud config
       server:
        port: 8766 


* Update pom.xml add dependencies for spring cloud config


       <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-config</artifactId>
        </dependency>

* Add @RefreshScope to support /refresh method. Ex:


       @RefreshScope
       @RestController
       class MessageRestController {

           @Value("${msg}")
           private String msg;

           @RequestMapping("/msg")
           String getMsg() {
               return this.msg;
           }
       }
