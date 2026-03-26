FROM python:3.11-slim

WORKDIR /app

RUN groupadd -r app && useradd -r -g app app

COPY app.py .

RUN chown -R app:app /app

USER app

EXPOSE 8080

CMD ["python", "app.py"]
