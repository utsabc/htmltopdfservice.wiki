### Heartbeat API (Informs user about service status-uptime in ms)

> https://{deployedhost}/service/heartbeat
```
input
None

output
body
{
  "status": "string",
  "uptime": "int"
}
contentType:application/json

```



### Generate API (API To generate the pdf)

> https://{deployedhost}/service/generate
```
input (Required)
body
{
  "filename": "string",
  "html": "string"
}

output
{
  "filename": "filename",
  "content": "Base64 String"
}
contentType:application/json

```


***
[Swagger UI](https://convamatic.herokuapp.com/swagger-ui.html#)

[api-docs](https://convamatic.herokuapp.com/v2/api-docs)