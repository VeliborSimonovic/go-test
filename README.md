# go-test

Test

## Run locally

```bash
go run .
```

## Docker

```bash
docker build -t go-test .
docker run -p 3000:3000 go-test
```

## Endpoints

| Method | Path      | Description  |
|--------|-----------|--------------|
| GET    | `/`       | Service info |
| GET    | `/health` | Health check |
