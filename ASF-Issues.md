| Time | Speed | SQL | Scale |
|------|-------|-----|-------|
| 2Q 2017 | [complex type VectorExtractRow / VectorAssignRow](https://issues.apache.org/jira/browse/HIVE-16209), [complex type fast serde](https://issues.apache.org/jira/browse/HIVE-16207) | [storage-api version](https://issues.apache.org/jira/browse/HIVE-16396) | |
| 1Q 2017 | [ARRAY[index]](https://issues.apache.org/jira/browse/HIVE-16198), [IN()](https://issues.apache.org/jira/browse/HIVE-16135), **[strtod()](https://issues.apache.org/jira/browse/HIVE-15743)**, [byte[] comparison](https://issues.apache.org/jira/browse/HIVE-15741), [LIKE()](https://issues.apache.org/jira/browse/HIVE-14573), [TRUNCATE()](https://issues.apache.org/jira/browse/HIVE-14450), **[LLAP ACID](https://issues.apache.org/jira/browse/HIVE-12631)**, [ArrayDeque](https://issues.apache.org/jira/browse/HIVE-1626), [SPLIT()](https://issues.apache.org/jira/browse/HIVE-664)| [CHAR_LENGTH()](https://issues.apache.org/jira/browse/HIVE-15979), [ARRAY_AGG()](https://issues.apache.org/jira/browse/HIVE-15977), [MOD()](https://issues.apache.org/jira/browse/HIVE-15975), [CAST(AS BOOLEAN)](https://issues.apache.org/jira/browse/HIVE-15939), [SerDe encoding](https://issues.apache.org/jira/browse/HIVE-15826), [JSON license](https://issues.apache.org/jira/browse/HIVE-15223), [JSON license](https://issues.apache.org/jira/browse/HIVE-15222)| [limit reduce](https://issues.apache.org/jira/browse/HIVE-15789)|
| Older | [categorize benchmarks](https://issues.apache.org/jira/browse/HIVE-12358), [int comparisons](https://issues.apache.org/jira/browse/HIVE-11533), [logical operators](https://issues.apache.org/jira/browse/HIVE-11521), [IF()](https://issues.apache.org/jira/browse/HIVE-10238), **[DATE type](https://issues.apache.org/jira/browse/HIVE-5761)**, **[YEAR/MONTH/DAY()](https://issues.apache.org/jira/browse/HIVE-5581)**, [RLIKE/REGEXP() tests](https://issues.apache.org/jira/browse/HIVE-4945), **[RLIKE/REGEXP()](https://issues.apache.org/jira/browse/HIVE-4642)**, **[LIKE()](https://issues.apache.org/jira/browse/HIVE-4548)** | [SUBSTR(col, 1, 0)](https://issues.apache.org/jira/browse/HIVE-5490), [HiveHistoryUtil thread safety](https://issues.apache.org/jira/browse/HIVE-5071), [test fail](https://issues.apache.org/jira/browse/HIVE-4280), [alter view rename NPEs](https://issues.apache.org/jira/browse/HIVE-3846) | |

# 2Q 2017

# 1Q 2017
## Speed
### Assigned
 1. [[HIVE-16209] Vectorization: Add support for complex types to VectorExtractRow and VectorAssignRow](https://issues.apache.org/jira/browse/HIVE-16209)
 1. [[HIVE-16207] Add support for Complex Types in Fast SerDe](https://issues.apache.org/jira/browse/HIVE-16207)
 1. [[HIVE-15824] Loop optimization for SIMD in double comparisons](https://issues.apache.org/jira/browse/HIVE-15824)
 1. [[HIVE-15816] Loop optimization for SIMD in IfExprDouble\*Double\*](https://issues.apache.org/jira/browse/HIVE-15816)
 1. [[HIVE-15768] Vectorized JSON UDF](https://issues.apache.org/jira/browse/HIVE-15768)
 1. **[[HIVE-15468] Enhance the vectorized execution engine to support complex types](https://issues.apache.org/jira/browse/HIVE-15468)**
 1. [[HIVE-13306] Better Decimal vectorization](https://issues.apache.org/jira/browse/HIVE-13306)
 1. [[HIVE-12350] Boolean bitwise operation optimization for SIMD](https://issues.apache.org/jira/browse/HIVE-12350)

### Patch
 1. [[HIVE-16198] Vectorize GenericUDFIndex for ARRAY](https://issues.apache.org/jira/browse/HIVE-16198)
 1. **[[HIVE-15741] Faster unsafe byte array comparisons](https://issues.apache.org/jira/browse/HIVE-15741)**
 1. [[HIVE-14450] Vectorization: StringExpr::truncate() can assume 1 byte per-char minimum](https://issues.apache.org/jira/browse/HIVE-14450)
 1. **[[HIVE-12631] LLAP: support ORC ACID tables](https://issues.apache.org/jira/browse/HIVE-12631)**
 1. [[HIVE-11529] Loop optimization for SIMD in IfExprLong\*Long\*](https://issues.apache.org/jira/browse/HIVE-11529)
 1. [[HIVE-1626] stop using java.util.Stack](https://issues.apache.org/jira/browse/HIVE-1626)

### Resolved
 1. [[HIVE-16135] unhandled constant type for scalar argument](https://issues.apache.org/jira/browse/HIVE-16135)
 1. **[[HIVE-15743] vectorized text parsing: speed up double parse](https://issues.apache.org/jira/browse/HIVE-15743)**
 1. **[[HIVE-14573] Vectorization: Implement StringExpr::find()](https://issues.apache.org/jira/browse/HIVE-14573)**
 1. [[HIVE-664] optimize UDF split](https://issues.apache.org/jira/browse/HIVE-664)

## SQL
### Assigned
 1. [[HIVE-15977] Support standard ARRAY_AGG](https://issues.apache.org/jira/browse/HIVE-15977)

### Patch
 1. [[HIVE-15826] Add 'serialization.encoding' To All SerDes](https://issues.apache.org/jira/browse/HIVE-15826)
 1. [[HIVE-15223] replace org.json usage in EximUtil with some alternative](https://issues.apache.org/jira/browse/HIVE-15223)
 1. [[HIVE-15222] replace org.json usage in ExplainTask/TezTask related classes with some alternative](https://issues.apache.org/jira/browse/HIVE-15222)
 1. [[HIVE-13554] [Umbrella] SQL:2011 compliance](https://issues.apache.org/jira/browse/HIVE-13554)
     1. [[HIVE-15939] Make cast expressions comply more to sql2011](https://issues.apache.org/jira/browse/HIVE-15939)

### Resolved
 1. [[HIVE-13554] [Umbrella] SQL:2011 compliance](https://issues.apache.org/jira/browse/HIVE-13554)
     1. [[HIVE-15979] Support character_length and octet_length](https://issues.apache.org/jira/browse/HIVE-15979)
     1. [[HIVE-15975] Support the MOD function](https://issues.apache.org/jira/browse/HIVE-15975)

## Scale
### Patch
 1. [[HIVE-15789] Vectorization: limit reduce vectorization to 32Mb chunks](https://issues.apache.org/jira/browse/HIVE-15789)

# Older
## Speed
 1. [[HIVE-10179] Optimization for SIMD instructions in Hive](https://issues.apache.org/jira/browse/HIVE-10179)
     1. [[HIVE-12358] Categorize vectorization benchmarks into arithmetic, comparison, logic](https://issues.apache.org/jira/browse/HIVE-12358)
     1. [[HIVE-12348] Byte array comparison optimization for SIMD](https://issues.apache.org/jira/browse/HIVE-12348)
     1. [[HIVE-11533] Loop optimization for SIMD in integer comparisons](https://issues.apache.org/jira/browse/HIVE-11533)
     1. [[HIVE-11521] Loop optimization for SIMD in logical operators](https://issues.apache.org/jira/browse/HIVE-11521)
     1. [[HIVE-10238] Loop optimization for SIMD in IfExprColumnColumn.txt](https://issues.apache.org/jira/browse/HIVE-10238)
 1. [[HIVE-4160] Vectorized Query Execution in Hive](https://issues.apache.org/jira/browse/HIVE-4160)
     1. [[HIVE-5761] Implement vectorized support for the DATE data type](https://issues.apache.org/jira/browse/HIVE-5761)
     1. [[HIVE-5581] Implement vectorized year/month/day... etc. for string arguments](https://issues.apache.org/jira/browse/HIVE-5581)
     1. [[HIVE-4945] Make RLIKE/REGEXP run end-to-end by updating VectorizationContext](https://issues.apache.org/jira/browse/HIVE-4945)
     1. [[HIVE-4642] Implement vectorized RLIKE and REGEXP filter expressions](https://issues.apache.org/jira/browse/HIVE-4642)
     1. [[HIVE-4548] Speed up vectorized LIKE filter for special cases abc%, %abc and %abc%](https://issues.apache.org/jira/browse/HIVE-4548)

## SQL
 1. [[HIVE-5490] SUBSTR(col, 1, 0) returns wrong result in vectorized mode](https://issues.apache.org/jira/browse/HIVE-5490)
 1. [[HIVE-5071] Address thread safety issues with HiveHistoryUtil](https://issues.apache.org/jira/browse/HIVE-5071)
 1. [[HIVE-4280] TestRetryingHMSHandler is failing on trunk.](https://issues.apache.org/jira/browse/HIVE-4280)
 1. [[HIVE-3846] alter view rename NPEs with authorization on.](https://issues.apache.org/jira/browse/HIVE-3846)

## Scale