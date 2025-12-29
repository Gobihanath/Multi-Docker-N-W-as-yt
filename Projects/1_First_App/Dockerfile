### Pull base image for python
FROM python:3.8-slim

# set working directory in the image
WORKDIR /app

# copy the current directory contents at /app in the image

COPY . /app

# COPY Src_on_your_machine - app.py
# destination on the_ocntainer side - /app
# COPY app.py /app


# run the application --> Only run when the cotainer is initiated

CMD ["python", "app.py"]

