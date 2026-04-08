FROM python

WORKDIR /app

ENV DATABASE_URL=

COPY ./src ./

RUN  pip install -r requirements.txt

CMD ["uvicorn", "--host", "0.0.0.0", "main:app"]

