Hive issues

**Watching**
* [[HIVE-15987] Replace ColumnVector.isNull boolean[] impl. with BitSet](https://issues.apache.org/jira/browse/HIVE-15987)
* [[HIVE-13471] TinyLFU cache](https://issues.apache.org/jira/browse/HIVE-13471)
* [[HIVE-10203] Move fragment execution onto a thread pool](https://issues.apache.org/jira/browse/HIVE-10203)
* [[HIVE-9987] LLAP: Add rack based scheduling of work](https://issues.apache.org/jira/browse/HIVE-9987)
* [[HIVE-6949] VectorHashKeyWrapper hashCode() should use Murmur hash](https://issues.apache.org/jira/browse/HIVE-6949)
* [[HIVE-1721] use bloom filters to improve the performance of joins](https://issues.apache.org/jira/browse/HIVE-1721)
* [[HIVE-535] Memory-efficient hash-based Aggregation](https://issues.apache.org/jira/browse/HIVE-535)

**Assigned (6)**
* Improvement
 * [[HIVE-15988] LLAP: cache ORC ACID deltas](https://issues.apache.org/jira/browse/HIVE-15988)
 * [[HIVE-15824] Loop optimization for SIMD in double comparisons](https://issues.apache.org/jira/browse/HIVE-15824)
 * [[HIVE-15816] Loop optimization for SIMD in IfExprDouble\*Double\*](https://issues.apache.org/jira/browse/HIVE-15816)
 * [[HIVE-15768] Vectorized JSON UDF](https://issues.apache.org/jira/browse/HIVE-15768)
 * [[HIVE-13306] Better Decimal vectorization](https://issues.apache.org/jira/browse/HIVE-13306)
 * [[HIVE-12350] Boolean bitwise operation optimization for SIMD](https://issues.apache.org/jira/browse/HIVE-12350)

**Patch available (8)**
* Improvement
 * [[HIVE-15789] Vectorization: limit reduce vectorization to 32Mb chunks](https://issues.apache.org/jira/browse/HIVE-15789)
 * [[HIVE-15743] vectorized text parsing: speed up double parse](https://issues.apache.org/jira/browse/HIVE-15743)
 * [[HIVE-15741] Faster unsafe byte array comparisons](https://issues.apache.org/jira/browse/HIVE-15741)
 * [[HIVE-14450] Vectorization: StringExpr::truncate() can assume 1 byte per-char minimum](https://issues.apache.org/jira/browse/HIVE-14450)
 * [[HIVE-12631] LLAP: support ORC ACID tables](https://issues.apache.org/jira/browse/HIVE-12631)
 * [[HIVE-11529] Loop optimization for SIMD in IfExprLong\*Long\*](https://issues.apache.org/jira/browse/HIVE-11529)
* Bug
 * [[HIVE-15223] replace org.json usage in EximUtil with some alternative](https://issues.apache.org/jira/browse/HIVE-15223)
 * [[HIVE-15222] replace org.json usage in ExplainTask/TezTask related classes with some alternative](https://issues.apache.org/jira/browse/HIVE-15222)

**Resolved (16)**
* Improvement
 * [[HIVE-14573] Vectorization: Implement StringExpr::find()](https://issues.apache.org/jira/browse/HIVE-14573)
 * [[HIVE-10179] Optimization for SIMD instructions in Hive](https://issues.apache.org/jira/browse/HIVE-10179)
     * [HIVE-12358](https://issues.apache.org/jira/browse/HIVE-12358), [HIVE-12348](https://issues.apache.org/jira/browse/HIVE-12348), [HIVE-11533](https://issues.apache.org/jira/browse/HIVE-11533), [HIVE-11521](https://issues.apache.org/jira/browse/HIVE-11521), [HIVE-10238](https://issues.apache.org/jira/browse/HIVE-10238)
 * [[HIVE-4160] Vectorized Query Execution in Hive](https://issues.apache.org/jira/browse/HIVE-4160)
     * [HIVE-5761](https://issues.apache.org/jira/browse/HIVE-5761), [HIVE-5581](https://issues.apache.org/jira/browse/HIVE-5581), [HIVE-4945](https://issues.apache.org/jira/browse/HIVE-4945), [HIVE-4642](https://issues.apache.org/jira/browse/HIVE-4642), [HIVE-4548](https://issues.apache.org/jira/browse/HIVE-4548)
 * [[HIVE-664] optimize UDF split](https://issues.apache.org/jira/browse/HIVE-664)
* Bug
 * [[HIVE-5490] SUBSTR(col, 1, 0) returns wrong result in vectorized mode](https://issues.apache.org/jira/browse/HIVE-5490)
 * [[HIVE-5071] Address thread safety issues with HiveHistoryUtil](https://issues.apache.org/jira/browse/HIVE-5071)
 * [[HIVE-4280] TestRetryingHMSHandler is failing on trunk.](https://issues.apache.org/jira/browse/HIVE-4280)
 * [[HIVE-3846] alter view rename NPEs with authorization on.](https://issues.apache.org/jira/browse/HIVE-3846)