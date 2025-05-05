# Starting Freeboard
Freeboard can be started with

```text
open index.html
```

Or it can be started in nginx. For this add

```text
location /freeboard {
    sendfile on;
    root path/to/the/parent/of/freeboard/;
    index index.html;
}
```

to the server section of nginx.conf. [More details on github](https://github.com/devicehive/freeboard).

