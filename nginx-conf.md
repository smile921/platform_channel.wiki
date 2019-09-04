* nginx log conf with format
``` conf
  log_format  main  '$uri  $remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  ./log/access.log  main;

```

* cors conf example
 重写或改变reponse header 
``` conf
 location ^~/v1/sys {
           #if ($request_method = 'OPTIONS') {
           # add_header 'Access-Control-Allow-Origin' '*';
           # add_header 'Access-Control-Allow-Headers' '*';
           # add_header Access-Control-Allow-Methods GET,POST,PUT,DELETE,PATCH,OPTIONS;
           # return 200;
          #}
          #if ($uri = '/v1/sys/userInfo/login') {
          #   add_header 'Access-Control-Allow-Origin' '*';
          #   add_header 'Access-Control-Allow-Headers' 'content-type, x-auth-token';
          #   add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE, HEAD';
          #}
             #add_header 'Access-Control-Allow-Origin' '*';

          proxy_pass http://10.88.2.22:8000/v1/teamsys/;
          add_header 'Access-Control-Allow-Origin' '*';
          proxy_hide_header 'Access-Control-Allow-Origin';
          add_header 'Access-Control-Allow-Headers' '*';
          proxy_hide_header 'Access-Control-Allow-Headers';
          add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS, PUT, DELETE, HEAD';
       }

```

* SPA 应用的配置要点

```conf
try_files $uri $uri/ /index.html ;
```