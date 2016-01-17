<p>In order to facilitate heavy reuse and rapid prototyping, each analysis in Petablox is
written modularly, independent of other analyses, along with lightweight annotations
specifying the inputs and outputs of the analysis.
In each run, upon startup, Petablox organizes all analyses and their inputs and outputs
(collectively called analysis results) using a global entity
called a <i>project</i>.  More concretely, a project consists of a set of
analyses called <i>tasks</i>, a set of analysis results called <i>targets</i>, and
a set of data/control dependencies between tasks and targets.
<p>The project built in a particular run is of either of the following two kinds,
depending upon whether the value of property <tt>petablox.classic</tt> is true or false, respectively.
<ul><li>a <i>classic project</i>, represented as an object of
class <a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/project/ClassicProject.html"><tt>petablox.project.ClassicProject</tt></a>.
<li>a <i>modern project</i>, represented as an object of
class <a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/project/ModernProject.html"><tt>petablox.project.ModernProject</tt></a>.
</ul>
The project representation can be obtained by calling static method <tt>g()</tt> of the
corresponding class.
A classic project is built by default.
The two kinds of projects differ
primarily in that the only kind of dependencies in a classic
project are data dependencies whereas both data and control dependencies are
allowed in a modern project.  The key advantage of a modern project is that it
can schedule independent tasks in parallel whereas a classic project always
runs tasks sequentially.  This chapter focusses on classic projects as the
runtime for modern projects is still under development.
We next explain how Petablox builds a classic project
(a set of tasks, a set of targets, and a set of dependencies between them).
<p><b>Tasks:</b>
There are two kinds of tasks corresponding to the two broad kinds of analyses in
Petablox: those written imperatively in Java and those written declaratively in
Datalog.  They are summarized in the following table:
<table border=1 cellpadding=10><tbody><tr><td colspan="1" align="LEFT">

Kind: </td><td colspan="1" align="CENTER"> imperative (see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Writing-an-Analysis">*</a>) </td><td colspan="1" align="CENTER"> declarative (see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Datalog-Analysis">*</a>) </td></tr>
<tr><td colspan="1" align="LEFT">
Location: </td><td colspan="1" align="CENTER">
  <table><tbody><tr><td colspan="1" align="CENTER">

  a <tt>.class</tt> file in the path denoted by property </td></tr>
<tr><td colspan="1" align="CENTER">
<tt>petablox.java.analysis.path</tt> compiled </td></tr>
<tr><td colspan="1" align="CENTER">
from a <tt>@Petablox</tt>-annotated class implementing </td></tr>
<tr><td colspan="1" align="CENTER">
interface <a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/project/ITask.html"><tt>petablox.project.ITask</tt></a> 
  </td></tr></tbody></table>
 </td><td colspan="1" align="CENTER">
  <table><tbody><tr><td colspan="1" align="CENTER">

  a <tt>.dlog</tt> file in the path denoted by property </td></tr>
<tr><td colspan="1" align="CENTER">
<tt>petablox.dlog.analysis.path</tt>
  </td></tr></tbody></table>
 </td></tr>
<tr><td colspan="1" align="LEFT">
Name: </td><td colspan="1" align="CENTER"> via stmt <code>name="&lt;NAME&gt;"</code> in <tt>@Petablox</tt> annotation </td><td colspan="1" align="CENTER"> via line "<code># name=&lt;NAME&gt;</code>" in <tt>.dlog</tt> file </td></tr>
<tr><td colspan="1" align="LEFT">
Form: </td><td colspan="1" align="CENTER">
  an instance of the <tt>@Petablox</tt>-annotated class </td><td colspan="1" align="CENTER">
  <table><tbody><tr><td colspan="1" align="CENTER">

  an instance of class </td></tr>
<tr><td colspan="1" align="CENTER">
<a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/analyses/DlogAnalysis.html"><tt>petablox.project.analyses.DlogAnalysis</tt></a>
  </td></tr></tbody></table>

</td></tr></tbody></table>

