FROM python:alpine
WORKDIR /app
COPY . .
RUN pip install flask
EXPOSE 80
CMD ["python", "rng.py"]
