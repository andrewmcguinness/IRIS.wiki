# interaction-sdk-plugin:rim-generate

A Maven plugin that will generate the Java source from a [[RIM]].

## Full name

**com.temenos.interaction:interaction-sdk-plugin:0.0.3-SNAPSHOT:rim-generate**


## Configuration

**targetDirectory** The output directory for generated Java source.
**rimSourceFile** The [[RIM]] that this plugin will use to generate source.

## Example

A simple example.

<pre>

<plugin>
    <groupId>com.temenos.interaction</groupId>
    <artifactId>interaction-sdk-plugin</artifactId>
    <version>0.0.3-SNAPSHOT</version>
    <executions>
        <execution>
            <phase>generate-sources</phase>
            <goals>
                <goal>rim-generate</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <!-- Override the default [targetDirectory] of ${project.build.directory}/src-gen -->
        <targetDirectory>${basedir}/src-gen</targetDirectory> 
        <rimSourceFile>${basedir}/src/main/rim/Simple.rim</rimSourceFile>
    </configuration>
</plugin>

</pre>