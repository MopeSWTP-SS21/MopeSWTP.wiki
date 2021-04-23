# Development Environment

This Guide describes the Setup of our DevEnv.

### OS: Pop! OS
We are Running POP! OS via Virtualbox.

Installation Guide: https://www.how2shout.com/linux/how-to-install-pop-os-in-virtualbox-virtual-machine/

encryption: encrypt1   (make sure you're typing y and not z;) )

HomeUser: swtp

Password: swtp1

### Additional Software
* Git `sudo apt-get install git`
* mlocate `apt install mlocate`
* Atom (Installed via POP!_Shop)
* mope-atom-plugin (https://github.com/THM-MoTE/mope-atom-plugin)
* mope-server Version 0.7.2 
> Installation via Atom-Pugin caused some Problems

> download latest Version from https://github.com/THM-MoTE/mope-server/releases 
* jdk (v11.0.10) `sudo apt install default-jdk` 
> `sudo su`

> `export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64`

> ``echo "JAVA_HOME='/usr/lib/jvm/java-11-openjdk-amd64'" >> /etc/environment`` (Set JavaHome permanetnly) 
* open modelica (https://openmodelica.org/download/download-linux)
* modelica libraries ``for PKG in `apt-cache search "omlib-.*" | cut -d" " -f1\`; do sudo apt-get install -y "$PKG"; done ``
* scala and sbt (https://www.techrepublic.com/article/how-to-install-sbt-on-ubuntu-for-scala-and-java-projects/)

### Some Modelica Models
Path: /home/swtp/modelica

### mope.conf
Path : /home/swtp/.config/mope/mope.conf

```
#application mode; DEV or PROD
app.mode = DEV

http.interface = localhost
http.port = 9002

#which compiler to use?
#Currently we are supporting OpenModelica (omc) and JModelica (jm)
compiler = omc

#where is the compiler?
#Either the OpenModelica compiler-executable called "omc" or
#the "IPython script" delivered from JModelica, which should be located at:
#${JMODELICA_HOME}/IPython
compilerExecutable = "/usr/bin/omc"

#always english error messages?
forceEnglish = true

#stop server after all clients left?
exitOnLastDisconnect = false

#timeout (seconds) for actors asking other actors
defaultAskTimeout = 60

#index files or retrieve files always when compiling?
indexFiles = true

mote {
  #moveExecutable = "/usr/bin/move.jar"
}
simulation {
  numberOfIntervals = 100
}
```

### MoPE dev
Path: /home/swtp/MoPE

Error during `sbt compile` of omc-java-api:
```

[warn] 
[warn] 	Note: Some unresolved dependencies have extra attributes.  Check that these dependencies exist with the requested attributes.
[warn] 		com.simplytyped:sbt-antlr4:0.7.11 (sbtVersion=1.0, scalaVersion=2.12)
[warn] 
[warn] 	Note: Unresolved dependencies path:
[error] sbt.librarymanagement.ResolveException: Error downloading com.simplytyped:sbt-antlr4;sbtVersion=1.0;scalaVersion=2.12:0.7.11
[error]   Not found
[error]   Not found
[error]   not found: https://repo1.maven.org/maven2/com/simplytyped/sbt-antlr4_2.12_1.0/0.7.11/sbt-antlr4-0.7.11.pom
[error]   not found: /root/.ivy2/localcom.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[error]   not found: https://repo.scala-sbt.org/scalasbt/sbt-plugin-releases/com.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[error]   not found: https://repo.typesafe.com/typesafe/ivy-releases/com.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[error] 	at lmcoursier.CoursierDependencyResolution.unresolvedWarningOrThrow(CoursierDependencyResolution.scala:258)
[error] 	at lmcoursier.CoursierDependencyResolution.$anonfun$update$38(CoursierDependencyResolution.scala:227)
[error] 	at scala.util.Either$LeftProjection.map(Either.scala:573)
[error] 	at lmcoursier.CoursierDependencyResolution.update(CoursierDependencyResolution.scala:227)
[error] 	at sbt.librarymanagement.DependencyResolution.update(DependencyResolution.scala:60)
[error] 	at sbt.internal.LibraryManagement$.resolve$1(LibraryManagement.scala:53)
[error] 	at sbt.internal.LibraryManagement$.$anonfun$cachedUpdate$12(LibraryManagement.scala:103)
[error] 	at sbt.util.Tracked$.$anonfun$lastOutput$1(Tracked.scala:73)
[error] 	at sbt.internal.LibraryManagement$.$anonfun$cachedUpdate$20(LibraryManagement.scala:116)
[error] 	at scala.util.control.Exception$Catch.apply(Exception.scala:228)
[error] 	at sbt.internal.LibraryManagement$.$anonfun$cachedUpdate$11(LibraryManagement.scala:116)
[error] 	at sbt.internal.LibraryManagement$.$anonfun$cachedUpdate$11$adapted(LibraryManagement.scala:97)
[error] 	at sbt.util.Tracked$.$anonfun$inputChangedW$1(Tracked.scala:219)
[error] 	at sbt.internal.LibraryManagement$.cachedUpdate(LibraryManagement.scala:130)
[error] 	at sbt.Classpaths$.$anonfun$updateTask0$5(Defaults.scala:3525)
[error] 	at scala.Function1.$anonfun$compose$1(Function1.scala:49)
[error] 	at sbt.internal.util.$tilde$greater.$anonfun$$u2219$1(TypeFunctions.scala:62)
[error] 	at sbt.std.Transform$$anon$4.work(Transform.scala:68)
[error] 	at sbt.Execute.$anonfun$submit$2(Execute.scala:282)
[error] 	at sbt.internal.util.ErrorHandling$.wideConvert(ErrorHandling.scala:23)
[error] 	at sbt.Execute.work(Execute.scala:291)
[error] 	at sbt.Execute.$anonfun$submit$1(Execute.scala:282)
[error] 	at sbt.ConcurrentRestrictions$$anon$4.$anonfun$submitValid$1(ConcurrentRestrictions.scala:265)
[error] 	at sbt.CompletionService$$anon$2.call(CompletionService.scala:64)
[error] 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
[error] 	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:515)
[error] 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
[error] 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
[error] 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
[error] 	at java.base/java.lang.Thread.run(Thread.java:834)
[error] (update) sbt.librarymanagement.ResolveException: Error downloading com.simplytyped:sbt-antlr4;sbtVersion=1.0;scalaVersion=2.12:0.7.11
[error]   Not found
[error]   Not found
[error]   not found: https://repo1.maven.org/maven2/com/simplytyped/sbt-antlr4_2.12_1.0/0.7.11/sbt-antlr4-0.7.11.pom
[error]   not found: /root/.ivy2/localcom.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[error]   not found: https://repo.scala-sbt.org/scalasbt/sbt-plugin-releases/com.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[error]   not found: https://repo.typesafe.com/typesafe/ivy-releases/com.simplytyped/sbt-antlr4/scala_2.12/sbt_1.0/0.7.11/ivys/ivy.xml
[warn] Project loading failed: (r)etry, (q)uit, (l)ast, or (i)gnore? (default: r)

```

However the MoPE-Server seems to run properly...