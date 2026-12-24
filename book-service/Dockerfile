FROM amazoncorretto:25
VOLUME /tmp
VOLUME /logs
WORKDIR /app
COPY ./target/book-service.jar /app
EXPOSE 8080
CMD ["java", "-jar", "book-service.jar"]