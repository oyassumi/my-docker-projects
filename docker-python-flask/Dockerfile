FROM python:3.9
RUN pip install Flask Werkzeug==2.2.2
COPY app.py /app/
WORKDIR /app
EXPOSE 8000
CMD ["python", "app.py"]

