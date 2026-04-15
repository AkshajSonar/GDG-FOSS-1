# Tech Deep Dive: [SpringBoot]
**Written by:** Atharva Vaish - LCS2025024

---

## The Hook: Why I Chose This Stack
I always found backend more interesting than frontend, but I was not so well versed with JS at that time, so the best option I had was SpringBoot

## Under the Hood: How it Works
SpringBoot is an extension of Spring framework which is built on top of Java. It has built-in annotations for most tasks, so we dont have to manually create stuff. SpringBoot uses embeded servers, the default one being Appache Tomcat. Spring implements the principle of Inversion of Control(IOC) by using Dependency injection as the developer does not have to mannually manage all the objects.

## The Trade-offs: Pros and Cons
Pros : SpringBoot has a great ecosystem of microservices. It is easily scalable which is why it is an enterprise grade framework. NetFlix (part of FAANG) has its backend written in it. It has auto configuration so we can directly head to development with minimal setup.   
     

Cons : Heavy memory usage and slower than other frameworks (like Node). Many pre-included dependencies go unused, which result in heavy jar files which slow the deployment.

## From Theory to Practice: Overcoming Roadblocks
I created a GetMapping endpoint for my webpage, but even though everything seemed fine it was returning empty JSON [{},{},{}].    
The main issue was serialization. SpringBoot uses Jackson library to convert java objects into JSON before sending a response, therefore i need to convert the data before displaying. Jackson requires Getters and Setters to properly work. These are provided by the LomBok dependency which was not properly installed in the IDE.