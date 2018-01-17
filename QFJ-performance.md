
1. Max 4000 order per second via FIX, based on the test result of https://github.com/baoyingwang/OrderBook/wiki/Track-Performance-Tuning-for-v1.1
note: if PersistMessages=N, better performance can be got. 

2. The performance of FIX message marshal/unmarshal is also ok. Marshal(obj->string): 1.6us, unmarshal(string->obj):2.3us.
The source code is here https://github.com/baoyingwang/LibrariesEvaluation/tree/master/src/main/java/perf/qfj/QFJPerformance.java. It should be migrated to this project later.