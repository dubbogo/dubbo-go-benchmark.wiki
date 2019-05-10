# 测试结果

## 环境

* OS: Windows10
* GOLANG: 1.12.4 windows/amd64
* RAM: 16G
* CPU: Intel® Core™ i5-6500 CPU @ 3.20GHz 3.19GHz
* go-for-apache-dubbo commit: a8ac241df4fa9b48d7fb6ad44f4783a9691718cf

## jsonrpc协议

* 设置
  * log: warm
  * request_timeout : "5s"
  * connect_timeout : "5s"

||||
| --- | --- | --- |
|concurrency: 10|总耗时|33.000300 ms|
|total: 100|
|2019/05/10 14:40:31 sent     requests    : 100|
|2019/05/10 14:40:31 received requests    : 100|
|2019/05/10 14:40:31 received requests_OK : 100|
|2019/05/10 14:40:31 throughput  (TPS)    : 3030|
|2019/05/10 14:40:31 mean: 3150162 ns, median: 3001000 ns, max: 5000800 ns, min: 1002500 ns, p99.9: 5000800 ns|
|2019/05/10 14:40:31 mean: 3 ms, median: 3 ms, max: 5 ms, min: 1 ms, p99: 5 ms|
||||

||||
| --- | --- | --- |
|concurrency: 10|总耗时|5330.040900 ms|
|total: 1000|
|2019/05/10 14:42:33 sent     requests    : 1000|
|2019/05/10 14:42:33 received requests    : 1000|
|2019/05/10 14:42:33 received requests_OK : 998|
|2019/05/10 14:42:33 throughput  (TPS)    : 187|
|2019/05/10 14:42:33 mean: 8128816 ns, median: 2998200 ns, max: 5037076300 ns, min: 0 ns, p99.9: 2579039000 ns|
|2019/05/10 14:42:33 mean: 8 ms, median: 2 ms, max: 5037 ms, min: 0 ms, p99: 2579 ms|
||||

||||
| --- | --- | --- |
|concurrency: 100|总耗时|298.998800 ms|
|total: 1000|
|2019/05/10 14:44:23 sent     requests    : 1000|
|2019/05/10 14:44:23 received requests    : 1000|
|2019/05/10 14:44:23 received requests_OK : 998|
|2019/05/10 14:44:23 throughput  (TPS)    : 3344|
|2019/05/10 14:44:23 mean: 27195271 ns, median: 26000050 ns, max: 136998600 ns, min: 1000400 ns, p99.9: 133498200 ns|
|2019/05/10 14:44:23 mean: 27 ms, median: 26 ms, max: 136 ms, min: 1 ms, p99: 133 ms|
||||

||||
| --- | --- | --- |
|concurrency: 100|总耗时|8130.535700 ms|
|total: 1000|
|2019/05/10 14:45:49 sent     requests    : 10000|
|2019/05/10 14:45:49 received requests    : 10000|
|2019/05/10 14:45:49 received requests_OK : 9997|
|2019/05/10 14:45:49 throughput  (TPS)    : 1229|
|2019/05/10 14:45:49 mean: 274486131 ns, median: 188005700 ns, max: 5025559900 ns, min: 994200 ns, p99.9: 1831003200 ns|
|2019/05/10 14:45:49 mean: 274 ms, median: 188 ms, max: 5025 ms, min: 0 ms, p99: 1831 ms|
||||

* 失败请求发生的错误
    * 客户端 wsarecv: An existing connection was forcibly closed by the remote host.
    * 客户端 i/o timeout
    * 服务端有EOF错误，发生于http.ReadRequest