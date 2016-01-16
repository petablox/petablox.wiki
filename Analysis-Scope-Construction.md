<p>A pre-requisite to analyzing a Java program using any program analysis framework,
including Petablox, is to compute the <i>analysis scope</i>: which parts of the
program to analyze.  Several scope construction algorithms (so-called
call-graph algorithms) exist in the literature that differ in scalability (i.e.,
how large a program they can handle with the available resources) and precision (i.e., 
how much of the program they deem is reachable).
<p>Petablox implements several standard scope construction algorithms.  Besides scalability and precision,
an additional metric of these algorithms in Petablox that can be controlled by users is usability,
which concerns aspects such as excluding certain code from being analyzed even if it
is reachable, and modeling Java features such as reflection, dynamic class loading, and native methods.
These features affect which code are
reachable but, in general, they cannot be modeled soundly by any program analysis framework.  The best
a framework can do is
 provide stubs for commonly-used native methods in the standard JDK library (e.g., the <tt>arraycopy</tt>
method of class <tt>java.lang.System</tt>), 
offer users a range of options on how to resolve reflection (e.g.,
an option might be running the program and observing how reflection is resolved), etc.
<p>Petablox computes the analysis scope of the given
program either if property <tt>petablox.build.scope</tt> is set to <tt>true</tt> or if some other task
(e.g., a program analysis specified via property <tt>petablox.run.analyses</tt>) demands it.
The following sections describe Petablox's analysis scope 
computation in detail.  Section <a href="#id1">*</a> describes how to reuse the analysis scope
computed in a previous run of Petablox for a given program.  Section <a href="#id2">*</a> describes
Petablox's analysis scope construction algorithms.  Finally, Section <a href="#id6">*</a> describes how users
can exclude certain classes from the analysis scope.

<h3><a name="id1">Scope Reuse</a></h3>

<p>If property <tt>petablox.reuse.scope</tt> has value <tt>true</tt> and both
files specified by properties <tt>petablox.methods.file</tt> and
<tt>petablox.reflect.file</tt> exist, then Petablox regards those files as
specifying which methods to consider reachable and how to resolve
reflection, respectively.
<p>The format of the file specified by property <tt>petablox.methods.file</tt>
is a list of zero or more lines, where each line is of the form
<tt>mname:mdesc@cname</tt>
specifying the method's name <tt>mname</tt>, the method's descriptor
<tt>mdesc</tt>, and the method's declaring class <tt>cname</tt> (e.g.,
<tt>main:([Ljava/lang/String;)V@foo.bar.Main</tt>).
<p>The format of the file specified by property <tt>petablox.reflect.file</tt>
is of the form:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
# resolvedClsForNameSites
...
# resolvedObjNewInstSites
...
# resolvedConNewInstSites
...
# resolvedAryNewInstSites
...
</pre>
</td></tr></tbody></table>

<p>where each of the above "<tt>...</tt>" is a list of zero or more lines, where
each line is of the form
<tt>bci!mname:mdesc@cname-&gt;type1,type2,...typeN</tt>
meaning the call site at bytecode offset <tt>bci</tt> in the
method denoted by <tt>mname:mdesc@cname</tt> may resolve to any of
reference types <tt>type1</tt>, <tt>type2</tt>, ..., <tt>typeN</tt>.
The meaning of the above four sections is as follows.
<ul><li><tt>resolvedClsForNameSites</tt> lists
each call to static method <tt>forName(String)</tt> defined in class
<tt>java.lang.Class</tt>, along with a list of the types of the named
classes.
<li><tt>resolvedObjNewInstSites</tt> lists
each call to instance method <tt>newInstance()</tt> defined in class
<tt>java.lang.Class</tt>, along with a list of the types of the
instantiated classes.
<li><tt>resolvedConNewInstSites</tt> lists
each call to instance method <tt>newInstance(Object[])</tt> defined in class
<tt>java.lang.reflect.Constructor</tt>, along with a list of the types of the
instantiated classes.
<li><tt>resolvedAryNewInstSites</tt> lists
each call to instance method <tt>newInstance(Class,int)</tt> defined in class
<tt>java.lang.reflect.Array</tt>, along with a list of the types of the
instantiated classes.
</ul>
The default value of property <tt>petablox.reuse.scope</tt> is <tt>false</tt>.
The default value of properties <tt>petablox.methods.file</tt> and
<tt>petablox.reflect.file</tt> is <tt>[petablox.out.dir]/methods.txt</tt> and
<tt>[petablox.out.dir]/reflect.txt</tt>, respectively.
Property <tt>petablox.out.dir</tt> denotes the output directory of Petablox;
its default value is <tt>[petablox.work.dir]/petablox_output/</tt>.
Property <tt>petablox.work.dir</tt> denotes the working directory during
Petablox's execution; its default value is the current directory.

