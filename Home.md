# DNS Performance testing with DNSBlast

## Authoritative DNS performance 

Authoritative DNS performance testing usually shows the maximum performance that a DNS server can output. 

To test authoritative DNS performance, the domain names queried must match the records that exist in the authoritative zones on the server. 

> Note: At the time of writing this, only A record queries are supported by the tool. 

The first step of the test is creating an input file with the domain names to query. The file should have domain names or QNAMEs that the server can answer authoritatively. Each line should have one FQDN(fully qualified domain names). 

The query file would look like the below. 

```
a.test.com
b.example.com
c.foo.org
d.test.edu
```

Use the "-f" flag of the tool to point to the file with the FQDNs. 

Below is an example. 

In my example, I am using BIND as a nameserver. 
My BIND configuration file (named.conf) would have the below zone definition. 

```
zone "test.com" {
    type master;
    file "/etc/bind/test.com.db";
};
```

The zone file "/etc/bind/test.com.db" would look as below. 

```
$TTL 86400;
$ORIGIN test.com.
@       1D      IN      SOA ns1.        sandeep.renjith.gmail.com.      (
                1;
                3H;
                15;
                1w;
                3h;
                )

        IN NS ns1.      ;
ns1.    IN A 192.168.130.9;
a IN A 1.1.1.1
b IN A 2.2.2.2
c IN A 3.3.3.3
d IN A 4.4.4.4
e IN A 5.5.5.5
```

With this info the input file would look as below. I named the file "test.txt"

```
a.test.com
b.test.com
c.test.com
d.test.com
e.test.com
```

Finally we test the performance with DNSBlast.

```
$ ./dnsblast -s 192.168.130.9 -f ~/test.txt -l 10 -r 50000 -q 100

EXECUTING TEST
+-----------------------------------------------------------+
2020/03/17 22:37:38 QPS/Thread:  7000  Latency:  6.832853ms
2020/03/17 22:37:39 QPS/Thread:  6500  Latency:  15.432915ms
2020/03/17 22:37:40 QPS/Thread:  6000  Latency:  24.932632ms
2020/03/17 22:37:41 QPS/Thread:  6400  Latency:  30.700442ms
2020/03/17 22:37:42 QPS/Thread:  12600  Latency:  19.908129ms
2020/03/17 22:37:43 QPS/Thread:  12500  Latency:  24.453131ms
2020/03/17 22:37:44 QPS/Thread:  12200  Latency:  29.518858ms
2020/03/17 22:37:45 QPS/Thread:  12400  Latency:  33.476925ms
2020/03/17 22:37:46 QPS/Thread:  12300  Latency:  38.154368ms
2020/03/17 22:37:47 QPS/Thread:  12100  Latency:  43.345018ms
+-----------------------------------------------------------+

  REPORT
+---------------------+------------------------+
| Target Server       | udp://192.168.130.9:53 |
| Test                | Queries from file      |
| Send Rate           | 50000 Queries/Sec      |
| Threads             | 2                      |
| Duration of test    | 10 Sec                 |
| Protocol            | UDP                    |
| Average Queries/Sec | 20000                  |
| Average Latency     | 26.675527ms            |
+---------------------+------------------------+
```
> Note: This is a tiny Ubuntu VM running on Virtualbox. In real scenarios, the concurrent queries (-q) and rate (-r) should be tweaked to reflect approximate server capability

## Recursive DNS performance 

To test recursive DNS performance, three components are required. 

* Client running DNSBlast
* DNS server
* Fake DNS responder

Here are a couple of ideas for creating a fake DNS responder

