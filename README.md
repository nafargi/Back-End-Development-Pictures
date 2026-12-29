# Back-End-Development-Pictures

Pictures microservice for the Back-End Development Capstone. It is a Flask REST API that stores and serves the URLs of event pictures. The data is loaded from `backend/data/pictures.json` and kept in memory.

## Environment Setup

1. **Repository created from the template:** this repository, `Back-End-Development-Pictures`, was created from the IBM Skills Network template [`luggb-Back-End-Development-Pictures`](https://github.com/ibm-developer-skills-network/luggb-Back-End-Development-Pictures).
2. **Setup script executed successfully:** `bash bin/setup.sh` was run on Ubuntu 20.04 and finished with exit code 0 and the message `Capstone Environment Setup Complete`.
3. **Python version:** Python 3.9.x (`python --version` prints `Python 3.9.5`).
4. **Virtual environment:** `backend-pics-venv`, created by the script at `~/backend-pics-venv` with all packages from `requirements.txt`.

```shell
git clone https://github.com/nafargi/Back-End-Development-Pictures.git
cd Back-End-Development-Pictures
bash bin/setup.sh
source ~/backend-pics-venv/bin/activate
python --version
```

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
