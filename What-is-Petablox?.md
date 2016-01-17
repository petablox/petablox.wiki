<p>Petablox is a program analysis platform that enables users to productively design,
implement, evaluate, and combine a broad variety of static and dynamic program
analyses for Java bytecode. It has the following key features:
<ul><li><p>It provides various off-the-shelf analyses (e.g., various may-alias and
call-graph analyses; thread-escape analysis; static slicing analysis; static and
dynamic concurrency analyses for finding races, deadlocks, and atomicity
violations; etc.)
<li><p>It allows users to express a broad range of analyses, including both static and
dynamic analyses, analyses written imperatively in Java or declaratively in
Datalog, summary-based as well as cloning-based inter-procedural
context-sensitive analyses, iterative refinement-based analyses, client-driven
analyses, and combined static/dynamic analyses.
<li><p>It executes analyses in a demand-driven fashion, caches results computed by each
analysis for reuse by other analyses without re-computation, and can execute
analyses without dependencies between them in parallel.
<li><p>It guarantees that the result is the same regardless of the order in which
different analyses are executed; moreover, results can be shared across
different runs.
</ul>
<p>Petablox is intended to work on a variety of platforms, including Linux,
Windows/Cygwin, and MacOS.  It is open-source software distributed under
the <a href="http://www.opensource.org/licenses/bsd-license.php">New BSD License</a>.  Improvements by users are welcome and encouraged.  The project
website is <a href="https://github.com/petablox-project/petablox">https://github.com/petablox-project/petablox</a>.