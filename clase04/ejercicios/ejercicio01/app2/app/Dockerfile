FROM python:3.13.2-slim

WORKDIR /app

COPY ./ ./ 

RUN pip install -r requirements.txt

ENV MONGO_URI="mongodb://mongo:27017"
ENV JWT_ALGORITHM="RS256"

VOLUME ["/app/public_vol"]

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000"]