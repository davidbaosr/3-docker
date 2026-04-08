FROM python:3.13.2-slim

ENV MONGO_URI=mongodb://localhost:27017
ENV JWT_ALGORITHM=RS256
ENV PUBLIC_PATH=

COPY ./app ./

RUN pip install -r requirements.txt

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]