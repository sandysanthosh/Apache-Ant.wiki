Welcome to the Apache-Ant wiki!


apache ant:

another neat tool

cmd line link:
https://ant.apache.org/manual/

need a build:

compiling the code
packing the binaries
deploying the binaries to the test
Testing the changes

ant:

complete java build and deployment tool
can perform specific properties
ant can be used to perform specific tasks
written in plain xml
big list of predefined tasks
interface to develop 

ant -version

build.xml:

name
default
basedir

Attributes:

name
depends
description
if
unless


property Task:

ant.file
ant.version
basedir
ant.java.version
ant.project.name
ant.core.lib
ant.home
ant.library.dir

property fileS:

->build.xml

Fileset:
->Data types

Ant DataTypes:

data types-> pre-defined set of services

<fileset dir="$(src)" casesensitive="yes">

<include name="**/

pattern set:

?- matche
*- matches zero
**-matchaes  zero or many directives

<patternset id="java.files.without.stubs">
<include name="src/**/*/.java"/>
<exclude name="src/**/*/.java"/>
</patternset>

file list:

<filelist id="config.files" dir="${webapp.src.folder}">
<file name="app.xml"/>
<file name="faces.xml"/>
<file name="web.xml"/>
</filelist>


file list:

file id="config.list"
file name-->application config
file name-->web.xml


file set:

copy todir
fileset
filter


path:

path are seperated using semi-colons or colons


4)building projects:

database   ->db folder
javasource ->src
images,js,style->css
jsp  - jsp
third pary jar-lib
WEB/INF - classes


->documentation great role in maintance of project
->build-in -> javadoc tool

attributes:
 
sourcepath
sourcepathref
sourcefiles

creating jar files:

destfile
destdir
todir

basedir
compress
keepcompresion
destfile
duplicate
excludes
excludefiles
include
includefiles
update


tasks:

creating tasks:

CVS TASK:

ANT TASK -> LIST OF TASKS ->  CSV

create war file:

webxml
lib
classes
metainf

<war destfile="far.war" webxml="${web.dir}/web.xml">
<fileset dir="${web.dir}/webcontent">
<include name="**/*.*"/>

<lib dir="thirdpartyd">
<exclude name="protelet.jar"/>
</lib>

<classes dir=""><
</war>


ant-packaging applications:

build.xml:

build.properties:


<project name="fax" basedir="." default="usage">
<property file="build.properties">
<property name="web.dir">
<target name="info">
<echo>apaceh ant</echo>
</target>
</project>

first it look for the default:

<project name="fax" basedir="." default="usage">
<target name="gg">                 ->loads first
<target name="usage" depends="gg">  -> loads second

<target name="init" description="initial properties">
  <project name="project.name" value="helloworld">
  <project name="src.dir" value="src"/>   
  <project name="build.dir" value="build">      //complete jar
  <project name="classes.dir" value="(build.dir)  /classes"/>
  <project name="etc.dir" value="etc" />
</target>

<target name="prepare" descrption="create the build" depends="init">
<mkdir dir="$(classes.dir)"
   destdir="$(classes.dir)"/>
</target>

<target name="compile" descrption="compile the code" depends="prepare">
<javac srcdir="$(src.dir)"
      dest dir="$(classes.dir)" />
</target>


<target name="jarfile" description="Jars the code" depends="compile">
<jar destfile="$(build.dir)/ $(project.name).jar"
     basedir="$(classes.dir)"
     manifest="$(etc.dir)/MANIFEST.NF"/>
</target>

<target name="clean" description="delete the build directory" depends="init">
<delete dir="$(etc.dir)/MANIFEST.NF"/>
</target>

</project>


->build/build/classes/helloworld
->etc
->src
build.xml

Running the ant command:
->ant clean
->ant clean jarfile











delete file
<copy file  todir="" overwrite="true"
classpath
 
<fileset dir="" includes="*.*"/>



running through IDE:

->Online ANT
https://ant.apache.org/manual/  -> IDE INTEGRATION

eclipse->
