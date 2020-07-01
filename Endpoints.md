### Healthcheck

GET http://localhost:8080/

Response: "Hello World!"

### Trace
POST http://localhost:8080/trace

Body: a json with an IP, for example:

```
{
	"ip": "181.46.143.99"
}
```

Response: 

```
{
    "ip": "181.46.143.99",
    "date": "2020-07-01T16:35:21.110",
    "country": "Argentina",
    "iso_code": "AR",
    "languages": [
        "Español(es)",
        "Avañe'ẽ(gn)"
    ],
    "currency": "ARS (1 ARS = 0.014180434497846275 USD)",
    "times": [
        "13:35:17 (UTC-03:00)"
    ],
    "estimated_distance": "518.0 kms"
}
```