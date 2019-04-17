# The Boost Vision

The Open Liberty team would like to share some Maven/Gradle function with the MicroProfile community, which we've been prototyping as the "Boost" plugin.

The "Boost" vision abstracts away from the end-user developer the details of installing and configuring an individual MicroProfile implementation with the deployed project application.

## Boosters

A simple set of Boost-defined dependencies ("boosters") add MicroProfile technologies to the app.  Because they are important to many MicroProfile applications we include boosters for Java EE (in the future, Jakarta EE) technologies as well.
```
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>boost.boosters</groupId>
                <artifactId>mp20-bom</artifactId>
                <version>0.1.3-SNAPSHOT</version>
                <scope>import</scope>
                <type>pom</type>
            </dependency>
        </dependencies>
    </dependencyManagement>
    
    <dependencies>
        <!-- Boosters -->
        <dependency>
            <groupId>boost.boosters</groupId>
            <artifactId>mpConfig</artifactId>
        </dependency>
        <dependency>
            <groupId>boost.boosters</groupId>
            <artifactId>mpRestClient</artifactId>
        </dependency>
        ...
        <dependency>
            <groupId>boost.boosters</groupId>
            <artifactId>jpa</artifactId>
        </dependency>
```
## Target runtime via simple dependency

Selection of a target runtime (MicroProfile implementation) can be expressed via a simple Maven dependency, as can an auto-configured application database.  

```
        <!-- Runtime -->
        <dependency>
            <groupId>boost.runtimes</groupId>
            <artifactId>openliberty</artifactId>
        </dependency>

        <!--  Switch runtime by switching dependencies
        <dependency>
            <groupId>boost.runtimes</groupId>
            <artifactId>tomee</artifactId>
        </dependency>
         -->
```

## Target database via simple dependency

Likewise, an auto-configured application database can be added to the project via Maven dependency

```
        <!-- Database -->
        <dependency>
            <groupId>org.apache.derby</groupId>
            <artifactId>derby</artifactId>
            <version>10.14.2.0</version>
            <scope>provided</scope>
        </dependency>
        
        <!--  Switch databases by switching dependencies
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.15</version>
            <scope>provided</scope>
        </dependency>
        -->       
```


# How does this fit in with the [MicroProfile Starter](https://start.microprofile.io/)?

Boost is designed to complement the MP Starter.  The Boost idea suggests a different way to generate the Maven pom.xml, while leveraging the rest of the project creation function provided by the MicroProfile Starter.

An implementation of MicroProfile Starter incorporating Boost would generate the pom.xml with the boost:package goal configured, in the same way for all supported MicroProfile implementations, with the Boost plugin internally handling the differences.


```
    <build>
        <plugins>
            <plugin>
                <groupId>boost</groupId>
                <artifactId>boost-maven-plugin</artifactId>
                <version>0.1.3-SNAPSHOT</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>package</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

```


# Learn More

Check out the recording of our [live demo](https://www.youtube.com/watch?v=prqlxgtiPfQ&t=2170) at the recent (Apr. 16th) MicroProfile Hangout where we deploy a MicroProfile application to each of Open Liberty and Tom EE:

[Here](https://github.com/awisniew90/boosted-microprofile-rest-client) is our sample app, (from which the pom.xml snippets above were taken).

And to visit our (very much under-development) GitHub project page, start [here](https://github.com/OpenLiberty/boost/tree/master/boost-maven).



