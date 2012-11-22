# interaction-sdk-plugin:rim-generate

A Maven plugin that will generate the Java source from a [[RIM]].

## Full name

**com.temenos.interaction:interaction-sdk-plugin:0.0.3-SNAPSHOT:rim-generate**


## Configuration

**targetDirectory** The output directory for generated Java source.
**rimSourceFile** The [[RIM]] that this plugin will use to generate source.

## Example

A simple example that overrides the targetDirectory.

<pre>
&lt;plugin&gt;
    &lt;groupId&gt;com.temenos.interaction&lt;/groupId&gt;
    &lt;artifactId&gt;interaction-sdk-plugin&lt;/artifactId&gt;
    &lt;version&gt;0.0.3-SNAPSHOT&lt;/version&gt;
    &lt;executions&gt;
        &lt;execution&gt;
            &lt;phase&gt;generate-sources&lt;/phase&gt;
            &lt;goals&gt;
                &lt;goal&gt;rim-generate&lt;/goal&gt;
            &lt;/goals&gt;
        &lt;/execution&gt;
    &lt;/executions&gt;
    &lt;configuration&gt;
        &lt;!-- Override the default [targetDirectory] of ${project.build.directory}/src-gen --&gt;
        &lt;targetDirectory&gt;${basedir}/src-gen&lt;/targetDirectory&gt; 
        &lt;rimSourceFile&gt;${basedir}/src/main/rim/Simple.rim&lt;/rimSourceFile&gt;
    &lt;/configuration&gt;
&lt;/plugin&gt;
</pre>