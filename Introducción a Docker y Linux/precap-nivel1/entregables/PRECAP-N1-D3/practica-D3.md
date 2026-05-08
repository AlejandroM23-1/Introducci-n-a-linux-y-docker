C:\Users\boshi\Desktop\Nueva carpeta>docker compose up -d
[+] up 2/2
 ✔ Network nuevacarpeta_default Created                                                                             0.0s
 ✔ Container mi-web             Started                                                                             0.3s

C:\Users\boshi\Desktop\Nueva carpeta>docker compose ps
NAME      IMAGE     COMMAND                  SERVICE   CREATED         STATUS         PORTS
mi-web    nginx     "/docker-entrypoint.…"   web       2 seconds ago   Up 5 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

C:\Users\boshi\Desktop\Nueva carpeta>docker compose logs web
mi-web  | /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
mi-web  | /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
mi-web  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
mi-web  | 10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
mi-web  | 10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
mi-web  | /docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
mi-web  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
mi-web  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
mi-web  | /docker-entrypoint.sh: Configuration complete; ready for start up
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: using the "epoll" event method
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: nginx/1.29.8
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: OS: Linux 6.6.87.2-microsoft-standard-WSL2
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker processes
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 29
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 30
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 31
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 32
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 33
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 34
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 35
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 36
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 37
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 38
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 39
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 40
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 41
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 42
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 43
mi-web  | 2026/05/08 17:02:48 [notice] 1#1: start worker process 44
mi-web  | 172.21.0.1 - - [08/May/2026:17:03:09 +0000] "GET / HTTP/1.1" 200 896 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36 OPR/130.0.0.0 (Edition std-2)" "-"
mi-web  | 172.21.0.1 - - [08/May/2026:17:03:09 +0000] "GET /favicon.ico HTTP/1.1" 404 555 "http://localhost:8080/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36 OPR/130.0.0.0 (Edition std-2)" "-"
mi-web  | 2026/05/08 17:03:09 [error] 31#31: *2 open() "/usr/share/nginx/html/favicon.ico" failed (2: No such file or directory), client: 172.21.0.1, server: localhost, request: "GET /favicon.ico HTTP/1.1", host: "localhost:8080", referrer: "http://localhost:8080/"

C:\Users\boshi\Desktop\Nueva carpeta>docker compose down
[+] down 2/2
 ✔ Container mi-web             Removed                                                                             1.4s
 ✔ Network nuevacarpeta_default Removed                                                                             0.2s

C:\Users\boshi\Desktop\Nueva carpeta>docker compose ps
NAME      IMAGE     COMMAND   SERVICE   CREATED   STATUS    PORTS


C:\Users\boshi\Desktop\Nueva carpeta>docker compose up -d
[+] up 3/3
 ✔ Network nuevacarpeta_default Created                                                                             0.0s
 ✔ Container mi-cache           Started                                                                             0.3s
 ✔ Container mi-web             Started                                                                             0.5s

C:\Users\boshi\Desktop\Nueva carpeta>docker compose ps
NAME       IMAGE     COMMAND                  SERVICE   CREATED         STATUS         PORTS
mi-cache   redis     "docker-entrypoint.s…"   cache     3 seconds ago   Up 5 seconds   6379/tcp
mi-web     nginx     "/docker-entrypoint.…"   web       2 seconds ago   Up 5 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

C:\Users\boshi\Desktop\Nueva carpeta>docker logs
docker: 'docker logs' requires 1 argument

Usage:  docker logs [OPTIONS] CONTAINER

Run 'docker logs --help' for more information

