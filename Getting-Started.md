<p>This chapter describes how to download, install, and run Petablox.  Section <a href="#id1">*</a> describes how to obtain pre-built
binaries of Petablox.  Section <a href="#id2">*</a> describes how to obtain the source code of Petablox and Section <a href="#id2">*</a>
explains how to build it.  Finally, Section <a href="#id4">*</a> describes how to run Petablox.

<h3><a name="id1">Downloading Binaries</a></h3>

<p>To obtain Petablox's pre-built binaries, download and uncompress file <a href="http://jpetablox.googlecode.com/files/petablox-bin-2.0.tar.gz">petablox-bin-2.0.tar.gz</a>.
It includes the following files:
<ol><li><tt>petablox.jar</tt>, which contains the class files of Petablox and of libraries used by Petablox.
<li><tt>libbuddy.so</tt>, <tt>buddy.dll</tt>, and <tt>libbuddy.dylib</tt>: you can keep one of these files depending upon whether you intend to run
Petablox on Linux, Windows/Cygwin, or MacOS, respectively.  These files are needed only if you want BDD library BuDDy to be used when the
BDD-based Datalog solver bddbddb in Petablox runs analyses written in Datalog.
<li><tt>libpetablox_instr_agent.so</tt>: this file is needed only if you want the JVMTI-based bytecode instrumentation agent to be used when Petablox
runs dynamic analyses.
</ol>
<p>Novice users can ignore items (2) and (3) until they become more familiar with Petablox.  The binaries mentioned in items (2) and (3) might not
be compatible with your machine, in which case you can either forgo using them (with hardly any noticeable difference in functionality), or
you can download the sources (see Section <a href="#id2">*</a>) and build them yourself (see Section <a href="#id3">*</a>).

<h3><a name="id2">Downloading Source Code</a></h3>

<p>To obtain Petablox's source code, download and uncompress the following files:
<ul><li>Mandatory: file <a href="http://jpetablox.googlecode.com/files/petablox-src-2.0.tar.gz">petablox-src-2.0.tar.gz</a>,
which contains Petablox's source code and jars of libraries used by Petablox.
<li>Optional: file
<a href="http://jpetablox.googlecode.com/files/petablox-libsrc-2.0.tar.gz">petablox-libsrc-2.0.tar.gz</a>, which contains the source code of libraries used
by Petablox (e.g., Soot, javassist, bddbddb, etc.)
</ul>
<p>Alternatively, you can obtain the latest development snapshot from the SVN repository by running the following command:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
svn checkout http://jpetablox.googlecode.com/svn/trunk/ petablox
</pre>
</td></tr></tbody></table>

<p>Instead of checking out the entire <tt>trunk/</tt>, which contains several sub-directories, you can check out specific sub-directories:
<ul><li><tt>main/</tt> contains Petablox's source code and jars of libraries used by Petablox.
<li><tt>libsrc/</tt> contains the source code of libraries used by Petablox (e.g., Soot, javassist, bddbddb, etc.).
<li><tt>test/</tt> contains Petablox's regression tests.
<li>many more; these might eventually move under <tt>main/</tt>.
</ul>
<p>Files <tt>petablox-2.0-src.tar.gz</tt> and <tt>petablox-2.0-libsrc.tar.gz</tt> mentioned above are essentially stable releases of the <tt>main/</tt> and
<tt>libsrc/</tt> directories, respectively.

<h3><a name="id3">Compiling the Source Code</a></h3>

