FROM python:3.10.17-slim
WORKDIR /app

COPY . .

RUN pip install flask pyjwt pymongo cryptography

CMD ["python", "app.py"]