<p>A common way to rapidly prototype an analysis in Petablox is using a declarative
logic-programming language called Datalog.  This chapter describes all aspects
of Datalog analyses in Petablox.  Section [*](#id1) explains how to
write and run a Datalog analysis.  Section [*](#id2) explains how
to tune its performance.  Finally, Section [*](#sec:bdd) explains the
representation of BDDs (Binary Decision Diagrams) which are a data structure
central to executing Datalog analyses.

<h3><a name="id1">Writing a Datalog Analysis</a></h3>

<p>A Datalog analysis declares a bunch of input/output program relations, each over
one or more program domains, and provides a bunch of rules (constraints)
specifying how to compute the output relations from the input relations.  It can
be defined in any file with suffix <tt>.dlog</tt> in any directory in the path
specified by property <tt>petablox.dlog.analysis.path</tt>.  An example Datalog
analysis is shown below:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<font size="-1"><pre>
    # name=datarace-dlog

    # Program domains
    .include "E.dom"
    .include "F.dom"
    .include "T.dom"

    # BDD variable order
    .bddvarorder E0xE1_T0_T1_F0

    # Input/intermediate/output program relations
    field(e:E0,f:F0) input
    write(e:E0) input
    reach(t:T0,e:E0) input
    alias(e1:E0,e2:E1) input
    escape(e:E0) input
    unguarded(t1:T0,e1:E0,t2:T1,e2:E1) input
    hasWrite(e1:E0,e2:E1)
    candidate(e1:E0,e2:E1) 
    datarace(t1:T0,e1:E0, t2:T1,e2:E1) output

    # Analysis constraints
    hasWrite(e1,e2) :- write(e1).
    hasWrite(e1,e2) :- write(e2).
    candidate(e1,e2) :- field(e1,f), field(e2,f), hasWrite(e1,e2), e1 &lt;= e2.
    datarace(t1,e1,t2,e2) :- candidate(e1,e2), reach(t1,e1), reach(t2,e2), \
        alias(e1,e2), escape(e1), escape(e2), unguarded(t1,e1,t2,e2).
</pre>
</font>
</td></tr></tbody></table>

<p>Any line that begins with a "<tt>&#35;</tt>" is regarded a comment, except a
line of the form "<tt># name=&lt;ANALYSIS_NAME&gt;</tt>", which specifies the name
<tt>&lt;ANALYSIS_NAME&gt;</tt> of the Datalog analysis.
Each Datalog analysis is expected to have exactly one such line.
The above Datalog analysis is named <tt>datarace-dlog</tt>.
<p>The "<tt>.include "&lt;DOM_NAME&gt;.dom"</tt>" lines specify each domain named
<tt>&lt;DOM_NAME&gt;</tt> that is needed by the Datalog analysis, i.e., each domain over which
any relation that is input/output by the Datalog analysis is defined. 
The declaration of each such relation specifies the relation's schema:
all the domains over which the relation is defined.
If the same domain appears multiple times in a relation's schema then
contiguous integers starting from 0 must be used to distinguish them; for instance,
in the above example, <tt>candidate</tt> is a binary relation, both of whose
attributes have domain <tt>E</tt>, and they are distinguished as <tt>E0</tt> and <tt>E1</tt>.
<p>Each relation is represented symbolically (as opposed to explicitly)
using a graph-based data structure called a Binary Decision Diagram (BDD for short).
Each domain containing N elements is assigned log2(N) BDD variables.
The size of a BDD and the efficiency of operations on it depends heavily
on the order of these BDD variables.
The "<tt>.bddvarorder &lt;BDD_VAR_ORDER&gt;</tt>" line in the Datalog analysis enables the Datalog
analysis writer to specify this order.
It must list all domains along with their numerical suffixes, separated
by `<tt>&#95;</tt>' or `<tt>x</tt>'.
Using a `<tt>&#95;</tt>' between two domains, such as <tt>T0&#95;T1</tt>, means that the BDD variables assigned
to domain <tt>T0</tt> precede those assigned to domain <tt>T1</tt> in the BDD variable
order for this Datalog analysis.
Using a `<tt>x</tt>' between two domains, such as <tt>E0xE1</tt>, means that the
BDD variables assigned to domains <tt>E0</tt> and <tt>E1</tt>
will be interleaved in the BDD variable order for this Datalog analysis.
See Section [*](#sec:bdd) for more details on BDD representations.
<p>Each Datalog analysis rule is a Horn clause of the form
"<tt>R(t) :- R1(t1), ..., Rn(tn)</tt>"
meaning that if relations <tt>R1</tt>, ..., <tt>Rn</tt> contain tuples <tt>t1</tt>, ..., <tt>tn</tt>
respectively, then relation <tt>R</tt> contains tuple <tt>t</tt>.
A backslash may be used at the end of a line to break long rules for readability.
The Datalog analysis solver bddbddb used in Petablox does not apply any
sophisticated optimizations to simplify the rules; besides the BDD variable order,
the manner in which these rules are expressed heavily affects the performance of
the solver.  For instance, an important manual optimization involves breaking down
long rules into multiple shorter rules communicating via intermediate relations.
See Section [*](#id2) for hints on tuning the performance
of Datalog analyses.
<p>Running a Datalog analysis is no different from running any other kind of analysis
in Petablox.  See Chapter <a href="https://github.com/petablox-project/petablox/wiki/Running-an-Analysis">*</a> for how to run an analysis.

<h3><a name="id2">Tuning Performance</a></h3>

<p>There are several tricks analysis writers can try to improve the
performance of bddbddb, the Datalog solver used by Petablox, often
by several orders of magnitude.
Try these tricks by running the following command:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
ant -Ddlog.file=&lt;FILE&gt; -Dwork.dir=&lt;DIR&gt; solve
</pre>
</td></tr></tbody></table>

<p>where <tt>&lt;FILE&gt;</tt> is the file defining the Datalog analysis
to be tuned, and <tt>&lt;DIR&gt;</tt> is the directory containing the
program domains (<tt>*.dom</tt> files) and program relations (<tt>*.bdd</tt> files)
consumed by the analysis (this is by default the
<tt>petablox_output/bddbddb/</tt> directory generated
by a previous run of Petablox.
<ol><li><p>Set properties <code>noisy=yes</code>, <code>tracesolve=yes</code>, and <code>fulltracesolve=yes</code>
on the above command line and observe which rule gets "stuck" (i.e., takes several seconds to solve).
<code>fulltracesolve</code> is seldom useful, but <code>noisy</code> and <code>tracesolve</code> are
often very useful.  Once you identify the rule that is getting stuck, it
will also tell you which relations and which domains used in that rule,
and which operation on them, is taking a long time to solve.  Then try
to fix the problem with that rule by doing either or both of the following:
<ul><li>Break down the rule into multiple rules by creating intermediate relations (the more
relations you have on the RHS of a rule the slower it generally takes to solve
that rule).
<li>Change the relative order of the domains of those
relations in the BDD variable order
(note that you can use either `&#95;' or `x' between a pair of domains).
</ul>
<li><p>Once you have ensured that none of the rules is getting "stuck",
you will notice that some rules are applied too many times, and so
although each application of the rule itself isn't taking too much
time, the cumulative time for the rule is too much.  After finishing
solving a Datalog analysis, bddbddb prints how long each rule took to
solve (both in terms of the number of times it was applied and the
cumulative time it took).  It sorts the rules in the order of the
cumulative time.  You need to focus on the rules that took the most
time to solve (they will be at the bottom of the list).  Assuming you
removed the problem of rules getting "stuck", the rules will roughly
be in the order of the number of times they were applied.  Here is an
example:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
OUT&gt; Rule VH(u:V0,h:H0) :- VV(u:V0,v:V1), VH(v:V1,h:H0), VHfilter
(u:V0,h:H0).
OUT&gt;    Updates: 2871
OUT&gt;    Time: 6798 ms
OUT&gt;    Longest Iteration: 0 (0 ms)
OUT&gt; Rule IM(i:I0,m:M0) :- reachableI(i:I0), specIMV(i:I0,m:M0,v:V0), VH(v:V0,_:H0).
OUT&gt;    Updates: 5031
OUT&gt;    Time: 6972 ms
OUT&gt;    Longest Iteration: 0 (0 ms)
</pre>
</td></tr></tbody></table>

<p>Notice that the second rule was applied 5031 times whereas the first
was applied 2871 times.  More importantly, the second rule took 6972
milliseconds in all, compared to 6798 for the first rule.  Hence, you
should focus on the second rule first, and try to speed it up.  This
means that you should focus only on relations IM, reachableI, specIMV,
and VH, and the domains I0, M0, V0, and H0.  Any changes you make that
do not affect these relations and domains are unlikely to make your
solving faster.  In general, look at the last few rules, not just the
last one, and try to identify the "sub-analysis" of the Datalog analysis
that seems problematic, and then focus on speeding up just that sub-
analysis.
<li><p>You can add the <code>.split</code> keyword at the end of certain rules as a
hint to bddbddb to decompose those rules into simpler ones that can be
solved faster.  You can also set property <code>split_all_rules=yes</code> as shorthand
for splitting all rules without adding the <code>.split</code> keyword to any of
them, though I seldom find splitting all rules helpful.
<li><p>You can try to decompose a single Datalog analysis file into two separate Datalog analysis
files.  Of course, you cannot separate mutually-recursive rules into two
different analyses, but if you unnecessarily club
together rules that could have gone into different analyses, then they
can put conflicting demands on bddbddb (e.g., on the BDD variable order).
So if rule 2 uses the result of rule 1 and rule 1 does not use the result of
rule 2, then put rule 1 and rule 2 in separate Datalog analyses.
<li><p>Observe the sizes of the BDDs representing the relations that are
input and output.  bddbddb prints both the number of tuples in each
relation and the number of nodes in the BDD.  Try changing the
BDD variable order for the domains of the relation, and observe how the
number of nodes in the BDD for that relation change.  You will
notice that some orders perform remarkably better than others.  Then
note down these orders as invariants that you will not violate as
you tweak other things.
<li><p>The relative order of values *within* domains (e.g.,
in domains named <code>M</code>, <code>H</code>, <code>C</code>, etc. in Petablox) affects the
performance of bddbddb, but
I've never tried changing this and studying its effect.  It might be
worth trying.  For instance, John Whaley's PLDI'04 paper describes a
specific way in which he numbers contexts (in domain <code>C</code>) and that it was
fundamental to the speedup of his "infinity"-CFA points-to analysis.
<li><p>Finally, it is worth emphasizing that BDDs are not magic.
If your algorithm itself is fundamentally hard to scale, then BDDs are
unlikely to help you a whole lot.  Secondly, many things are awkward to
encode as integers (e.g., the abstract contexts in domain <code>C</code> 
in Petablox) or as Datalog rules.
For instance, I've noticed that summary-based context-sensitive program
analyses are hard to express in Datalog.  The may-happen-in-parallel
analysis provided in Petablox shows a relatively simple kind of summary-based
analysis that uses the Reps-Horwitz-Sagiv tabulation algorithm.  But this
is as far as I could get--more complicated summary-based algorithms are
best written in Java itself instead of Datalog.
</ol>

<h3><a name="sec:bdd">BDD Representation</a></h3>

<p>Each domain containing N elements is assigned log2(N) BDD variables in the underlying BDD factory with contiguous IDs.
For instance,
domain <tt>F0</tt> containing [128..256) elements will be assigned 8 variables with IDs (say) 63,64,65,66,67,68,69,70 and
domain <tt>Z0</tt> containing [8..16) elements will be assigned 4 variables with IDs (say) 105,106,107,108.
<p>If two domains are uninterleaved in the declared domain order in a Datalog program (i.e., `<tt>&#95;</tt>' is used instead of `<tt>x</tt>' between them),
then the BDD variables assigned to those domains are ordered in reverse order in the underlying BDD factory.
For instance, the BDD variable order corresponding to the declared domain order <tt>F0&#95;Z0</tt> is (in level2var format)
"70,69,68,67,66,65,64,63,108,107,106,105".
<p>If two domains are interleaved in the declared domain order in a Datalog program (i.e., `<tt>x</tt>' is used instead of `<tt>&#95;</tt>' between them),
then the BDD variables assigned to those domains are still ordered in reverse order of IDs in the underlying BDD factory,
but they are also interleaved.
For instance, the BDD variable order corresponding to the declared domain order <tt>F0xZ0</tt> is (in level2var format)
"70,108,69,107,68,106,67,105,66,65,64,63".
<p>Each BDD variable is at a unique "level" which is its 0-based position in the BDD variable order in the underlying BDD factory.
<p>We will next illustrate the format of a BDD stored on disk (in a .bdd file) using the following example:
<table border=1 frame=box rules=none cellpadding=8 bgcolor=CCFFFF width=100%
    ><tbody><tr><td colspan="1" align="LEFT">

<pre>
# V0:16 H0:12
# 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
# 82 83 84 85 86 87 88 89 90 91 92 93
28489 134
39 36 33 30 27 24 21 18 15 12 9 6 3 0 81 79 77 75 73 71 69 67 65 63 61 59 57 55  \
   53 51 82 80 78 76 74 72 70 68 66 64 62 60 58 56 54 52 37 34 31 28 25 22 19 16 \
   13 10 7 4 1 117 116 115 114 113 112 111 110 109 108 107 106 50 49 48 47 46 45 \
   44 43 42 41 40 105 104 103 102 101 100 99 98 97 96 95 94 93 92 91 90 89 88 87 \
   86 85 84 83 133 132 131 130 129 128 127 126 125 124 123 122 121 120 119 118   \
   38 35 32 29 26 23 20 17 14 11 8 5 2
287 83 0 1
349123 84 287 0
349138 85 0 349123
...
</pre>
</td></tr></tbody></table>

<p>The first comment line indicates the domains in the relation (in the above case, <tt>V0</tt> and <tt>H0</tt>,
represented using 16 and 12 unique BDD variables, respectively).
<p>If there are <i>N</i> domains, there are <i>N</i> following comment lines, each specifying the
BDD variables assigned to the corresponding domain.
<p>The following line has two numbers: the number of nodes in the represented BDD (28489 in this case) and the number of variables
in the BDD factory from which the BDD was dumped to disk.  Note that the number of variables (134 in this case) is not
necessarily the number of variables in the represented BDD (16+12=28 in this case) though it is guaranteed to be
greater than or equal to it.
<p>The following line specifies the BDD variable order in var2level format.  In this case, the specified order subsumes
<tt>V0&#95;H0</tt> (notice that levels "81 79 77 75 73 71 69 67 65 63 61 59 57 55 53 51", which are at positions "14 15 ... 28 29" 
in the specified order are lower than levels "105 104 103 102 101 100 99 98 97 96 95 94" which are at positions
"82 83 .. 92 93"). 
<p>Each of the following lines specifies a unique node in the represented BDD; it has format "X V L H" where:
<ul><li>X is the ID of the BDD node
<li>V is the ID of the bdd variable labeling that node (unless it is 0 or 1, in which case it represents a leaf node)
<li>L is the ID of the BDD node's low child
<li>H is the ID of the BDD node's high child
</ul>
<p>The order of these lines specifying BDD nodes is such that the lines specifying the BDD nodes in the L and H entries
of each BDD node are guaranteed to occur before the line specifying that BDD node (for instance, the L entry 287 on
the second line and the R entry 349123 on the third line are IDs of BDD nodes specified on the first and second lines,
respectively).
<p>Note on Terminology: 
The <i>support</i> of a BDD <tt>b</tt> is another BDD <tt>r</tt> = <tt>b.support()</tt>
that represents all the variables used in <tt>b</tt>.
The support BDD <tt>r</tt> is a linear tree each of whose nodes contains a separate variable,
the low branch is 0, and high branch is the node representing the next variable.
To list all the variables used in a BDD <tt>b</tt> use <tt>r.scanSet()</tt>.
Needless to say, <tt>scanSet()</tt> simply walks along the high branches
starting at the root of BDD <tt>r</tt>.