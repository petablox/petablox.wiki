# Preface

## Organization of this Guide

<p>Petablox is a program analysis platform that is both <i>stand-alone</i>, in that it
provides many standard analyses for users to run, and <i>extensible</i>, in that
it allows users to write and run their own analyses, possibly atop the provided
analyses.  As a result, Petablox has two kinds of users: <i>end-users</i>, who only
wish to run predefined analyses, and <i>developers</i>, who additionally wish to
write and run their own analyses.
<p>For convenience, this user guide consists of two parts: a
<a href="https://github.com/petablox-project/petablox/wiki/Guide-for-End-Users&#95;guide.html">guide for end-users</a> and a
<a href="https://github.com/petablox-project/petablox/wiki/Guide-for-Developers&#95;guide.html">guide for developers</a>.  Unlike end-users,
developers need to understand Petablox's source code and API, and code written by
them is executed as part of a Petablox run.  Hence, the guide for end-users
concerns how to run Petablox, and the guide for developers concerns how to extend
Petablox.

## Acknowledgments

<p>Petablox would not be possible without the following open-source software:
<ul><li><a href="http://sable.github.io/soot/">Soot</a>, a Java compiler framework
<li><a href="http://www.javassist.org/">Javassist</a>, a Java bytecode manipulation framework
<li><a href="http://bddbddb.sourceforge.net/">bddbddb</a>, a BDD-based Datalog solver
</ul>
<p>Petablox additionally relies on the following open-source tools and libraries:
<ul><li><a href="http://ant-contrib.sourceforge.net/">Ant-Contrib</a>,
a collection of useful Ant tasks  
<li><a href="http://buddy.sourceforge.net/">BuDDy</a>, a BDD library
<li><a href="http://trove4j.sourceforge.net/">GNU Trove</a>,
a primitive collections library for Java
<li><a href="http://www.java2html.com/">Java2HTML</a> and
<a href="http://www.java2html.de/">Java2Html</a>, Java-to-HTML tools
<li><a href="http://saxon.sourceforge.net/">Saxon</a>, an XSLT processor
</ul>