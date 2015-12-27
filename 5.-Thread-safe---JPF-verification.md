It's quite difficult to prove that some code is thread-safe. When some code is thread-save it means that there no combination of calls that could destabilise code or cause data inconsistency. One of tools taht could help with this task is [JPF](http://babelfish.arc.nasa.gov/trac/jpf). JPF was used in a following way. Simple test create two separate threads. This threads share tested tree instance and in cycle insert into tree some values. JPF find all possible thread state combinations and verify that try stable consistent. Following JPF reports show quickly growing of checked stated with growing number of inserted numbers in each threads.

## Each thread insert 5 values

JPF report:
```Text
====================================================== results
no errors detected

====================================================== statistics
elapsed time:       00:00:41
states:             new=43218, visited=54912, backtracked=98130, end=301
search:             maxDepth=58, constraints hit=0
choice generators:  thread=43216 (signal=0, lock=8593, shared ref=22053), data=0
heap:               new=479694, released=401508, max live=885, gc-cycles=98130
instructions:       86155175
max memory:         356MB
loaded code:        classes=120, methods=1737

====================================================== search finished: 6/13/15 7:29 PM
```

## Each thread insert 6 values

JPF report:
```Text
====================================================== results
no errors detected

====================================================== statistics
elapsed time:       00:06:24
states:             new=450621, visited=557856, backtracked=1008477, end=2718
search:             maxDepth=78, constraints hit=0
choice generators:  thread=450619 (signal=0, lock=92905, shared ref=247533), data=0
heap:               new=4934395, released=4255807, max live=931, gc-cycles=1008477
instructions:       910377333
max memory:         357MB
loaded code:        classes=120, methods=1737

====================================================== search finished: 6/13/15 7:36 PM
```

## Each thread insert 7 values

JPF report:
```Text
====================================================== results
no errors detected

====================================================== statistics
elapsed time:       02:11:07
states:             new=9139484, visited=10995691, backtracked=20135175, end=63353
search:             maxDepth=104, constraints hit=0
choice generators:  thread=9139482 (signal=0, lock=1865703, shared ref=4905051), data=0
heap:               new=102090128, released=90066764, max live=967, gc-cycles=20135175
instructions:       18738053885
max memory:         356MB
loaded code:        classes=120, methods=1737

====================================================== search finished: 6/13/15 9:55 PM
```

At this point test used more than 2 hours to execute. Time required by test to execute quickly grow with number of inserted numbers. Because of that next values are not tested.