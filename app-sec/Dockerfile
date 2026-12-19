
FROM python:3.13-alpine3.23

WORKDIR /app

COPY app.py ./

RUN apk upgrade --no-cache \
    && pip install --no-cache-dir flask \
    && rm -rf /usr/local/lib/python3.13/site-packages/pip \
              /usr/local/lib/python3.13/site-packages/pip-*.dist-info \
              /usr/local/bin/pip*

USER 10001

EXPOSE 5000

CMD ["python", "app.py"]
