## Running the lib-metadata package using the command line

1. Download lib-metadata-1.0-SNAPSHOT-jar-with-dependencies.jar file from dist folder at https://github.com/pharmml/lib-metadata/tree/master/dist
2. Run the jar file 
```
java -jar lib-metadata-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Using maven to access lib-metadata package
1. Add EBI maven repository to the repository list
```    
<repositories>       
        <repository>
            <id>ebi-repo</id>
            <name>EBI Repository</name>
            <url>http://www.ebi.ac.uk/~maven/m2repo/</url>
        </repository>
        <repository>
            <id>biordf-repo</id>
            <name>biordf Repository</name>
            <url>http://dev.biordf.net/maven/</url>
        </repository>
    </repositories>
```
2. Add lib-metadata to your dependency list
``` 
<dependency>
            <groupId>eu.ddmore.metadata</groupId>
            <artifactId>lib-metadata</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
```