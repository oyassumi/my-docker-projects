FROM python:3.9
RUN apt-get update && \
apt-get install -y curl && \
pip install flask==2.2.2 werkzeug==2.2.2 && \
apt-get clean && \
rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY script.py config.ini /app/
ENV LOG_LEVEL=info
ENV APP_MODE=production
EXPOSE 9000
CMD ["python", "/app/script.py"]
