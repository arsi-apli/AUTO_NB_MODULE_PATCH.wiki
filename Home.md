# How to patch Apache Netbeans modules

If you are developing an ANB platform application or your own plugin you may run into a problem. 
And after analyzing it, you will find that only modifying the ANB code itself will help. 
And you have two options, modifying the ANB source code and compiling your version of ANB, or the other much simpler one, and that's what I'm going to show you today.
 
The ANB module system includes an option to install a module patch. When you run ANB, the original classes are replaced with your own version.
The search  and the analysis of ANB code is a topic in itself. For me, good old Midnight Commander and its search for text in files has been the most useful. The ideal is to start looking for some text used in the part I want to find in the Bundle.properties. Then I use the key to find the java files in which it is used and gradually get to the place I'm looking for. Alternatively, I'll debug it with debugger. 

To make some sense of this, my example will add the feature I miss the most in the ANB editor's tab control.
![obrázok](https://github.com/user-attachments/assets/fa23263a-c67a-41be-ae4a-a1765443e12f)

### nbm-maven-plugin
The example uses my modified version of nbm-maven-plugin. 
You can find it here: https://github.com/arsi-apli/netbeans-mavenutils-nbm-maven-plugin/tree/14.3-ZAPLI1

If you don't want to compile it, you can also use the original version. But my version will make your life much easier.

`Module has friend dependency on org.netbeans.modules.java.hints but is not listed as a friend.`

_vs_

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

_vs_

`Project uses classes from transitive module org.netbeans.api:org-openide-io:jar:RELEASE126-ZAPLI1 which will not be accessible at runtime.`<br/>
`To fix the problem, add this module as direct dependency. For OSGi bundles that are supposed to be wrapped in NetBeans modules, use the useOSGiDependencies=false parameter`<br/>
`Add the following lines to the dependencies:`<br/>
`<dependency>`<br/>
  `<groupId>org.netbeans.api</groupId>`<br/>
  `<artifactId>org-openide-io</artifactId>`<br/>
  `<version>${netbeans.version}</version>`<br/>
`</dependency>`<br/>

***

In addition, there are a few modifications so that I can compile and run my Scada system. I am currently using RELEASE130 and Java 1.8

## parent pom

Configure the correct versions here:

![obrázok](https://github.com/user-attachments/assets/2985be6b-ed1c-4dbb-86bf-5fe9d0695828)


## Creating a JAR with modified classes
First I made a new jar maven project,which is named org-netbeans-core-windows-patch-impl

I added the maven-dependency-plugin to the maven configuration and configured it to download the file I want to edit.

![obrázok](https://github.com/user-attachments/assets/b89f0103-23ec-421e-9f03-0158b7bd9dd6)

I added the necessary dependencies and ran the first compilation.. It downloads the source file.

In order for our modified code to work on every RELEASE ANB, we need to create a patch from our modifications.

Important! Before you start editing the code, disable automatic formatting and remove unussed imports in ANB settings

![obrázok](https://github.com/user-attachments/assets/d0e9b297-8821-41d9-92b9-3b43bba5149c)

**and commit the original version of the source file..**

I made edits to the source code and saved them.

Finally I created a patch and saved it to `src/main/patches`

![obrázok](https://github.com/user-attachments/assets/981bee3c-edec-407d-b80a-d4e15071da8e)

**And remember that every run of the compilation will erase your modifications in the source file!!!**

Finally I added the maven-patch-plugin and configured it..

![obrázok](https://github.com/user-attachments/assets/c031c449-f9e7-403e-b48f-2eea2ca756e1)

And I redirected the generated JARs to the NBM module, which will be described in the next section. 

**It is important that the JAR file is named exactly like the original module file we are modifying.**

![obrázok](https://github.com/user-attachments/assets/3a5725ee-7bc3-443b-8b58-5c0a20e0c790)


***
_Remark. When modifying the code, avoid Atl-Shift-F, it is a good idea to manually move the new imports completely to the beginning. The main ANB code changes only minimally between versions, but to keep your patch working as long as possible you need to keep it as simple as possible..._


## Creating a NBM module with patched JAR

I created a standard maven NBM module and configured the nbm-maven-plugin to include my module patch.

![obrázok](https://github.com/user-attachments/assets/7b562190-a8c1-47e8-9c3c-731b58789fb1)

Again, the **targetPath** must contain a directory with the exact same name as the original module and the **cluster** needs to be set to the same one in which the original module is.

## New editor's tab control Actions NBM module

In the first step, I added my code to the org.netbeans.core.windows.actions.ActionUtils.createDefaultPopupActions(tc) method:

![obrázok](https://github.com/user-attachments/assets/70743634-a6c3-494c-b662-2bc0f5fcf306)

This will add to the menu my actions that are registered in the `Windows/TabOperations` directory.

I made a copy of the original CloseAllButThisAction class and modified the code to close the tabs to the left/right.

And I added their registration:

![obrázok](https://github.com/user-attachments/assets/42eb84f0-7256-490f-b57a-9e575784d214)