<h3><a name="id2">Scope Construction Algorithms</a></h3>

<p>If property <tt>petablox.reuse.scope</tt> has value <tt>false</tt> or the
files specified by properties <tt>petablox.methods.file</tt> or
<tt>petablox.reflect.file</tt> do not exist, then Petablox computes analysis
scope using the algorithm specified by property
<tt>petablox.scope.kind</tt> and then writes the list of methods deemed
reachable and the reflection resolved by that algorithm to the files
specified by properties <tt>petablox.methods.file</tt> and
<tt>petablox.reflect.file</tt>, respectively.
<p>The possible values of property <tt>petablox.scope.kind</tt> are
[<tt>rta</tt><i>|</i><tt>cha</tt><i>|</i><tt>dynamic</tt>] (the default value is <tt>rta</tt>).
The following subsections describe the scope construction algorithm
that Petablox runs in each of these three cases.
In each case, Petablox at
least expects properties <tt>petablox.main.class</tt> and
<tt>petablox.class.path</tt> to be set to the fully-qualified name of the
program's main class (e.g., <tt>com.example.Main</tt>) and the
program's application classpath, respectively.

<h4><a name="id3">Rapid Type Analysis</a></h4>
<p>If property <tt>petablox.scope.kind</tt> has value <tt>rta</tt>, then Petablox
computes analysis scope statically using Rapid Type Analysis (RTA).
RTA is an iterative fixed-point algorithm.  It maintains a set of
reachable methods <i>M</i>.  The initial iteration starts by assuming that
only the main method in the main class is reachable (Petablox also
handles class initializer methods but we ignore them here for brevity;
we also ignore the set of reachable classes maintained besides the set
of reachable methods).  All object allocation sites <i>H</i> contained in
methods in <i>M</i> are deemed reachable (i.e., control-flow within method
bodies is ignored).  Whenever a dynamically-dispatching method call
site (i.e., an invokevirtual or invokeinterface site) with receiver of
static type <i>t</i> is encountered in a method in <i>M</i>, only subtypes of
<i>t</i> whose objects are allocated at some site in <i>H</i> are considered to
determine the possible target methods, and each such target method is
added to <i>M</i>.  The process terminates when no more methods can be
added.

