# How to patch Apache Netbeans modules

If you are developing an ANB platform application or your own plugin you may run into a problem. 
And after analyzing it, you will find that only modifying the ANB code itself will help. 
And you have two options, modifying the ANB source code and compiling your version of ANB, or the other much simpler one, and that's what I'm going to show you today.
 
The ANB module system includes an option to install a module patch. When you run ANB, the original classes are replaced with your own version.
The search  and the analysis of ANB code is a topic in itself. For me, good old Midnight Commander and its search for text in files has been the most useful. The ideal is to start looking for some text used in the part I want to find in the Bundle.properties. Then I use the key to find the java files in which it is used and gradually get to the place I'm looking for. Alternatively, I'll debug it with debugger. 

To make some sense of this, my example will add the feature I miss the most in the ANB editor's tab control.
![obrázok](https://github.com/user-attachments/assets/fa23263a-c67a-41be-ae4a-a1765443e12f)

## nbm-maven-plugin
The example uses my modified version of nbm-maven-plugin. 
You can find it here: https://github.com/arsi-apli/netbeans-mavenutils-nbm-maven-plugin/tree/14.3-ZAPLI1

If you don't want to compile it, you can also use the original version. But my version will make your life much easier.

`Module has friend dependency on org.netbeans.modules.java.hints but is not listed as a friend.`

`vs`

`Module has friend dependency on org.netbeans.modules.java.hints but is not listed as a friend.`<br/>
`Add the following lines to the plugin configuration:`<br/>
`<configuration>`<br/>
    `<moduleDependencies>`<br/>
    `...`<br/>
    `<dependency>`<br/>
       `<id>org.netbeans.modules:org-netbeans-modules-java-hints</id>`<br/>
       `<type>impl</type>`<br/>
    `</dependency>`<br/>
    `...`<br/>
    `</moduleDependencies>`<br/>
`</configuration>`<br/>


***

`Project uses classes from transitive module org.netbeans.api:org-openide-io:jar:RELEASE126-ZAPLI1 which will not be accessible at runtime.`<br/>
`To fix the problem, add this module as direct dependency. For OSGi bundles that are supposed to be wrapped in NetBeans modules, use the useOSGiDependencies=false parameter`<br/>

`vs`

`Project uses classes from transitive module org.netbeans.api:org-openide-io:jar:RELEASE126-ZAPLI1 which will not be accessible at runtime.`<br/>
`To fix the problem, add this module as direct dependency. For OSGi bundles that are supposed to be wrapped in NetBeans modules, use the useOSGiDependencies=false parameter`<br/>
`Add the following lines to the dependencies:`<br/>
`<dependency>`<br/>
  `<groupId>org.netbeans.api</groupId>`<br/>
  `<artifactId>org-openide-io</artifactId>`<br/>
  `<version>${netbeans.version}</version>`<br/>
`</dependency>`<br/>






