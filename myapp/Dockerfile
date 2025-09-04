
FROM python:3.12

# Set working directory
WORKDIR /app

# Copy app files
COPY  /app.py .
RUN pip install flask mysqlclient
EXPOSE 5000
# Run app
CMD ["python", "app.py"]
