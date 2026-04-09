FROM python:alpine
WORKDIR /app
COPY . .
RUN pip install redis requests
CMD ["python", "worker.py"]