<p>Each task in Petablox is of the form "<tt>&#123; C1, ..., Cn &#125; T &#123; P1, ..., Pm &#125;</tt>" where:
<ul><li><tt>T</tt> is the code provided by the user to be executed when the task is executed,
<li><tt>C1</tt>, ..., <tt>Cn</tt> are the names of zero or more targets specified by the user as being
consumed by the task, and
<li><tt>P1</tt>, ..., <tt>Pm</tt> are the names of zero or more targets specified by the user as being
produced by the task.
</ul>
The consumed targets may be produced by other tasks and, likewise, the produced
targets may be consumed by other tasks.
<p><b>Targets:</b>
The set of targets in a project includes each target that is specified as
consumed/produced by some task in the project.  When defining tasks, the user implicitly or
explicitly provides the class (type) of each target.
Petablox reports a runtime error if a target has no type or has multiple types.
Otherwise, it creates a separate instance of that class to represent that target.
<p><b>Dependencies:</b>
Petablox computes a dependency graph as a directed graph whose
nodes are all tasks and targets computed as above, and:
<ul><li>There is an edge from a target C to a task T if the user has specified that T consumes C.
<li>There is an edge from a task T to a target P is the user has specified that T produces P.
</ul>
<p>We next present an example project to illustrate various concepts in the rest of
this chapter:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
{} T1 { R1 }
{} T2 { R1 }
{ R4} T3 { R2 }
{ R1, R2 } T4 { R3, R4 }
</pre>
</td></tr></tbody></table>
 
<p>The set of tasks in this project is &#123; <tt>T1</tt>, <tt>T2</tt>, <tt>T3</tt>, <tt>T4</tt> &#125;
and the set of targets in the project is &#123; <tt>R1</tt>, <tt>R2</tt>, <tt>R3</tt>, <tt>R4</tt> &#125;.
The dependency graph is as follows:
<div align="center"><p>
<img alt="" src="dependency_graph.png">
</p></div>
Class <a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/project/ClassicProject.html"><tt>petablox.project.ClassicProject</tt></a>
provides a rich API (in the form of public instance methods) for accessing tasks
and targets in the project, for running tasks, and for resetting tasks and
targets.  The most commonly used methods are as follows:
<table border=1 cellpadding=10><tbody><tr><td colspan="1" align="LEFT">

<code>ITask getTask(String name)</code> </td><td colspan="1" align="LEFT"> Representation of the task named <tt>name</tt>. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>Object getTrgt(String name)</code> </td><td colspan="1" align="LEFT"> Representation of the target named <tt>name</tt>. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>ITask runTask(String name)</code> </td><td colspan="1" align="LEFT"> Execute the task named <tt>name</tt>. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>boolean isTaskDone(String name)</code> </td><td colspan="1" align="LEFT"> Whether task named <tt>name</tt> has alread been executed. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>boolean isTrgtDone(String name)</code> </td><td colspan="1" align="LEFT"> Whether target named <tt>name</tt> has already been computed. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>void setTaskDone(String name)</code> </td><td colspan="1" align="LEFT"> Force task named <tt>name</tt> to not be executed
the next time it is demanded. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>void setTrgtDone(String name)</code> </td><td colspan="1" align="LEFT"> Force target named <tt>name</tt> to
not be computed the next time it is demanded.  </td></tr>
<tr><td colspan="1" align="LEFT">
<code>void resetTaskDone(String name)</code> </td><td colspan="1" align="LEFT"> Force task named <tt>name</tt> to be executed
the next time it is demanded. </td></tr>
<tr><td colspan="1" align="LEFT">
<code>void resetTrgtDone(String name)</code> </td><td colspan="1" align="LEFT"> Force target named <tt>name</tt> to
be computed the next time it is demanded.  </td></tr></tbody></table>

