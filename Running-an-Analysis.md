<p>This chapter describes how to run an analysis in Petablox.  Broadly, there are two
kinds of analyses in Petablox: those written imperatively in Java and those written
declaratively in Datalog. They are summarized in the following table:
<table border=1 cellpadding=10><tbody><tr><td colspan="1" align="LEFT">

Kind:
  </td><td colspan="1" align="CENTER"> imperative (see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Writing-an-Analysis">*</a>)
  </td><td colspan="1" align="CENTER"> declarative (see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Datalog-Analysis">*</a>) </td></tr>
<tr><td colspan="1" align="LEFT">
Location:
  </td><td colspan="1" align="CENTER"> <table><tbody><tr><td colspan="1" align="CENTER">

    a <tt>.class</tt> file in the path denoted by property </td></tr>
<tr><td colspan="1" align="CENTER">
<tt>petablox.java.analysis.path</tt> compiled </td></tr>
<tr><td colspan="1" align="CENTER">
from a <tt>@Petablox</tt>-annotated class implementing </td></tr>
<tr><td colspan="1" align="CENTER">
interface <a href="https://github.com/petablox-project/petablox/tree/master/src/petablox/project/ITask.html"><tt>petablox.project.ITask</tt></a>
      </td></tr></tbody></table>

  </td><td colspan="1" align="CENTER"> <table><tbody><tr><td colspan="1" align="CENTER">

      a <tt>.dlog</tt> file in the path denoted by property </td></tr>
<tr><td colspan="1" align="CENTER">
<tt>petablox.dlog.analysis.path</tt>
      </td></tr></tbody></table>
 </td></tr>
<tr><td colspan="1" align="LEFT">
Name:
  </td><td colspan="1" align="CENTER"> via stmt <code>name="&lt;NAME&gt;"</code> in <tt>@Petablox</tt> annotation
  </td><td colspan="1" align="CENTER"> via line "<code># name=&lt;NAME&gt;</code>" in <tt>.dlog</tt> file </td></tr></tbody></table>

<p>In its most general form, the command for running an analysis is as follows:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
ant -Dpetablox.work.dir=&lt;WORK_DIR&gt; -Dpetablox.run.analyses=&lt;ANALYSIS_NAME&gt; \
    -Dpetablox.dlog.analysis.path=&lt;DLOG_ANALYSIS_PATH&gt; \
    -Dpetablox.java.analysis.path=&lt;JAVA_ANALYSIS_PATH&gt; run
</pre>
</td></tr></tbody></table>

<p>where:
<ul><li><tt>&lt;WORK_DIR&gt;</tt> is a directory containing a file named
<tt>petablox.properties</tt> that defines various properties of the Java program to be
analyzed that might be needed by the analysis being run, such as the program's
main class, the program's application classpath, etc.
(see Chapter <a href="https://github.com/petablox-project/petablox/wiki/Setting-up-a-Java-Program-for-Analysis">*</a>).
<li><tt>&lt;ANALYSIS_NAME&gt;</tt> is the name of the analysis to run.  More generally, it
can be a comma-separated list of names of analyses to run in order.
<li><tt>&lt;JAVA_ANALYSIS_PATH&gt;</tt> is a path specifying all imperative analyses written
in Java that might be needed to run the desired analysis.
<li><tt>&lt;DLOG_ANALYSIS_PATH&gt;</tt> is a path specifying all declarative analyses
written in Datalog that might be needed to run the desired analysis.
</ul>
<p>Each analysis in Petablox is written modularly, independent of other analyses,
along with lightweight annotations specifying the inputs and outputs of the
analysis.  Petablox's runtime automatically computes dependencies between analyses
(e.g., determines which analysis produces as output a result that is needed as
input by another analysis).  Before running the desired analysis named
<tt>&lt;ANALYSIS_NAME&gt;</tt>, Petablox recursively runs other analyses until the inputs
to the desired analysis have been computed; it finally runs the desired analysis
to produce the outputs of that analysis.  Chapter <a href="https://github.com/petablox-project/petablox/wiki/A-Petablox-Project:-Tasks,-Targets-and-Dependencies">*</a> explains
this process in detail.  Each of these analyses must occur in the path denoted
by <tt>&lt;JAVA_ANALYSIS_PATH&gt;</tt> or <tt>&lt;DLOG_ANALYSIS_PATH&gt;</tt>, depending upon
whether the analysis is written imperatively in Java or declaratively in
Datalog, respectively.
<p>Petablox provides shorthand ways for specifying analysis paths by means of the
following six properties:
<table border=1 cellpadding=10><tbody><tr><td colspan="1" align="CENTER">

Analysis Kind
  </td><td colspan="1" align="CENTER"> Predefined
  </td><td colspan="1" align="CENTER"> User-defined
  </td><td colspan="1" align="CENTER"> All </td></tr>
<tr><td colspan="1" align="CENTER">
imperative
  </td><td colspan="1" align="LEFT"> <tt>petablox.std.java.analysis.path</tt>
  </td><td colspan="1" align="LEFT"> <tt>petablox.ext.java.analysis.path</tt>
  </td><td colspan="1" align="LEFT"> <tt>petablox.java.analysis.path</tt> </td></tr>
<tr><td colspan="1" align="CENTER">
declarative
  </td><td colspan="1" align="LEFT"> <tt>petablox.std.dlog.analysis.path</tt>
  </td><td colspan="1" align="LEFT"> <tt>petablox.ext.dlog.analysis.path</tt>
  </td><td colspan="1" align="LEFT"> <tt>petablox.dlog.analysis.path</tt>
</td></tr></tbody></table>

<p>The paths specified by the <tt>petablox.std.*.analysis.path</tt> properties
conventionally include all "standard" analyses: analyses that are predefined
in Petablox.  The default value of each of these properties is the absolute path
of file <tt>petablox.jar</tt>.  Normally, users must not change the value of these
properties.
<p>The paths specified by the <tt>petablox.ext.*.analysis.path</tt> properties
conventionally include all "external" analyses: analyses that are written by
users.  The default value of each of these properties is the empty path.
<p>The paths specified by the <tt>petablox.*.analysis.path</tt> properties include
<i>all</i> analyses: both standard and external ones.  The default value of each
of these properties is simply the concatenation of the values of the
corresponding two properties above that specify the paths of standard and
external analyses.  Normally, users must not change the value of these
properties.
<p>Running the above command can cause Petablox to report a runtime error in the
following scenarios:
<ul><li>Either no included analysis or multiple included analyses are named
<tt>&lt;ANALYSIS_NAME&gt;</tt>.
<li>A result declared as consumed by the analysis named <tt>&lt;ANALYSIS_NAME&gt;</tt>
(or by some analysis on which the specified analysis is dependent directly or
transitively) is either not declared as produced by any included analysis or
is declared as produced by multiple included analyses.
</ul>
<p>To fix the error resulting from the "missing analysis" case in both the above
scenarios, simply include the missing analysis in the path specified by
properties <tt>petablox.*.analysis.path</tt>.
<p>To fix the error resulting from the "ambiguous analysis" case in both the
above scenarios, the names <tt>A1</tt>, ..., <tt>An</tt> of all analyses that were
involved in the ambiguity are provided in the error report.  Suppose <tt>Ai</tt>
is the desired analysis from this set.  Then, one way to fix the error is to
exclude all analyses in that set except analysis <tt>Ai</tt> from the path
specified by properties <tt>petablox.*.analysis.path</tt>.  A better way is to
specify the names of <i>multiple</i> analyses in the value of property
<tt>petablox.run.analyses</tt> (recall that this property allows a comma-separated
list of names of analyses to be run in order).  Specifically, the value of
this property must specify the name of the desired analysis <tt>Ai</tt>
<i>before</i> the name of the analysis that caused the ambiguity error.
<p>The above command is for users who have defined their own analyses and wish
to run them.  The following simpler command that uses the default values for
properties <tt>petablox.*.analysis.path</tt> suffices for users who only wish to run
analyses predefined in Petablox:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
ant -Dpetablox.work.dir=&lt;WORK_DIR&gt; -Dpetablox.run.analyses=&lt;ANALYSIS_NAME&gt; run
</pre>
</td></tr></tbody></table>

<p>Section <a href="https://github.com/petablox-project/petablox/wiki/Predefined-Analyses#id1">*</a> illustrates this command using an example
predefined analysis in Petablox.