C:\Users\boshi\Desktop\Nueva carpeta>docker compose logs
mi-cache  | Starting Redis Server
mi-web    | /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
mi-web    | /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
mi-web    | /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
mi-web    | 10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
mi-web    | 10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
mi-web    | /docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
mi-web    | /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
mi-web    | /docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
mi-web    | /docker-entrypoint.sh: Configuration complete; ready for start up
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: using the "epoll" event method
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: nginx/1.29.8
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: OS: Linux 6.6.87.2-microsoft-standard-WSL2
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker processes
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 29
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 30
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 31
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 32
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 33
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 34
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 35
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 36
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 37
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 38
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 39
mi-cache  | 1:C 08 May 2026 17:06:07.280 * oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
mi-cache  | 1:C 08 May 2026 17:06:07.280 * Redis version=8.6.2, bits=64, commit=00000000, modified=1, pid=1, just started
mi-cache  | 1:C 08 May 2026 17:06:07.280 * Configuration loaded
mi-cache  | 1:M 08 May 2026 17:06:07.280 * monotonic clock: POSIX clock_gettime
mi-cache  | 1:M 08 May 2026 17:06:07.281 * Running mode=standalone, port=6379.
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> RedisBloom version 8.6.0 (Git=unknown)
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> Registering configuration options: [
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-error-rate       :      0.01 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-initial-size     :       100 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-expansion-factor :         2 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-bucket-size      :         2 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-initial-size     :      1024 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-max-iterations   :        20 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-expansion-factor :         1 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-max-expansions   :        32 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> ]
mi-cache  | 1:M 08 May 2026 17:06:07.281 * Module 'bf' loaded from /usr/local/lib/redis/modules//redisbloom.so
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> Redis version found by RedisSearch : 8.6.2 - oss
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> RediSearch version 8.6.0 (Git=7782b97)
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> Low level api version 1 initialized successfully
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> gc: ON, prefix min length: 2, min word length to stem: 4, prefix max expansions: 200, query timeout (ms): 500, timeout policy: return, oom policy: return, cursor read size: 1000, cursor max idle (ms): 300000, max doctable size: 1000000, max number of search results:  1000000, default scorer: BM25STD,
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Initialized thread pools!
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 40
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 41
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 42
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 43
mi-web    | 2026/05/08 17:06:07 [notice] 1#1: start worker process 44
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Disabled workers threadpool of size 0
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Subscribe to config changes
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Subscribe to cluster slot migration events
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Enabled role change notification
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Cluster configuration: AUTO partitions, type: 0, coordinator timeout: 0ms
mi-cache  | 1:M 08 May 2026 17:06:07.286 * Module 'search' loaded from /usr/local/lib/redis/modules//redisearch.so
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> RedisTimeSeries version 80600, git_sha=05fd355db748676861dc4c17d19c8c1ca74c0154
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Redis version found by RedisTimeSeries : 8.6.2 - oss
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Registering configuration options: [
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-compaction-policy   :              }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-num-threads         :            3 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-retention-policy    :            0 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-duplicate-policy    :        block }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-chunk-size-bytes    :         4096 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-encoding            :   compressed }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-ignore-max-time-diff:            0 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-ignore-max-val-diff :     0.000000 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> ]
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Detected redis oss
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Subscribe to ASM events
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Enabled diskless replication
mi-cache  | 1:M 08 May 2026 17:06:07.287 * Module 'timeseries' loaded from /usr/local/lib/redis/modules//redistimeseries.so
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Created new data type 'ReJSON-RL'
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> version: 80600 git sha: unknown branch: unknown
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V1 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V2 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V3 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V4 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V5 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V6 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Enabled diskless replication
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Initialized shared string cache, thread safe: true.
mi-cache  | 1:M 08 May 2026 17:06:07.288 * Module 'ReJSON' loaded from /usr/local/lib/redis/modules//rejson.so
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <search> Acquired RedisJSON_V6 API
mi-cache  | 1:M 08 May 2026 17:06:07.289 * Server initialized
mi-cache  | 1:M 08 May 2026 17:06:07.289 * Ready to accept connections tcp
mi-cache  | 1:M 08 May 2026 17:06:07.289 # WARNING: Redis does not require authentication and is not protected by network restrictions. Redis will accept connections from any IP address on any network interface.

