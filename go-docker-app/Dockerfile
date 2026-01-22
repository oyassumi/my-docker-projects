FROM golang:1.20
WORKDIR /app
COPY main.go /app/
RUN go build -o app main.go
EXPOSE 8080
CMD ["/app/app"]
