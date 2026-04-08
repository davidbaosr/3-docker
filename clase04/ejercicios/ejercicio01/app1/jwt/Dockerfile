FROM python:3.10.17-slim

WORKDIR /app

COPY ./ ./

RUN pip install -r requirements.txt

ENV PRIVATE_PATH="/app/private_vol/private.pem"
ENV PUBLIC_PATH="/app/public_vol/public.pem"
ENV JWT_ALGORITHM="RS256"
ENV MONGO_URI="mongodb://mongo:27017"

VOLUME ["/app/private_vol"]
VOLUME ["/app/public_vol"]

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]