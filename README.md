# Back-End-Development-Pictures

Pictures microservice for the Back-End Development Capstone. It is a Flask REST API that stores and serves the URLs of event pictures. The data is loaded from `backend/data/pictures.json` and kept in memory.

## Endpoints

| Method | Path | Description | Success | Error |
|---|---|---|---|---|
| GET | `/health` | Service health | 200 | |
| GET | `/count` | Number of pictures | 200 | |
| GET | `/picture` | List all pictures | 200 | |
| GET | `/picture/<id>` | Get one picture | 200 | 404 |
| POST | `/picture` | Create a picture | 201 | 302 if the id already exists |
| PUT | `/picture/<id>` | Update a picture | 200 | 404 |
| DELETE | `/picture/<id>` | Delete a picture | 204 | 404 |

## Run

```shell
pip install -r requirements.txt
flask run --port 8080
curl http://localhost:8080/health
```

## Test

```shell
pytest
```

## Docker

```shell
docker build -t pictures .
docker run -p 3000:3000 pictures
```
