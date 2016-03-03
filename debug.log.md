```
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building docker 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] --- exec-maven-plugin:1.4.0:java (default-cli) @ docker ---
DEBUG RequestAddCookies - CookieSpec selected: default
DEBUG RequestAuthCache - Auth cache not set in the context
DEBUG PoolingHttpClientConnectionManager - Connection request: [route: {s}->https://192.168.99.100:2376][total kept alive: 0; route allocated: 0 of 100; total allocated: 0 of 100]
DEBUG PoolingHttpClientConnectionManager - Connection leased: [id: 0][route: {s}->https://192.168.99.100:2376][total kept alive: 0; route allocated: 1 of 100; total allocated: 1 of 100]
DEBUG MainClientExec - Opening connection {s}->https://192.168.99.100:2376
DEBUG DefaultHttpClientConnectionOperator - Connecting to /192.168.99.100:2376
DEBUG SSLConnectionSocketFactory - Connecting socket to /192.168.99.100:2376 with timeout 5000
DEBUG SSLConnectionSocketFactory - Enabled protocols: [TLSv1, TLSv1.1, TLSv1.2]
DEBUG SSLConnectionSocketFactory - Enabled cipher suites:[TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_DSS_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_DSS_WITH_3DES_EDE_CBC_SHA, TLS_EMPTY_RENEGOTIATION_INFO_SCSV]
DEBUG SSLConnectionSocketFactory - Starting handshake
DEBUG SSLConnectionSocketFactory - Secure session established
DEBUG SSLConnectionSocketFactory -  negotiated protocol: TLSv1.2
DEBUG SSLConnectionSocketFactory -  negotiated cipher suite: TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
DEBUG SSLConnectionSocketFactory -  peer principal: O=ttorling.default
DEBUG SSLConnectionSocketFactory -  peer alternative names: [localhost, 192.168.99.100]
DEBUG SSLConnectionSocketFactory -  issuer principal: O=ttorling
DEBUG DefaultHttpClientConnectionOperator - Connection established 192.168.99.1:51760<->192.168.99.100:2376
DEBUG MainClientExec - Executing request GET /containers/json HTTP/1.1
DEBUG MainClientExec - Target auth state: UNCHALLENGED
DEBUG MainClientExec - Proxy auth state: UNCHALLENGED
DEBUG headers - http-outgoing-0 >> GET /containers/json HTTP/1.1
DEBUG headers - http-outgoing-0 >> Accept: application/json
DEBUG headers - http-outgoing-0 >> User-Agent: Jersey/2.19 (Apache HttpClient 4.5)
DEBUG headers - http-outgoing-0 >> Host: 192.168.99.100:2376
DEBUG headers - http-outgoing-0 >> Connection: Keep-Alive
DEBUG headers - http-outgoing-0 >> Accept-Encoding: gzip,deflate
DEBUG wire - http-outgoing-0 >> "GET /containers/json HTTP/1.1[\r][\n]"
DEBUG wire - http-outgoing-0 >> "Accept: application/json[\r][\n]"
DEBUG wire - http-outgoing-0 >> "User-Agent: Jersey/2.19 (Apache HttpClient 4.5)[\r][\n]"
DEBUG wire - http-outgoing-0 >> "Host: 192.168.99.100:2376[\r][\n]"
DEBUG wire - http-outgoing-0 >> "Connection: Keep-Alive[\r][\n]"
DEBUG wire - http-outgoing-0 >> "Accept-Encoding: gzip,deflate[\r][\n]"
DEBUG wire - http-outgoing-0 >> "[\r][\n]"
DEBUG wire - http-outgoing-0 << "HTTP/1.1 200 OK[\r][\n]"
DEBUG wire - http-outgoing-0 << "Content-Type: application/json[\r][\n]"
DEBUG wire - http-outgoing-0 << "Server: Docker/1.9.0 (linux)[\r][\n]"
DEBUG wire - http-outgoing-0 << "Date: Thu, 18 Feb 2016 05:36:25 GMT[\r][\n]"
DEBUG wire - http-outgoing-0 << "Content-Length: 1025[\r][\n]"
DEBUG wire - http-outgoing-0 << "[\r][\n]"
DEBUG wire - http-outgoing-0 << "[{"Id":"07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e","Names":["/crops-zephyr-0-7-2-src"],"Image":"crops/zephyr:0.7.2-src","ImageID":"0797274951bea25340d1dcccf6e8465edf2830509ae5f078428749e7fd958299","Command":"/bin/turff_launcher","Created":1455658643,"Ports":[],"Labels":{},"Status":"Up 31 hours","HostConfig":{"NetworkMode":"host"}},{"Id":"871607302d2b45622292d51804211316a1ada34d98c9182d1320722f0407994f","Names":["/codi-zephyr"],"Image":"crops/codi:0.1","ImageID":"927e57c0173a0aeb4129493edb326ba07b698a50fc96819babcda7a8663dd690","Command":"supervise /bin/codi","Created":1455658642,"Ports":[],"Labels":{},"Status":"Up 31 hours","HostConfig":{"NetworkMode":"host"}},{"Id":"28ba821e60b3fd786a299ca017dac976c9968bf4070d047f6220fad03cfdd85a","Names":["/boring_feynman"],"Image":"intel/bluesocks","ImageID":"b22977ac369b11285b01fa1ab4dad7d4c98a850f577061654652dbf6172f0199","Command":"intel-socks","Created":1454956499,"Ports":[],"Labels":{},"Status":"Up 33 hours","HostConfig":{"NetworkMode":"host"}}][\n]"
DEBUG headers - http-outgoing-0 << HTTP/1.1 200 OK
DEBUG headers - http-outgoing-0 << Content-Type: application/json
DEBUG headers - http-outgoing-0 << Server: Docker/1.9.0 (linux)
DEBUG headers - http-outgoing-0 << Date: Thu, 18 Feb 2016 05:36:25 GMT
DEBUG headers - http-outgoing-0 << Content-Length: 1025
DEBUG MainClientExec - Connection can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection [id: 0][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"] can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection released: [id: 0][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"][total kept alive: 1; route allocated: 1 of 100; total allocated: 1 of 100]
DEBUG RequestAddCookies - CookieSpec selected: default
DEBUG RequestAuthCache - Auth cache not set in the context
DEBUG PoolingHttpClientConnectionManager - Connection request: [route: {s}->https://192.168.99.100:2376][total kept alive: 1; route allocated: 1 of 100; total allocated: 1 of 100]
DEBUG PoolingHttpClientConnectionManager - Connection leased: [id: 1][route: {s}->https://192.168.99.100:2376][total kept alive: 1; route allocated: 2 of 100; total allocated: 2 of 100]
DEBUG MainClientExec - Opening connection {s}->https://192.168.99.100:2376
DEBUG DefaultHttpClientConnectionOperator - Connecting to /192.168.99.100:2376
DEBUG SSLConnectionSocketFactory - Connecting socket to /192.168.99.100:2376 with timeout 5000
DEBUG SSLConnectionSocketFactory - Enabled protocols: [TLSv1, TLSv1.1, TLSv1.2]
DEBUG SSLConnectionSocketFactory - Enabled cipher suites:[TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_DSS_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_DSS_WITH_3DES_EDE_CBC_SHA, TLS_EMPTY_RENEGOTIATION_INFO_SCSV]
DEBUG SSLConnectionSocketFactory - Starting handshake
DEBUG SSLConnectionSocketFactory - Secure session established
DEBUG SSLConnectionSocketFactory -  negotiated protocol: TLSv1.2
DEBUG SSLConnectionSocketFactory -  negotiated cipher suite: TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
DEBUG SSLConnectionSocketFactory -  peer principal: O=ttorling.default
DEBUG SSLConnectionSocketFactory -  peer alternative names: [localhost, 192.168.99.100]
DEBUG SSLConnectionSocketFactory -  issuer principal: O=ttorling
DEBUG DefaultHttpClientConnectionOperator - Connection established 192.168.99.1:51761<->192.168.99.100:2376
DEBUG MainClientExec - Executing request POST /containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/exec HTTP/1.1
DEBUG MainClientExec - Target auth state: UNCHALLENGED
DEBUG MainClientExec - Proxy auth state: UNCHALLENGED
DEBUG headers - http-outgoing-1 >> POST /containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/exec HTTP/1.1
DEBUG headers - http-outgoing-1 >> Accept: application/json
DEBUG headers - http-outgoing-1 >> Content-Type: application/json
DEBUG headers - http-outgoing-1 >> User-Agent: Jersey/2.19 (Apache HttpClient 4.5)
DEBUG headers - http-outgoing-1 >> Transfer-Encoding: chunked
DEBUG headers - http-outgoing-1 >> Host: 192.168.99.100:2376
DEBUG headers - http-outgoing-1 >> Connection: Keep-Alive
DEBUG headers - http-outgoing-1 >> Accept-Encoding: gzip,deflate
DEBUG wire - http-outgoing-1 >> "POST /containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/exec HTTP/1.1[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Accept: application/json[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Content-Type: application/json[\r][\n]"
DEBUG wire - http-outgoing-1 >> "User-Agent: Jersey/2.19 (Apache HttpClient 4.5)[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Transfer-Encoding: chunked[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Host: 192.168.99.100:2376[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Connection: Keep-Alive[\r][\n]"
DEBUG wire - http-outgoing-1 >> "Accept-Encoding: gzip,deflate[\r][\n]"
DEBUG wire - http-outgoing-1 >> "[\r][\n]"
DEBUG wire - http-outgoing-1 >> "91[\r][\n]"
DEBUG wire - http-outgoing-1 >> "{"AttachStdout":true,"AttachStderr":true,"Cmd":["/opt/zephyr-sdk/sysroots/i686-pokysdk-linux/usr/bin/arc-poky-elf/arc-poky-elf-gdb","--version"]}[\r][\n]"
DEBUG wire - http-outgoing-1 >> "0[\r][\n]"
DEBUG wire - http-outgoing-1 >> "[\r][\n]"
DEBUG wire - http-outgoing-1 << "HTTP/1.1 201 Created[\r][\n]"
DEBUG wire - http-outgoing-1 << "Content-Type: application/json[\r][\n]"
DEBUG wire - http-outgoing-1 << "Server: Docker/1.9.0 (linux)[\r][\n]"
DEBUG wire - http-outgoing-1 << "Date: Thu, 18 Feb 2016 05:36:25 GMT[\r][\n]"
DEBUG wire - http-outgoing-1 << "Content-Length: 74[\r][\n]"
DEBUG wire - http-outgoing-1 << "[\r][\n]"
DEBUG wire - http-outgoing-1 << "{"Id":"84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042"}[\n]"
DEBUG headers - http-outgoing-1 << HTTP/1.1 201 Created
DEBUG headers - http-outgoing-1 << Content-Type: application/json
DEBUG headers - http-outgoing-1 << Server: Docker/1.9.0 (linux)
DEBUG headers - http-outgoing-1 << Date: Thu, 18 Feb 2016 05:36:25 GMT
DEBUG headers - http-outgoing-1 << Content-Length: 74
DEBUG MainClientExec - Connection can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection [id: 1][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"] can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection released: [id: 1][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"][total kept alive: 2; route allocated: 2 of 100; total allocated: 2 of 100]
DEBUG RequestAddCookies - CookieSpec selected: default
DEBUG RequestAuthCache - Auth cache not set in the context
DEBUG PoolingHttpClientConnectionManager - Connection request: [route: {s}->https://192.168.99.100:2376][total kept alive: 2; route allocated: 2 of 100; total allocated: 2 of 100]
DEBUG PoolingHttpClientConnectionManager - Connection leased: [id: 2][route: {s}->https://192.168.99.100:2376][total kept alive: 2; route allocated: 3 of 100; total allocated: 3 of 100]
DEBUG MainClientExec - Opening connection {s}->https://192.168.99.100:2376
DEBUG DefaultHttpClientConnectionOperator - Connecting to /192.168.99.100:2376
DEBUG SSLConnectionSocketFactory - Connecting socket to /192.168.99.100:2376 with timeout 5000
DEBUG SSLConnectionSocketFactory - Enabled protocols: [TLSv1, TLSv1.1, TLSv1.2]
DEBUG SSLConnectionSocketFactory - Enabled cipher suites:[TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_DSS_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_DSS_WITH_3DES_EDE_CBC_SHA, TLS_EMPTY_RENEGOTIATION_INFO_SCSV]
DEBUG SSLConnectionSocketFactory - Starting handshake
DEBUG SSLConnectionSocketFactory - Secure session established
DEBUG SSLConnectionSocketFactory -  negotiated protocol: TLSv1.2
DEBUG SSLConnectionSocketFactory -  negotiated cipher suite: TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
DEBUG SSLConnectionSocketFactory -  peer principal: O=ttorling.default
DEBUG SSLConnectionSocketFactory -  peer alternative names: [localhost, 192.168.99.100]
DEBUG SSLConnectionSocketFactory -  issuer principal: O=ttorling
DEBUG DefaultHttpClientConnectionOperator - Connection established 192.168.99.1:51762<->192.168.99.100:2376
DEBUG MainClientExec - Executing request POST /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/start HTTP/1.1
DEBUG MainClientExec - Target auth state: UNCHALLENGED
DEBUG MainClientExec - Proxy auth state: UNCHALLENGED
DEBUG headers - http-outgoing-2 >> POST /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/start HTTP/1.1
DEBUG headers - http-outgoing-2 >> Accept: application/vnd.docker.raw-stream
DEBUG headers - http-outgoing-2 >> Content-Type: application/json
DEBUG headers - http-outgoing-2 >> User-Agent: Jersey/2.19 (Apache HttpClient 4.5)
DEBUG headers - http-outgoing-2 >> Transfer-Encoding: chunked
DEBUG headers - http-outgoing-2 >> Host: 192.168.99.100:2376
DEBUG headers - http-outgoing-2 >> Connection: Keep-Alive
DEBUG headers - http-outgoing-2 >> Accept-Encoding: gzip,deflate
DEBUG wire - http-outgoing-2 >> "POST /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/start HTTP/1.1[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Accept: application/vnd.docker.raw-stream[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Content-Type: application/json[\r][\n]"
DEBUG wire - http-outgoing-2 >> "User-Agent: Jersey/2.19 (Apache HttpClient 4.5)[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Transfer-Encoding: chunked[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Host: 192.168.99.100:2376[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Connection: Keep-Alive[\r][\n]"
DEBUG wire - http-outgoing-2 >> "Accept-Encoding: gzip,deflate[\r][\n]"
DEBUG wire - http-outgoing-2 >> "[\r][\n]"
DEBUG wire - http-outgoing-2 >> "2[\r][\n]"
DEBUG wire - http-outgoing-2 >> "{}[\r][\n]"
DEBUG wire - http-outgoing-2 >> "0[\r][\n]"
DEBUG wire - http-outgoing-2 >> "[\r][\n]"
DEBUG wire - http-outgoing-2 << "HTTP/1.1 200 OK[\r][\n]"
DEBUG wire - http-outgoing-2 << "Content-Type: application/vnd.docker.raw-stream[\r][\n]"
DEBUG wire - http-outgoing-2 << "[\r][\n]"
DEBUG headers - http-outgoing-2 << HTTP/1.1 200 OK
DEBUG headers - http-outgoing-2 << Content-Type: application/vnd.docker.raw-stream
DEBUG wire - http-outgoing-2 << "[0x1][0x0][0x0][0x0][0x0][0x0][0x1][0xe6]"
DEBUG wire - http-outgoing-2 << "GNU gdb (GDB) 7.5.1[\n]"
DEBUG wire - http-outgoing-2 << "Copyright (C) 2012 Free Software Foundation, Inc.[\n]"
DEBUG wire - http-outgoing-2 << "License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>[\n]"
DEBUG wire - http-outgoing-2 << "This is free software: you are free to change and redistribute it.[\n]"
DEBUG wire - http-outgoing-2 << "There is NO WARRANTY, to the extent permitted by law.  Type "show copying"[\n]"
DEBUG wire - http-outgoing-2 << "and "show warranty" for details.[\n]"
DEBUG wire - http-outgoing-2 << "This GDB was configured as "--host=i686-pokysdk-linux --target=arc-poky-elf".[\n]"
DEBUG wire - http-outgoing-2 << "For bug reporting instructions, please see:[\n]"
DEBUG wire - http-outgoing-2 << "<http://www.gnu.org/software/gdb/bugs/>.[\n]"
DEBUG wire - http-outgoing-2 << "end of stream"
DEBUG DefaultManagedHttpClientConnection - http-outgoing-2: Shutdown connection
DEBUG MainClientExec - Connection discarded
DEBUG DefaultManagedHttpClientConnection - http-outgoing-2: Close connection
DEBUG PoolingHttpClientConnectionManager - Connection released: [id: 2][route: {s}->https://192.168.99.100:2376][total kept alive: 2; route allocated: 2 of 100; total allocated: 2 of 100]
GNU gdb (GDB) 7.5.1
Copyright (C) 2012 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "--host=i686-pokysdk-linux --target=arc-poky-elf".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.

DEBUG RequestAddCookies - CookieSpec selected: default
DEBUG RequestAuthCache - Auth cache not set in the context
DEBUG PoolingHttpClientConnectionManager - Connection request: [route: {s}->https://192.168.99.100:2376][total kept alive: 2; route allocated: 2 of 100; total allocated: 2 of 100]
DEBUG PoolingHttpClientConnectionManager - Connection leased: [id: 3][route: {s}->https://192.168.99.100:2376][total kept alive: 2; route allocated: 3 of 100; total allocated: 3 of 100]
DEBUG MainClientExec - Opening connection {s}->https://192.168.99.100:2376
DEBUG DefaultHttpClientConnectionOperator - Connecting to /192.168.99.100:2376
DEBUG SSLConnectionSocketFactory - Connecting socket to /192.168.99.100:2376 with timeout 5000
DEBUG SSLConnectionSocketFactory - Enabled protocols: [TLSv1, TLSv1.1, TLSv1.2]
DEBUG SSLConnectionSocketFactory - Enabled cipher suites:[TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_RSA_WITH_AES_128_CBC_SHA256, TLS_DHE_DSS_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDH_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_RSA_WITH_AES_128_GCM_SHA256, TLS_DHE_DSS_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA, SSL_DHE_DSS_WITH_3DES_EDE_CBC_SHA, TLS_EMPTY_RENEGOTIATION_INFO_SCSV]
DEBUG SSLConnectionSocketFactory - Starting handshake
DEBUG SSLConnectionSocketFactory - Secure session established
DEBUG SSLConnectionSocketFactory -  negotiated protocol: TLSv1.2
DEBUG SSLConnectionSocketFactory -  negotiated cipher suite: TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
DEBUG SSLConnectionSocketFactory -  peer principal: O=ttorling.default
DEBUG SSLConnectionSocketFactory -  peer alternative names: [localhost, 192.168.99.100]
DEBUG SSLConnectionSocketFactory -  issuer principal: O=ttorling
DEBUG DefaultHttpClientConnectionOperator - Connection established 192.168.99.1:51763<->192.168.99.100:2376
DEBUG MainClientExec - Executing request GET /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/json HTTP/1.1
DEBUG MainClientExec - Target auth state: UNCHALLENGED
DEBUG MainClientExec - Proxy auth state: UNCHALLENGED
DEBUG headers - http-outgoing-3 >> GET /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/json HTTP/1.1
DEBUG headers - http-outgoing-3 >> Accept: application/json
DEBUG headers - http-outgoing-3 >> User-Agent: Jersey/2.19 (Apache HttpClient 4.5)
DEBUG headers - http-outgoing-3 >> Host: 192.168.99.100:2376
DEBUG headers - http-outgoing-3 >> Connection: Keep-Alive
DEBUG headers - http-outgoing-3 >> Accept-Encoding: gzip,deflate
DEBUG wire - http-outgoing-3 >> "GET /exec/84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042/json HTTP/1.1[\r][\n]"
DEBUG wire - http-outgoing-3 >> "Accept: application/json[\r][\n]"
DEBUG wire - http-outgoing-3 >> "User-Agent: Jersey/2.19 (Apache HttpClient 4.5)[\r][\n]"
DEBUG wire - http-outgoing-3 >> "Host: 192.168.99.100:2376[\r][\n]"
DEBUG wire - http-outgoing-3 >> "Connection: Keep-Alive[\r][\n]"
DEBUG wire - http-outgoing-3 >> "Accept-Encoding: gzip,deflate[\r][\n]"
DEBUG wire - http-outgoing-3 >> "[\r][\n]"
DEBUG wire - http-outgoing-3 << "HTTP/1.1 200 OK[\r][\n]"
DEBUG wire - http-outgoing-3 << "Content-Type: application/json[\r][\n]"
DEBUG wire - http-outgoing-3 << "Server: Docker/1.9.0 (linux)[\r][\n]"
DEBUG wire - http-outgoing-3 << "Date: Thu, 18 Feb 2016 05:36:25 GMT[\r][\n]"
DEBUG wire - http-outgoing-3 << "Transfer-Encoding: chunked[\r][\n]"
DEBUG wire - http-outgoing-3 << "[\r][\n]"
DEBUG wire - http-outgoing-3 << "c38[\r][\n]"
DEBUG wire - http-outgoing-3 << "{"ID":"84c07cae690fbc390ff1b233805f690fc71e7e721b005f59589177fb5b880042","Running":false,"ExitCode":0,"ProcessConfig":{"privileged":false,"user":"","tty":false,"entrypoint":"/opt/zephyr-sdk/sysroots/i686-pokysdk-linux/usr/bin/arc-poky-elf/arc-poky-elf-gdb","arguments":["--version"]},"OpenStdin":false,"OpenStderr":true,"OpenStdout":true,"Container":{"State":{"Running":true,"Paused":false,"Restarting":false,"OOMKilled":false,"Dead":false,"Pid":2144,"ExitCode":0,"Error":"","StartedAt":"2016-02-16T21:37:23.622548331Z","FinishedAt":"0001-01-01T00:00:00Z"},"ID":"07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e","Created":"2016-02-16T21:37:23.478625936Z","Path":"/bin/turff_launcher","Args":[],"Config":{"Hostname":"default","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"Tty":false,"OpenStdin":false,"StdinOnce":false,"Env":["TURFFID=crops-zephyr-0-7-2-src","PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","TOOLCHAIN_NAME=zephyr-sdk-0.7.2-i686-setup.run","TOOLCHAIN_PATH=http://crops.jf.intel.com/zephyr-toolchain/"],"Cmd":null,"Image":"crops/zephyr:0.7.2-src","Volumes":null,"WorkingDir":"","Entrypoint":["/bin/turff_launcher"],"OnBuild":null,"Labels":{},"StopSignal":"SIGTERM"},"Image":"0797274951bea25340d1dcccf6e8465edf2830509ae5f078428749e7fd958299","NetworkSettings":{"Bridge":"","SandboxID":"eab0fef0f8a112511cdede5337d00c1ee31a318240fe72ba3a2bfaea726f7709","HairpinMode":false,"LinkLocalIPv6Address":"","LinkLocalIPv6PrefixLen":0,"Networks":{"host":{"EndpointID":"fdaa29cfcb2ff6546e70f2ef46f74366fa8a8b5a3670156820ef0991c4c550e8","Gateway":"","IPAddress":"","IPPrefixLen":0,"IPv6Gateway":"","GlobalIPv6Address":"","GlobalIPv6PrefixLen":0,"MacAddress":""}},"Ports":{},"SandboxKey":"/var/run/docker/netns/default","SecondaryIPAddresses":null,"SecondaryIPv6Addresses":null,"IsAnonymousEndpoint":false},"LogPath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e-json.log","Name":"/crops-zephyr-0-7-2-src","Driver":"aufs","ExecDriver":"native-0.2","MountLabel":"","ProcessLabel":"","RestartCount":0,"HasBeenStartedBefore":false,"HasBeenManuallyStopped":false,"AppArmorProfile":"","HostnamePath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/hostname","HostsPath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/hosts","ShmPath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/shm","MqueuePath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/mqueue","MountPoints":{"/crops":{"Name":"","Destination":"/crops","Driver":"","RW":true,"Source":"/c/Users/ttorling/crops-workspace","Relabel":""}},"ResolvConfPath":"/mnt/sda1/var/lib/docker/containers/07e4cc0c4dbdca49905ec4d297e1684217066eb199e23a4bbbe0d75dfd562c0e/resolv.conf","Volumes":{"/crops":"/c/Users/ttorling/crops-workspace"},"VolumesRW":{"/crops":true}}}[\n]"
DEBUG wire - http-outgoing-3 << "[\r][\n]"
DEBUG wire - http-outgoing-3 << "0[\r][\n]"
DEBUG wire - http-outgoing-3 << "[\r][\n]"
DEBUG headers - http-outgoing-3 << HTTP/1.1 200 OK
DEBUG headers - http-outgoing-3 << Content-Type: application/json
DEBUG headers - http-outgoing-3 << Server: Docker/1.9.0 (linux)
DEBUG headers - http-outgoing-3 << Date: Thu, 18 Feb 2016 05:36:25 GMT
DEBUG headers - http-outgoing-3 << Transfer-Encoding: chunked
DEBUG MainClientExec - Connection can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection [id: 3][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"] can be kept alive indefinitely
DEBUG PoolingHttpClientConnectionManager - Connection released: [id: 3][route: {s}->https://192.168.99.100:2376][state: O="ttorling.<bootstrap>"][total kept alive: 3; route allocated: 3 of 100; total allocated: 3 of 100]
Exited with exit code: 0

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:04 min
[INFO] Finished at: 2016-02-17T21:37:25-08:00
[INFO] Final Memory: 26M/202M
[INFO] ------------------------------------------------------------------------
WARN  LogReader - com.spotify.docker.client.LogReader@7cdbacbe not closed properly
WARN  LogStream - com.spotify.docker.client.LogStream@721c5d55 not closed properly
```