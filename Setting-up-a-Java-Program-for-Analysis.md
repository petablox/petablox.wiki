<p>This chapter describes how to setup a Java program for analysis using Petablox.
Suppose the program has the following directory structure:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
example/
    src/
        foo/
            Main.java
            ...
    classes/
        foo/
            Main.class
            ...
    lib/
        src/
            taz/
                ...
        jar/
            taz.jar
    petablox.properties
</pre>
</td></tr></tbody></table>

<p>The above structure is typical: the program's Java source
files are under <tt>src/</tt>, its class files are under <tt>classes/</tt>,
and the source and jar files of the libraries used by the program are
under <tt>lib/src/</tt> and <tt>lib/jar/</tt>, respectively.  The
purpose of the <tt>petablox.properties</tt> file is explained below.
<p>The only way to specify inputs to Petablox, including the program
to be analyzed, is via system properties.
Section <a href="https://github.com/petablox-project/petablox/wiki/Petablox-Properties#id1">*</a> describes various ways by which
properties can be passed to Petablox.  Here, we describe the
simplest approach, in which all properties of the program to be analyzed
that might be needed by Petablox are defined in a file named <tt>petablox.properties</tt> 
that is located in the top-level directory of the program (directory <tt>example/</tt> above).
Then, Petablox can be applied to the program by running the following command:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
ant -Dpetablox.work.dir=&lt;WORK_DIR&gt; run
</pre>
</td></tr></tbody></table>

<p>This command instructs Petablox to run in the directory denoted by <tt>&lt;WORK_DIR&gt;</tt>, where it searches for a file
named <tt>petablox.properties</tt> and
loads all properties defined in that file, if it exists.
Thus, for the above program, <tt>&lt;WORK_DIR&gt;</tt> must be the absolute or relative path of the
<tt>example/</tt> directory.  A sample <tt>petablox.properties</tt> file for the above program is as follows:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
petablox.main.class=foo.Main
petablox.class.path=classes:lib/jar/taz.jar
petablox.src.path=src:lib/src
petablox.run.ids=0,1
petablox.args.0="-thread 1 -n 10"
petablox.args.1="-thread 2 -n 50"
</pre>
</td></tr></tbody></table>

<p>Each relative file/directory name in the value of any property
defined in this file (e.g., the <tt>lib/src</tt> directory name in the value of
property <tt>petablox.src.path</tt> above) is treated relative to the directory
specified by property <tt>petablox.work.dir</tt>, whose default value
is the current directory.
Section <a href="https://github.com/petablox-project/petablox/wiki/Petablox-Properties#id3">*</a> presents all program properties that are
recognized by Petablox.  Here, we only describe those that are most commonly
used, namely, those defined in the above sample properties file:
<ul><li><tt>petablox.main.class</tt> specifies the fully-qualified name of the main
class of the program.
<li><tt>petablox.class.path</tt> specifies the application classpath
of the program (the JDK standard library classpath is implicitly
included).
<li><tt>petablox.src.path</tt> specifies the Java source path of the program.
All analyses in Petablox operate on Java bytecode.  The only use
of this property is to HTMLize the Java source files of the program so
that the results of analyses can be reported at the Java
source code level.
<li><tt>petablox.run.ids</tt> specifies a list of IDs to identify runs of the
program.  It is used by dynamic analyses to determine how many
times the program must be run.  An additional use of this property is
to allow specifying the command-line arguments to use in the run
having ID <tt>&lt;id&gt;</tt> via property <tt>petablox.args.&lt;id&gt;</tt>, as
illustrated by properties <tt>petablox.args.0</tt> and <tt>petablox.args.1</tt>
above.
</ul>
<p>The above command does not do much beyond making Petablox load the above
properties file.  For Petablox to do something interesting,
additional properties must be set that specify the function(s)
Petablox must perform.  All functions are summarized in Section <a href="https://github.com/petablox-project/petablox/wiki/Petablox-Properties#id5"> *</a>.
The most common function is to run one or more analyses on the input program;
it is described in Chapter <a href="https://github.com/petablox-project/petablox/wiki/Running-an-Analysis">*</a>.