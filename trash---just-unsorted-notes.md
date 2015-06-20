#Failed JPF test

Test is done
``` text
====================================================== error #1
gov.nasa.jpf.jvm.NoUncaughtExceptionsProperty
java.lang.AssertionError: assertTrue failed
	at gov.nasa.jpf.jvm.Verify.assertTrue(gov.nasa.jpf.jvm.JPF_gov_nasa_jpf_jvm_Verify)
	at com.coroptis.TreeTest.test4(TreeTest.java:30)
	at com.coroptis.TreeTest.main(TreeTest.java:18)


====================================================== snapshot #1
thread java.lang.Thread:{id:0,name:main,status:RUNNING,priority:5,lockCount:0,suspendCount:0}
  call stack:
	at gov.nasa.jpf.jvm.Verify.assertTrue(Verify.java)
	at com.coroptis.TreeTest.test4(TreeTest.java:30)
	at com.coroptis.TreeTest.main(TreeTest.java:18)


====================================================== results
error #1: gov.nasa.jpf.jvm.NoUncaughtExceptionsProperty "java.lang.AssertionError: assertTrue failed  at go..."

====================================================== statistics
elapsed time:       00:00:02
states:             new=461, visited=200, backtracked=638, end=26
search:             maxDepth=27, constraints hit=0
choice generators:  thread=458 (signal=0, lock=87, shared ref=79), data=0
heap:               new=8637, released=9481, max live=889, gc-cycles=660
instructions:       1497208
max memory:         123MB
loaded code:        classes=129, methods=1869

====================================================== search finished: 6/20/15 1:49 PM
```