* [BIND](https://github.com/sandeeprenjith/dnsblast/tree/master/fake-responders/Bind)
* [CoreDNS(DNS over TLS)](https://github.com/sandeeprenjith/dnsblast/tree/master/fake-responders/Coredns)

The fake DNS responder should be added as a forwarder on the DNS server being tested with a "forward-only" configuration. 
Below is a depiction of the setup. 

```

        +---------------+                           +---------------+
        |               |                           |               |
        |  Client       +-------------------------->+   Device      +
        |  (DNSBlast)   +<--------------------------+    under Test |
        |               |                           | (DNS Server)  |
        +---------------+                           +-----+---+-----+
                                                          |   ^
                                                          |   |
                                                          |   |
                                                          v   |
                                                    +-----+---+------+
                                                    | Fake DNS       |
                                                    |     Responder  |
                                                    |                |
                                                    +----------------+

```

The other thing to consider in a recursive test is the cache hit ratio. 
Cache hit ratio refers to the ratio of queries being answered from cache to the queries being answered via recursive lookup. 

>Note: 0% CHR would give the worst performance, 100% CHR would give the best performance. 
> The real world scenario is usually 95% - 97%

Only 0% CHR and 100% CHR are currently implemented in DNSBlast. 0% CHR is the default. 
To use 100% CHR use the "-c" flag with a value of 100. 

> Note: When using 100% CHR, the recursive cache is first filled with domain names via queries. These domain names are then queried to test the performance. The obvious caveat here is, if the server forwards to another server which gives 0TTL responses, these entries would not get in the cache and you would not get optimum performance.

Below is a sample. 

```
$ ./dnsblast -s 192.168.130.9 -c 100 -l 10 -r 50000 -q 100
Putting entries in cache; hoping no 0 ttl responses
25000 / 25000 [-------------------------------------------------------------------------------------------------------------------------------------------] 100.00% 1100 p/s

EXECUTING TEST
+-----------------------------------------------------------+
2020/03/17 22:54:11 QPS/Thread:  6300  Latency:  7.524151ms
2020/03/17 22:54:12 QPS/Thread:  6300  Latency:  15.376776ms
2020/03/17 22:54:13 QPS/Thread:  18400  Latency:  8.008384ms
2020/03/17 22:54:14 QPS/Thread:  12000  Latency:  16.650758ms
2020/03/17 22:54:15 QPS/Thread:  12000  Latency:  20.435642ms
2020/03/17 22:54:16 QPS/Thread:  5900  Latency:  50.670314ms
2020/03/17 22:54:17 QPS/Thread:  17900  Latency:  19.744376ms
2020/03/17 22:54:18 QPS/Thread:  5800  Latency:  69.115784ms
2020/03/17 22:54:19 QPS/Thread:  17500  Latency:  25.57571ms
2020/03/17 22:54:20 QPS/Thread:  11400  Latency:  44.270671ms
2020/03/17 22:54:21 QPS/Thread:  16800  Latency:  33.015866ms
2020/03/17 22:54:22 QPS/Thread:  11200  Latency:  54.059175ms
2020/03/17 22:54:23 QPS/Thread:  10900  Latency:  60.447635ms
+-----------------------------------------------------------+

  REPORT
+---------------------+------------------------+
| Target Server       | udp://192.168.130.9:53 |
| Test                | Cached Responses       |
| Send Rate           | 50000 Queries/Sec      |
| Threads             | 2                      |
| Duration of test    | 10 Sec                 |
| Protocol            | UDP                    |
| Average Queries/Sec | 19900                  |
| Average Latency     | 28.780419ms            |
+---------------------+------------------------+
```

> Note: Using "-c 100" along with an input file is not properly implemented now. If using an input file, dont use the "-c" flag. Around 99% percent of the responses would be from cache in this case ( could vary depending on the input file size and test duration ). 


## DNS over TLS

To use DNS over TLS use the flag "-proto" with the value "tls".

The main thing to consider when testing DNS over TLS is the certificate to trust the server. 
DNS blast can be used with certificate validation enabled or disabled. By default validation is enabled. 

To disable validation use the "-noverify" flag. 
.
If you choose to enable certificate validation, the appropriate certificate should be added in the client system's certificate store. On Ubuntu, this is "/etc/ssl/certs". 

> Note: The certificate could be the server's self signed cert or the chain/intermediate/root certs of the CA which signed the server's cert. 

Below is an example with validation disabled. 

```
$ ./dnsblast -s 192.168.130.9 -r 1000 -q 5 -l 10 -proto tls -noverify

EXECUTING TEST
+-----------------------------------------------------------+
2020/03/17 23:04:12 QPS/Thread:  60  Latency:  50.851416ms
2020/03/17 23:04:13 QPS/Thread:  125  Latency:  47.947592ms
2020/03/17 23:04:14 QPS/Thread:  65  Latency:  135.650515ms
2020/03/17 23:04:15 QPS/Thread:  65  Latency:  183.080666ms
2020/03/17 23:04:16 QPS/Thread:  260  Latency:  59.845601ms
2020/03/17 23:04:17 QPS/Thread:  70  Latency:  263.263ms
2020/03/17 23:04:18 QPS/Thread:  190  Latency:  110.816497ms
2020/03/17 23:04:19 QPS/Thread:  70  Latency:  340.689239ms
2020/03/17 23:04:20 QPS/Thread:  205  Latency:  135.080422ms
2020/03/17 23:04:21 QPS/Thread:  150  Latency:  203.129887ms
2020/03/17 23:04:22 QPS/Thread:  150  Latency:  226.546754ms
2020/03/17 23:04:23 QPS/Thread:  65  Latency:  557.589303ms
2020/03/17 23:04:24 QPS/Thread:  80  Latency:  488.157827ms
+-----------------------------------------------------------+

  REPORT
+---------------------+-------------------------+
| Target Server       | tls://192.168.130.9:853 |
| Test                | Uncached Responses      |
| Send Rate           | 1000 Queries/Sec        |
| Threads             | 2                       |
| Duration of test    | 10 Sec                  |
| Protocol            | TCP-TLS                 |
| Average Queries/Sec | 221                     |
| Average Latency     | 170.219066ms            |
+---------------------+-------------------------+

```

## IPv6 

Just use the flag "-s" with the IPv6 address of the server as the argument. 

```
$ ./dnsblast -s dead:face::2 -r 500 -q 2 -proto tls -noverify  -l 10

EXECUTING TEST
+-----------------------------------------------------------+
2020/03/17 23:26:15 QPS/Thread:  36  Latency:  32.141583ms
2020/03/17 23:26:16 QPS/Thread:  32  Latency:  70.730121ms
2020/03/17 23:26:17 QPS/Thread:  114  Latency:  33.450903ms
2020/03/17 23:26:18 QPS/Thread:  88  Latency:  57.15537ms
2020/03/17 23:26:19 QPS/Thread:  88  Latency:  73.337146ms
2020/03/17 23:26:20 QPS/Thread:  42  Latency:  182.624116ms
2020/03/17 23:26:21 QPS/Thread:  34  Latency:  258.311857ms
2020/03/17 23:26:22 QPS/Thread:  34  Latency:  292.833628ms
2020/03/17 23:26:23 QPS/Thread:  36  Latency:  309.374108ms
2020/03/17 23:26:24 QPS/Thread:  236  Latency:  54.491316ms
2020/03/17 23:26:25 QPS/Thread:  88  Latency:  158.465191ms
2020/03/17 23:26:26 QPS/Thread:  46  Latency:  328.005638ms
2020/03/17 23:26:27 QPS/Thread:  44  Latency:  370.920222ms
+-----------------------------------------------------------+

  REPORT
+---------------------+------------------------+
| Target Server       | tls://dead:face::2:853 |
| Test                | Uncached Responses     |
| Send Rate           | 500 Queries/Sec        |
| Threads             | 2                      |
| Duration of test    | 10 Sec                 |
| Protocol            | TCP-TLS                |
| Average Queries/Sec | 196                    |
| Average Latency     | 53.629597ms            |
+---------------------+------------------------+
```
