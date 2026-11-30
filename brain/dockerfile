FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir .
ENV RONIE_KEY_STORE=file
CMD ["sh", "-c", "ronie-brain run --host 0.0.0.0 --port ${PORT:-8790}"]
