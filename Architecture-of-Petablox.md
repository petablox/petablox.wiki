<p>This chapter presents the high-level architecture of Petablox, depicted below, and describes its key components.
<div align="center"><p>
<img alt="" src="petablox_arch.png">
</p></div>
<b>Petablox Properties</b>
<p>All inputs to Petablox are specified by means of system properties.  Chapter
<a href="https://github.com/petablox-project/petablox/wiki/Petablox-Properties">\*</a> describes how to set properties and the meaning of each
property that is recognized by Petablox.
<p>The Java program to be analyzed is also specified via properties.  Chapter
<a href="https://github.com/petablox-project/petablox/wiki/Setting-up-a-Java-Program-for-Analysis">\*</a> describes how to setup a Java program for analysis using Petablox.
<p><b>Java Program Representation</b>
<p>Petablox analyzes Java bytecode, not Java source code, and thus only requires the
program's class files.  (Certain analyses, however, present their results at the
Java source code level, and thus require the program's Java source files as
well.) Petablox uses the <a href="http://sable.github.io/soot/">Soot</a> Java compiler
framework to convert the Java bytecode of the input Java program, one class file
at a time, into a three-address-like intermediate program representation called
<i>units</i> that is more suitable for analysis. Chapter <a href="https://github.com/petablox-project/petablox/wiki/Java-Program-Representation">\*</a> describes the java program representation in detail.
<p><b>Analysis Scope Construction</b>
<p>A pre-requisite to analyzing a Java program using any program analysis
framework, including Petablox, is to compute the <i>analysis scope</i>: which parts
of the program to analyze.  Petablox implements several standard scope construction
algorithms from the literature that differ in aspects such as scalability,
precision, and usability for the problem at hand.  Chapter <a href="https://github.com/petablox-project/petablox/wiki/Analysis-Scope-Construction">\*</a>
describes these algorithms in detail.
<p><b>Writing and Running Analyses</b>
<p>Petablox provides many standard analyses.  Chapter <a href="https://github.com/petablox-project/petablox/wiki/Predefined-Analyses">\*</a> describes
these analyses and explains how to run them.  Moreover, Petablox allows users to
write and run their own analyses, possibly atop the provided analyses.
<p>Each analysis in Petablox is written modularly, independent of other analyses,
along with lightweight annotations specifying the inputs and outputs of the
analysis.  Petablox's runtime automatically computes dependencies between analyses
(e.g., determines which analysis produces as output a result that is needed as
input by another analysis).  Before running a desired analysis, Petablox
recursively runs other analyses until the inputs to the desired analysis have
been computed; it finally runs the desired analysis to produce the outputs of
that analysis.
<p>Petablox can be invoked in one of two modes: <i>classic</i> or <i>modern</i>.  These
two modes defer in the semantics of dependencies between analyses.  In
particular, the classic mode is simpler to understand for novice users (the
dependencies are only data dependencies) but has a sequential runtime, whereas
the modern mode is harder to understand (there are both data and control
dependencies) but has a parallel runtime that is capable of running analyses
without dependencies between them in parallel.  The parallel runtime is based on
<a href="http://habanero.rice.edu/hj.html">Habanero-Java</a>, and the semantics of
the dependencies between analyses is based on the
<a href="http://habanero.rice.edu/cnc.html">Habanero Concurrent Collections (CnC)</a>
declarative parallel programming model.  Chapter <a href="https://github.com/petablox-project/petablox/wiki/A-Petablox-Project:-Tasks,-Targets-and-Dependencies">\*</a> expands upon
the modular architecture of analyses in Petablox.
<p>Petablox provides various <i>analysis templates</i>: classes containing boilerplate
code that can be extended by users to rapidly prototype different kinds of
analyses.  An example is class RHSAnalysis, named after [Reps, Horowitz, and
Sagiv 1995], which can be extended by users to write a summary-based
inter-procedural context-sensitive static analysis by merely specifying the
abstract domain and intra-procedural transfer functions.  Another example is
DynamicAnalysis, which can be extended by users to write a dynamic analysis by
merely specifying which of various provided events to instrument, and the
transfer functions for those events.  Chapters <a href="https://github.com/petablox-project/petablox/wiki/Writing-an-Analysis">\*</a> and
<a href="https://github.com/petablox-project/petablox/wiki/Running-an-Analysis">\*</a> describe how users can write and run their own analyses in
Petablox using the provided analysis templates.
<p><b>Dynamic Analysis</b>
<p>Petablox uses the <a href="http://www.javassist.org/">Javassist</a> Java bytecode
manipulation framework for instrumenting bytecode and doing dynamic analysis.
Petablox offers the most versatile capabilities of any existing dynamic analysis
framework for Java, particularly the ability to instrument the entire JDK
(including classes in package java.lang).  Specifically, it includes support
for:
<ul><li>offline as well as load-time instrumentation of Java bytecode;
<li>processing of dynamic analysis events online in the same JVM or offline in a
different JVM with an uninstrumented JDK (the latter circumvents performance and
correctness problems that can arise if a single JVM with an instrumented JDK is
used to generate and handle events); and
<li>allowing the event-generating and event-handling JVMs to run either serially
(by storing the entire trace of events to a regular file) or in parallel (by
streaming the trace of events in a piped file).
</ul>
<p>Chapter <a href="https://github.com/petablox-project/petablox/wiki/Dynamic-Analysis">\*</a> describes all aspects of dynamic analysis in Petablox.
<p><b>Datalog Analysis</b>
<p>A common way to rapidly prototype an analysis in Petablox is using a declarative
logic-programming language called Datalog.  Petablox uses the BDD-based Datalog
solver <a href="http://bddbddb.sourceforge.net/">bddbddb</a> to run analyes written
in Datalog.  Chapter <a href="https://github.com/petablox-project/petablox/wiki/Datalog-Analysis">\*</a> describes all aspects of such analyses.
