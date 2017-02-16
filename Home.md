Hive issues

**Watching**
* [[HIVE-13471] TinyLFU cache](https://issues.apache.org/jira/browse/HIVE-13471)
* [[HIVE-10203] Move fragment execution onto a thread pool](https://issues.apache.org/jira/browse/HIVE-10203)
* [[HIVE-9987] LLAP: Add rack based scheduling of work](https://issues.apache.org/jira/browse/HIVE-9987)

**Assigned (5)**
* Improvement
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
 * **[[HIVE-10179] Optimization for SIMD instructions in Hive](https://issues.apache.org/jira/browse/HIVE-10179)**
     * [[HIVE-12358] Categorize vectorization benchmarks into arithmetic, comparison, logic](https://issues.apache.org/jira/browse/HIVE-12358)
     * [[HIVE-12348] Byte array comparison optimization for SIMD](https://issues.apache.org/jira/browse/HIVE-12348)
     * [[HIVE-11533] Loop optimization for SIMD in integer comparisons](https://issues.apache.org/jira/browse/HIVE-11533)
     * [[HIVE-11521] Loop optimization for SIMD in logical operators](https://issues.apache.org/jira/browse/HIVE-11521)
     * [[HIVE-10238] Loop optimization for SIMD in IfExprColumnColumn.txt](https://issues.apache.org/jira/browse/HIVE-10238)
 * **[[HIVE-4160] Vectorized Query Execution in Hive](https://issues.apache.org/jira/browse/HIVE-4160)**
     * [[HIVE-5761] Implement vectorized support for the DATE data type](https://issues.apache.org/jira/browse/HIVE-5761)
     * [[HIVE-5581] Implement vectorized year/month/day... etc. for string arguments](https://issues.apache.org/jira/browse/HIVE-5581)
     * [[HIVE-4945] Make RLIKE/REGEXP run end-to-end by updating VectorizationContext](https://issues.apache.org/jira/browse/HIVE-4945)
     * [[HIVE-4642] Implement vectorized RLIKE and REGEXP filter expressions](https://issues.apache.org/jira/browse/HIVE-4642)
     * [[HIVE-4548] Speed up vectorized LIKE filter for special cases abc%, %abc and %abc%](https://issues.apache.org/jira/browse/HIVE-4548)
 * [[HIVE-664] optimize UDF split](https://issues.apache.org/jira/browse/HIVE-664)
* Bug
 * [[HIVE-5490] SUBSTR(col, 1, 0) returns wrong result in vectorized mode](https://issues.apache.org/jira/browse/HIVE-5490)
 * [[HIVE-5071] Address thread safety issues with HiveHistoryUtil](https://issues.apache.org/jira/browse/HIVE-5071)
 * [[HIVE-4280] TestRetryingHMSHandler is failing on trunk.](https://issues.apache.org/jira/browse/HIVE-4280)
 * [[HIVE-3846] alter view rename NPEs with authorization on.](https://issues.apache.org/jira/browse/HIVE-3846)