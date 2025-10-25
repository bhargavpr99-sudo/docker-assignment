# Dockerfile 2 - Java CLI app
FROM openjdk:17-jdk-slim

WORKDIR /app
COPY HelloWorld.java .

RUN javac HelloWorld.java
CMD ["java", "HelloWorld"]