<p>Compiling Petablox's source code requires the following software:
<ul><li>JVM for Java 5 or higher, e.g. <a href="http://www.ibm.com/developerworks/java/jdk/">IBM J9</a> or
<a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Oracle HotSpot</a>.
<li><a href="http://ant.apache.org/">Apache Ant</a>, a Java build tool.
</ul>
<p>Petablox's main directory contains a file named <tt>build.xml</tt> which is interpreted by Apache Ant.  To see the various possible targets, simply
run command "<tt>ant</tt>" in that directory.
<p>To compile Petablox, run command "<tt>ant compile</tt>" in the same directory.  This will compile Petablox's Java sources from <tt>src/</tt> to class
files in <tt>classes/</tt>, as well as build a jar file <tt>petablox.jar</tt> that contains these class files as well as those in the jars of
libraries that are used by Petablox and are provided under <tt>lib/</tt> (e.g., <tt>Soot.jar</tt>, <tt>javassist.jar</tt>, <tt>bddbddb.jar</tt>, etc.).
Additionally:
<ul><li><p>If system property <tt>petablox.use.buddy</tt> is set to <tt>true</tt>, then the C source code of BDD library
<a href="http://buddy.sourceforge.net/">BuDDy</a> from directory <tt>bdd/</tt> will be compiled to a shared library named (<tt>libbuddy.so</tt> on
Linux, <tt>buddy.dll</tt> on Windows, and <tt>libbuddy.dylib</tt> on MacOS; this library is used by BDD-based Datalog solver
<a href="http://bddbddb.sourceforge.net/">bddbddb</a> in Petablox for running analyses written in Datalog.
<li><p>If system property <tt>petablox.use.jvmti</tt> is set to <tt>true</tt>, then the C++ source code of the JVMTI-based bytecode instrumentation agent
from directory <tt>agent/</tt> will be compiled to a shared library named <tt>libpetablox_instr_agent.so</tt> on all architectures; this agent is
used in Petablox for computing analysis scope dynamically and for running dynamic analyses.
</ul>
<p>Properties <tt>petablox.use.buddy</tt> and <tt>petablox.use.jvmti</tt> are defined in a file named <tt>petablox.properties</tt> in Petablox's main directory.  The default
value of both these properties is <tt>false</tt>.  If you set either of them to <tt>true</tt>, then you will also need a utility like GNU Make
(to run the <tt>Makefile</tt>'s in directories <tt>bdd/</tt> and <tt>agent/</tt>) and a C++ compiler (to build the above shared libraries).

<h3><a name="id4">Running Petablox</a></h3>

<p>Running Petablox requires a JVM supporting Java 5 or higher.  There are two
equivalent commands to run Petablox.
<p>One command, which is available in the source and binary installations of
Petablox, is:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
java -cp &lt;CHORD_MAIN_DIR&gt;/petablox.jar -D&lt;key1&gt;=&lt;val1&gt; ... -D&lt;keyN&gt;=&lt;valN&gt; petablox.project.Boot
</pre>
</td></tr></tbody></table>

<p>where <tt>&lt;CHORD_MAIN_DIR&gt;</tt> denotes the directory containing file <tt>petablox.jar</tt>; that directory is also expected
to contain any shared libraries in Petablox's installation (e.g., <tt>libbuddy.so</tt> and <tt>libpetablox_instr_agent.so</tt>).
<p>The alternate command, which is available only in the source installation of
Petablox, is:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
ant -f &lt;CHORD_MAIN_DIR&gt;/build.xml -D&lt;key1&gt;=&lt;val1&gt; ... -D&lt;keyN&gt;=&lt;valN&gt; run
</pre>
</td></tr></tbody></table>

<p>This command requires Apache Ant (a Java build tool) to be installed on your
machine.  This command is used throughout this guide.  Also, the
"<tt>-f &lt;CHORD_MAIN_DIR&gt;/build.xml</tt>" argument in the command is omitted
for brevity.
<p>Each "<tt>-D&lt;key&gt;=&lt;val&gt;</tt>" argument in either of the above commands sets the
system property named <tt>&lt;key&gt;</tt> to the value denoted by <tt>&lt;val&gt;</tt>.  The
only way to specify inputs to Petablox is via system properties; there is no
command-line argument processing.  Chapter <a href="properties.html">*</a> describes all
system properties recognized by Petablox.