C:\Users\boshi\Desktop\Nueva carpeta>docker compose logs cache
mi-cache  | Starting Redis Server
mi-cache  | 1:C 08 May 2026 17:06:07.280 * oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
mi-cache  | 1:C 08 May 2026 17:06:07.280 * Redis version=8.6.2, bits=64, commit=00000000, modified=1, pid=1, just started
mi-cache  | 1:C 08 May 2026 17:06:07.280 * Configuration loaded
mi-cache  | 1:M 08 May 2026 17:06:07.280 * monotonic clock: POSIX clock_gettime
mi-cache  | 1:M 08 May 2026 17:06:07.281 * Running mode=standalone, port=6379.
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> RedisBloom version 8.6.0 (Git=unknown)
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> Registering configuration options: [
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-error-rate       :      0.01 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-initial-size     :       100 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { bf-expansion-factor :         2 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-bucket-size      :         2 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-initial-size     :      1024 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-max-iterations   :        20 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-expansion-factor :         1 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf>         { cf-max-expansions   :        32 }
mi-cache  | 1:M 08 May 2026 17:06:07.281 * <bf> ]
mi-cache  | 1:M 08 May 2026 17:06:07.281 * Module 'bf' loaded from /usr/local/lib/redis/modules//redisbloom.so
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> Redis version found by RedisSearch : 8.6.2 - oss
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> RediSearch version 8.6.0 (Git=7782b97)
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> Low level api version 1 initialized successfully
mi-cache  | 1:M 08 May 2026 17:06:07.285 * <search> gc: ON, prefix min length: 2, min word length to stem: 4, prefix max expansions: 200, query timeout (ms): 500, timeout policy: return, oom policy: return, cursor read size: 1000, cursor max idle (ms): 300000, max doctable size: 1000000, max number of search results:  1000000, default scorer: BM25STD,
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Initialized thread pools!
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Disabled workers threadpool of size 0
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Subscribe to config changes
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Subscribe to cluster slot migration events
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Enabled role change notification
mi-cache  | 1:M 08 May 2026 17:06:07.286 * <search> Cluster configuration: AUTO partitions, type: 0, coordinator timeout: 0ms
mi-cache  | 1:M 08 May 2026 17:06:07.286 * Module 'search' loaded from /usr/local/lib/redis/modules//redisearch.so
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> RedisTimeSeries version 80600, git_sha=05fd355db748676861dc4c17d19c8c1ca74c0154
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Redis version found by RedisTimeSeries : 8.6.2 - oss
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Registering configuration options: [
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-compaction-policy   :              }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-num-threads         :            3 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-retention-policy    :            0 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-duplicate-policy    :        block }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-chunk-size-bytes    :         4096 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-encoding            :   compressed }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-ignore-max-time-diff:            0 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries>         { ts-ignore-max-val-diff :     0.000000 }
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> ]
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Detected redis oss
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Subscribe to ASM events
mi-cache  | 1:M 08 May 2026 17:06:07.287 * <timeseries> Enabled diskless replication
mi-cache  | 1:M 08 May 2026 17:06:07.287 * Module 'timeseries' loaded from /usr/local/lib/redis/modules//redistimeseries.so
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Created new data type 'ReJSON-RL'
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> version: 80600 git sha: unknown branch: unknown
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V1 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V2 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V3 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V4 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V5 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Exported RedisJSON_V6 API
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Enabled diskless replication
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <ReJSON> Initialized shared string cache, thread safe: true.
mi-cache  | 1:M 08 May 2026 17:06:07.288 * Module 'ReJSON' loaded from /usr/local/lib/redis/modules//rejson.so
mi-cache  | 1:M 08 May 2026 17:06:07.288 * <search> Acquired RedisJSON_V6 API
mi-cache  | 1:M 08 May 2026 17:06:07.289 * Server initialized
mi-cache  | 1:M 08 May 2026 17:06:07.289 * Ready to accept connections tcp
mi-cache  | 1:M 08 May 2026 17:06:07.289 # WARNING: Redis does not require authentication and is not protected by network restrictions. Redis will accept connections from any IP address on any network interface.

C:\Users\boshi\Desktop\Nueva carpeta>docker compose down
[+] down 3/3
 ✔ Container mi-web             Removed                                                                             0.3s
 ✔ Container mi-cache           Removed                                                                             0.3s
 ✔ Network nuevacarpeta_default Removed                                                                             0.3s

C:\Users\boshi\Desktop\Nueva carpeta>