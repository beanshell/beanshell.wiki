
BSF is the [Apache Bean Scripting Framework](https://commons.apache.org/proper/commons-bsf/).

It is generic framework that allows many scripting languages to be plugged into an application.  It shields
the application from knowledge of how to invoke the scripting languages and
their APIs, via adapter "engines". 

BeanShell supports the BSF API by providing the necessary adapter.  
This means that BeanShell can be used as a scripting language for any BSF
2.3 capable application simply by dropping the bsh JAR file into the classpath.



<h2>Ant</h2>

<em>TODO: This section needs to be updated.  I'm not sure what version of Ant use
the new and which use the old BSF API.</em>


Ant 1.5+ has explicit support for BeanShell as a BSF scripting language.
The BeanShell JAR file includes the necessary BSF adapter.  You must
simply specify language="beanshell" in your script tags.

<h3>Installation</h3>

To use BeanShell within Ant you must do two things:

* Add the [Apache BSF bsf.jar](https://commons.apache.org/proper/commons-bsf/download_bsf.cgi) to `ANT_HOME/lib` or the classpath.
* Add the [BeanShell bsh.jar](https://github.com/beanshell/beanshell)
to `ANT_HOME/lib` or the classpath.


You can then run scripts from a file, or in-line like so:

```xml
<project name="testbsh" default="runscript" basedir=".">
    <target name="runscript">

        <!-- Run script from a file -->
        <script language="beanshell" src="myscript.bsh"/>

        <!-- Run script in-line -->
        <script language="beanshell">&lt;![CDATA[
            for(int i=0; i<10; i++ )
                print( "i="+i );
        ]]&gt;</script>

    </target>
</project>
```