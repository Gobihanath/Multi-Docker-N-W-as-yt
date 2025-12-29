FROM python:3.8-slim

WORKDIR /app


COPY . /app



##copy everry thing from current directory to /app in container
## COPY . /app


# COPY requirements.txt /app/requirements.txt
## COPY requirements.txt /app/requirements.txt 

RUN pip install --no-cache-dir -r requirements.txt



## run the application
CMD ["python", "app.py"]