<h4><a name="id4">Class Hierarchy Analysis</a></h4>
<p>If property <tt>petablox.scope.kind</tt> has value <tt>cha</tt>, then Petablox
computes analysis scope statically using Class Hierarchy Analysis (CHA).
The key difference between CHA and RTA is that for invokevirtual and
invokeinterface sites with receiver of static type <i>t</i>, CHA considers
<i>all</i> subtypes of <i>t</i> in the class hierarchy to determine the
possible target methods, whereas RTA restricts them to types of
objects allocated in methods deemed reachable so far.  As a result,
CHA is highly imprecise in practice, and also expensive since it
grossly overestimates the set of reachable classes and methods.
Nevertheless, Petablox allows users to control which classes are
included in the class hierarchy, and thereby control the
precision and cost of CHA, by setting property <tt>petablox.ch.kind</tt>,
whose possible values are [<tt>static</tt><i>|</i><tt>dynamic</tt>] (the default
value is <tt>static</tt>).
<p>Petablox first constructs the entire classpath of the given program by
concatenating in order the following classpaths:
<ol><li>The boot classpath, specified by property <tt>sun.boot.class.path</tt>.
<li>The library extensions classpath, comprising all jar files in
directory <tt>[java.home]/lib/dir/</tt>.
<li>The application classpath of the given program, specified by property <tt>petablox.class.path</tt>,
which is empty by default.
</ol>
<p>All classes in the entire classpath (resulting from items 1-3 above)
are included in the class hierarchy with the following exceptions:
<ul><li>Duplicate classes, i.e., classes with the same name occurring in more
than one classpath element; in this case, all occurrences except the
first are excluded.
<li>Any class whose name's prefix is specified in the value of property
<tt>petablox.scope.exclude</tt> (see Section <a href="#id6">*</a>).
<li>If property <tt>petablox.ch.kind</tt> has value <tt>dynamic</tt>, then
Petablox runs the given program and observes the set of all classes the
JVM loads; any class not in this set is excluded.
<li>If the superclass of a class C is missing or if an interface
implemented/extended by a class/interface C is missing, where
"missing" means that it is either not in the classpath resulting from
items 1-3 above or it is excluded by one of these rules, then C
itself is excluded.  Note that this rule is recursive, e.g., if C has
superclass B which in turn has superclass A, and A is missing, then
both B and C are excluded.
</ul>

<h4><a name="id5">Dynamic Analysis</a></h4>
<p>If property <tt>petablox.scope.kind</tt> has value <tt>dynamic</tt>, then Petablox
computes analysis scope
dynamically, by running the program and observing the
classes that are loaded at run-time.  The number of times the program
is run and the command-line arguments to be supplied to the program in
each run is specified by properties <tt>petablox.run.ids</tt> and
<tt>petablox.args.&lt;id&gt;</tt> for each run ID <tt>&lt;id&gt;</tt>.  By default, the
program is run only once, using run ID <tt>0</tt>, and without any
command-line arguments.  Only classes loaded in some run are regarded
as reachable but <i>all</i> methods of each loaded class are regarded
as reachable regardless of whether they were invoked in the run.  The
rationale behind this decision is to both reduce the run-time instrumentation
overhead and increase the predictive power of program analyses
performed using the computed analysis scope.

<h3><a name="id6">Scope Exclusion</a></h3>

<p>Petablox can be instructed to exclude certain classes in a given program 
from being analyzed.
This functionality might be desirable, for instance, if the given program
contains a larger framework (e.g., Hadoop or Android) which
must not be analyzed.
Petablox provides three properties for this purpose.
The value of each of these properties is a comma-separated list of prefixes
of names of classes.  Petablox treats the body of each method defined in
each such class as a no-op.
<ul><li>Property <tt>petablox.std.scope.exclude</tt> is intended to specify
classes to be excluded from the scope of <i>all</i> programs to be
analyzed, e.g., classes in the JDK standard library.  Its default
value is the empty list.
<li>Property <tt>petablox.ext.scope.exclude</tt> is intended to specify
classes to be excluded from the scope of specific programs to be
analyzed.  Its default value is the empty list.
<li>Property <tt>petablox.scope.exclude</tt> specifies the final list of
classes to be excluded from scope.  Its default value is
<tt>[petablox.std.scope.exclude]:[petablox.ext.scope.exclude]</tt>.
</ul>
<p><b>Note:</b> The value of each of the above properties is a list of <i>prefixes</i>,
not <i>regular expressions</i>.  A valid value is "<tt>java.,com.sun.</tt>",
but not "<tt>java.*,com.sun.*</tt>".