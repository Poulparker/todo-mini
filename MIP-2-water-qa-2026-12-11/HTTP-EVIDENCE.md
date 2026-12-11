# HTTP evidence — actual requests and responses

These are real exchanges with the unchanged local stand. API client experiments do not claim UI observations.

## HTTP-01 · base-boundary-0-reset
UTC: 2026-12-11T16:21:32.511124+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-02 · base-boundary-0
UTC: 2026-12-11T16:21:32.535408+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 0, "version": 1, "variant": "base"}

HTTP 422
{"error": "Число проб вне диапазона"}
```

## HTTP-03 · base-boundary-0-get
UTC: 2026-12-11T16:21:32.535408+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-04 · base-boundary-1-reset
UTC: 2026-12-11T16:21:32.541085+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-05 · base-boundary-1
UTC: 2026-12-11T16:21:32.559533+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "base"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 2}
```

## HTTP-06 · base-boundary-1-get
UTC: 2026-12-11T16:21:32.561045+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 2}
```

## HTTP-07 · base-boundary-3-reset
UTC: 2026-12-11T16:21:32.575779+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-08 · base-boundary-3
UTC: 2026-12-11T16:21:32.575779+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 3, "version": 1, "variant": "base"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 3, "status": "принято", "version": 2}
```

## HTTP-09 · base-boundary-3-get
UTC: 2026-12-11T16:21:32.575779+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 3, "status": "принято", "version": 2}
```

## HTTP-10 · base-boundary-4-reset
UTC: 2026-12-11T16:21:32.581107+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-11 · base-boundary-4
UTC: 2026-12-11T16:21:32.591279+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 4, "version": 1, "variant": "base"}

HTTP 422
{"error": "Число проб вне диапазона"}
```

## HTTP-12 · base-boundary-4-get
UTC: 2026-12-11T16:21:32.592908+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-13 · candidate-boundary-0-reset
UTC: 2026-12-11T16:21:32.592908+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-14 · candidate-boundary-0
UTC: 2026-12-11T16:21:32.592908+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 0, "version": 1, "variant": "candidate"}

HTTP 422
{"error": "Число проб вне диапазона"}
```

## HTTP-15 · candidate-boundary-0-get
UTC: 2026-12-11T16:21:32.601097+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-16 · candidate-boundary-1-reset
UTC: 2026-12-11T16:21:32.617537+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-17 · candidate-boundary-1
UTC: 2026-12-11T16:21:32.628463+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "candidate"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 2}
```

## HTTP-18 · candidate-boundary-1-get
UTC: 2026-12-11T16:21:32.631571+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 2}
```

## HTTP-19 · candidate-boundary-3-reset
UTC: 2026-12-11T16:21:32.652731+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-20 · candidate-boundary-3
UTC: 2026-12-11T16:21:32.652731+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 3, "version": 1, "variant": "candidate"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 3, "status": "принято", "version": 2}
```

## HTTP-21 · candidate-boundary-3-get
UTC: 2026-12-11T16:21:32.652731+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 3, "status": "принято", "version": 2}
```

## HTTP-22 · candidate-boundary-4-reset
UTC: 2026-12-11T16:21:32.652731+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-23 · candidate-boundary-4
UTC: 2026-12-11T16:21:32.661434+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 4, "version": 1, "variant": "candidate"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 4, "status": "принято", "version": 2}
```

## HTTP-24 · candidate-boundary-4-get
UTC: 2026-12-11T16:21:32.661434+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 4, "status": "принято", "version": 2}
```

## HTTP-25 · control-ui-4-reset
UTC: 2026-12-11T16:21:32.661434+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-26 · control-ui-4
UTC: 2026-12-11T16:21:32.661434+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 4, "version": 1, "variant": "ui"}

HTTP 422
{"error": "Число проб вне диапазона"}
```

## HTTP-27 · control-ui-4-get
UTC: 2026-12-11T16:21:32.669555+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-28 · control-api-4-reset
UTC: 2026-12-11T16:21:32.671066+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-29 · control-api-4
UTC: 2026-12-11T16:21:32.671066+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 4, "version": 1, "variant": "api"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 4, "status": "принято", "version": 2}
```

## HTTP-30 · control-api-4-get
UTC: 2026-12-11T16:21:32.671066+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 4, "status": "принято", "version": 2}
```

