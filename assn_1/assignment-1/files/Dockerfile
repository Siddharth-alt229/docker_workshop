FROM python:3.11-slim

WORKDIR /app
COPY index.html .

EXPOSE 7070

CMD ["python", "-m", "http.server", "7070"]