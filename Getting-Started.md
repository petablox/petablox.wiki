This chapter describes how to download, install, and run Petablox. Section * describes how to obtain pre-built binaries of Petablox. Section * describes how to obtain the source code of Petablox and Section * explains how to build it. Finally, Section * describes how to run Petablox.

### Downloading Binaries

To obtain Petablox's pre-built binaries, download and uncompress file petablox-bin-2.0.tar.gz. It includes the following files:

petablox.jar, which contains the class files of Petablox and of libraries used by Petablox.
libbuddy.so, buddy.dll, and libbuddy.dylib: you can keep one of these files depending upon whether you intend to run Petablox on Linux, Windows/Cygwin, or MacOS, respectively. These files are needed only if you want BDD library BuDDy to be used when the BDD-based Datalog solver bddbddb in Petablox runs analyses written in Datalog.
libpetablox_instr_agent.so: this file is needed only if you want the JVMTI-based bytecode instrumentation agent to be used when Petablox runs dynamic analyses.
Novice users can ignore items (2) and (3) until they become more familiar with Petablox. The binaries mentioned in items (2) and (3) might not be compatible with your machine, in which case you can either forgo using them (with hardly any noticeable difference in functionality), or you can download the sources (see Section *) and build them yourself (see Section *).

### Downloading Source Code

To obtain Petablox's source code, download and uncompress the following files:

Mandatory: file petablox-src-2.0.tar.gz, which contains Petablox's source code and jars of libraries used by Petablox.
Optional: file petablox-libsrc-2.0.tar.gz, which contains the source code of libraries used by Petablox (e.g., joeq, javassist, bddbddb, etc.)
Alternatively, you can obtain the latest development snapshot from the SVN repository by running the following command:

svn checkout http://jpetablox.googlecode.com/svn/trunk/ petablox
Instead of checking out the entire trunk/, which contains several sub-directories, you can check out specific sub-directories:

main/ contains Petablox's source code and jars of libraries used by Petablox.
libsrc/ contains the source code of libraries used by Petablox (e.g., joeq, javassist, bddbddb, etc.).
test/ contains Petablox's regression tests.
many more; these might eventually move under main/.
Files petablox-2.0-src.tar.gz and petablox-2.0-libsrc.tar.gz mentioned above are essentially stable releases of the main/ and libsrc/ directories, respectively.

### Compiling the Source Code

Compiling Petablox's source code requires the following software:

JVM for Java 5 or higher, e.g. IBM J9 or Oracle HotSpot.
Apache Ant, a Java build tool.
Petablox's main directory contains a file named build.xml which is interpreted by Apache Ant. To see the various possible targets, simply run command "ant" in that directory.

To compile Petablox, run command "ant compile" in the same directory. This will compile Petablox's Java sources from src/ to class files in classes/, as well as build a jar file petablox.jar that contains these class files as well as those in the jars of libraries that are used by Petablox and are provided under lib/ (e.g., joeq.jar, javassist.jar, bddbddb.jar, etc.). Additionally:

If system property petablox.use.buddy is set to true, then the C source code of BDD library BuDDy from directory bdd/ will be compiled to a shared library named (libbuddy.so on Linux, buddy.dll on Windows, and libbuddy.dylib on MacOS; this library is used by BDD-based Datalog solver bddbddb in Petablox for running analyses written in Datalog.

If system property petablox.use.jvmti is set to true, then the C++ source code of the JVMTI-based bytecode instrumentation agent from directory agent/ will be compiled to a shared library named libpetablox_instr_agent.so on all architectures; this agent is used in Petablox for computing analysis scope dynamically and for running dynamic analyses.

Properties petablox.use.buddy and petablox.use.jvmti are defined in a file named petablox.properties in Petablox's main directory. The default value of both these properties is false. If you set either of them to true, then you will also need a utility like GNU Make (to run the Makefile's in directories bdd/ and agent/) and a C++ compiler (to build the above shared libraries).

### Running Petablox

Running Petablox requires a JVM supporting Java 5 or higher. There are two equivalent commands to run Petablox.

One command, which is available in the source and binary installations of Petablox, is:

java -cp <CHORD_MAIN_DIR>/petablox.jar -D<key1>=<val1> ... -D<keyN>=<valN> petablox.project.Boot
where <CHORD_MAIN_DIR> denotes the directory containing file petablox.jar; that directory is also expected to contain any shared libraries in Petablox's installation (e.g., libbuddy.so and libpetablox_instr_agent.so).

The alternate command, which is available only in the source installation of Petablox, is:

ant -f <CHORD_MAIN_DIR>/build.xml -D<key1>=<val1> ... -D<keyN>=<valN> run
This command requires Apache Ant (a Java build tool) to be installed on your machine. This command is used throughout this guide. Also, the "-f <CHORD_MAIN_DIR>/build.xml" argument in the command is omitted for brevity.

Each "-D<key>=<val>" argument in either of the above commands sets the system property named <key> to the value denoted by <val>. The only way to specify inputs to Petablox is via system properties; there is no command-line argument processing. Chapter * describes all system properties recognized by Petablox.