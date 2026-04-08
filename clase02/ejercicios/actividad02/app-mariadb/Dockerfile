FROM python:3.10.17-slim

WORKDIR /app

ENV DATABASE_URL=

COPY ./src ./

RUN  pip install -r requirements.txt

CMD ["uvicorn", "--host", "0.0.0.0", "main:app"]