## HTTP-31 · control-transport-1-reset
UTC: 2026-12-11T16:21:32.678074+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-32 · control-transport-1
UTC: 2026-12-11T16:21:32.702774+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "transport"}

HTTP 503
{"error": "Сервис временно недоступен"}
```

## HTTP-33 · control-transport-1-get
UTC: 2026-12-11T16:21:32.718660+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-34 · base-two-clients-api-reset
UTC: 2026-12-11T16:21:32.743593+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-35 · base-two-clients-api-A-read
UTC: 2026-12-11T16:21:32.759801+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-36 · base-two-clients-api-B-read
UTC: 2026-12-11T16:21:32.761310+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-37 · base-two-clients-api-A-send-2
UTC: 2026-12-11T16:21:32.776135+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 2, "version": 1, "variant": "base"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-38 · base-two-clients-api-B-stale-send-1
UTC: 2026-12-11T16:21:32.776135+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "base"}

HTTP 409
{"error": "Версия устарела", "currentVersion": 2}
```

## HTTP-39 · base-two-clients-api-B-reread
UTC: 2026-12-11T16:21:32.781077+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-40 · base-two-clients-api-B-explicit-retry
UTC: 2026-12-11T16:21:32.784431+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 2, "variant": "base"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```

## HTTP-41 · base-two-clients-api-final-get
UTC: 2026-12-11T16:21:32.809302+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```

## HTTP-42 · candidate-two-clients-api-reset
UTC: 2026-12-11T16:21:32.835393+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-43 · candidate-two-clients-api-A-read
UTC: 2026-12-11T16:21:32.835393+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-44 · candidate-two-clients-api-B-read
UTC: 2026-12-11T16:21:32.835393+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-45 · candidate-two-clients-api-A-send-2
UTC: 2026-12-11T16:21:32.853253+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 2, "version": 1, "variant": "candidate"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-46 · candidate-two-clients-api-B-stale-send-1
UTC: 2026-12-11T16:21:32.875578+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "candidate"}

HTTP 409
{"error": "Версия устарела", "currentVersion": 2}
```

## HTTP-47 · candidate-two-clients-api-B-reread
UTC: 2026-12-11T16:21:32.892288+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-48 · candidate-two-clients-api-B-explicit-retry
UTC: 2026-12-11T16:21:32.908655+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 2, "variant": "candidate"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```

## HTTP-49 · candidate-two-clients-api-final-get
UTC: 2026-12-11T16:21:32.911033+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```

## HTTP-50 · ui-two-clients-api-reset
UTC: 2026-12-11T16:21:32.932928+00:00

```http
POST http://127.0.0.1:8765/api/reset
Content-Type: application/json

{}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-51 · ui-two-clients-api-A-read
UTC: 2026-12-11T16:21:32.932928+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-52 · ui-two-clients-api-B-read
UTC: 2026-12-11T16:21:32.957244+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 0, "status": "черновик", "version": 1}
```

## HTTP-53 · ui-two-clients-api-A-send-2
UTC: 2026-12-11T16:21:32.957244+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 2, "version": 1, "variant": "ui"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-54 · ui-two-clients-api-B-stale-send-1
UTC: 2026-12-11T16:21:32.973529+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 1, "variant": "ui"}

HTTP 409
{"error": "Версия устарела", "currentVersion": 2}
```

## HTTP-55 · ui-two-clients-api-B-reread
UTC: 2026-12-11T16:21:32.991228+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 2, "status": "принято", "version": 2}
```

## HTTP-56 · ui-two-clients-api-B-explicit-retry
UTC: 2026-12-11T16:21:33.006407+00:00

```http
POST http://127.0.0.1:8765/api/batch
Content-Type: application/json

{"samples": 1, "version": 2, "variant": "ui"}

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```

## HTTP-57 · ui-two-clients-api-final-get
UTC: 2026-12-11T16:21:33.010435+00:00

```http
GET http://127.0.0.1:8765/api/batch

HTTP 200
{"id": "W-31", "room": "Северный водозабор", "date": "2026-12-19", "capacity": 3, "samples": 1, "status": "принято", "version": 3}
```