<p>We next explain the above methods.
<p>The <tt>getTask(name)</tt> and <tt>getTrgt(name)</tt> methods provides the representation
of the unique task or the unique target, respectively, with the specified name, if it exists,
and a runtime error otherwise.
<p>A "done" bit, initialized to false, is kept with each task and each target in
the project.  The operation of the remaining methods above involves this bit.
<p>The <tt>runTask(name)</tt> method runs the task with the specified name, if it exists,
and reports a runtime error otherwise.  Running a task proceeds as follows.
If the done bit of the task is true, no action is taken.  Otherwise, 
suppose the task is of the form "<tt>&#123; C1, ..., Cn &#125; T &#123; P1, ..., Pm &#125;</tt>".  Then,
the following two actions are taken in order:
<ol><li>For each of the consumed targets <tt>C1</tt>, ..., <tt>Cn</tt> 
whose done bit is false, the unique task in the project producing that target 
is run recursively.
A runtime error is reported if no such task exists or if multiple such tasks exist.
<li>Once all consumed targets are computed, the code <tt>T</tt> of this task itself is run.
<li>Finally, the done bit of this task as well as of each of its produced targets
<tt>P1</tt>, ..., <tt>Pn</tt> is set to true.
</ol>
<p>It is the user's responsibility to ensure termination in the case in which there are
cycles in the dependency graph.  The <tt>isTaskDone(name)</tt> and <tt>isTrgtDone(name)</tt>
methods can be used in the code <tt>T</tt> of any task to enquire
whether the done bit of the task or target with the specified name is set to true.
Moreover, methods <tt>setTaskDone(name)</tt>, <tt>setTrgtDone(name)</tt> can be used to set
the done bit of the task or target with the specified name to true, and likewise,
methods <tt>resetTaskDone(name)</tt> and <tt>resetTrgtDone(name)</tt> can be used
to set the done bit to false.
<p>It is possible to run tasks from the command-line of Petablox by specifying the value of property
<tt>petablox.run.analyses</tt> as a comma-separated list of the names of tasks to be run in order
(see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Running-an-Analysis">*</a>).
<p>We next illustrate the above concepts using the above example.
Suppose Petablox is run with the value of property <tt>petablox.run.analyses</tt> as "<tt>T4</tt>".
This causes <tt>runTask(T4)</tt> to be called.  The done bit of task <tt>T4</tt> is initialized to false.
Hence, the done bit of its first consumed target <tt>R1</tt> is checked.
Since it is also initialized to false, the unique task producing
target <tt>R1</tt> is demanded.  However, multiple tasks <tt>T1</tt> and <tt>T2</tt> 
producing target <tt>R1</tt> are found in the project, resulting in a runtime error which
reports the ambiguity between tasks <tt>T1</tt> and <tt>T2</tt>.
<p>To resolve the ambiguity (say in favor of task <tt>T1</tt>), the user can
specify the value of property <tt>petablox.run.analyses</tt> as "<tt>T1</tt>,<tt>T4</tt>".  This
time, <tt>runTask(T1)</tt> is called followed by <tt>runTask(T4)</tt>.
Since the done bit of task <tt>T1</tt> is initialized to false and it has no consumed
targets, <tt>runTask(T1)</tt> simply executes the code of task <tt>T1</tt>, and sets
the done bit of task <tt>T1</tt> and of its only produced target <tt>R1</tt> to true.
Next, the call to <tt>runTask(T4)</tt> proceeds as described in the previous run
above, but this time the done bit of target <tt>R1</tt> consumed by task <tt>T4</tt> is
set to true.  Hence, the demand for the unique task producing target <tt>R1</tt> (and
the ensuing ambiguity runtime error) is averted.  However, this time a different
problem occurs: the done bit of the other target <tt>R2</tt> consumed by task <tt>T4</tt> is
initialized to false, which results in a call to <tt>runTask(T3)</tt>
(since task <tt>T3</tt> is the unique task that produces target <tt>R2</tt>), which in turn
results in a call to <tt>runTask(T4)</tt>.  The result is infinite 
mutually-recursive calls to <tt>runTask(T4)</tt> and <tt>runTask(T3)</tt> unless the
code of task <tt>T3</tt> or <tt>T4</tt> averts it by
calling <tt>setTaskDone</tt> or <tt>setTrgtDone</tt> on some task or target
in the cycle.
This scenario resulting from a cycle in the dependence graph is rare in practice.
It typically occurs in the case of iterative refinement-based client-driven analyses:
the output of such an analysis in one iteration is fed as an input to the same analysis
in a subsequent iteration.  The code of such an analysis must explicitly
control execution as described above to avert infinite recursion.