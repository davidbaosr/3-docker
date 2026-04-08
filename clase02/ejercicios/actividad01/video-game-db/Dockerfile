FROM python:3.10.20-slim

WORKDIR /app

ENV MONGO_URI="mongodb://localhost:27017/"

COPY ./app ./

RUN pip install -r ./requirements.txt

CMD ["uvicorn", "--host", "0.0.0.0", "main:app", "--port", "8000"]

