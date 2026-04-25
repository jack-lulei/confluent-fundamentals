# STAGE 1: Build the application using Gradle 7+ (required for JDK 17)
FROM gradle:7.6.0-jdk17-focal AS builder
WORKDIR /home/gradle/project

# Copy project files
COPY build.gradle ./
COPY src ./src

# Build the project (Gradle 7 handles JDK 17 properly)
USER root
RUN gradle build --no-daemon

# STAGE 2: Create the final lightweight runtime image
FROM eclipse-temurin:17-jre-focal
WORKDIR /app

# Copy the build output from the builder stage
COPY --from=builder /home/gradle/project/build/distributions/project.tar /app/

# Extract and set up the application
RUN tar -xvf project.tar
WORKDIR /app/project

# Run the Consumer
CMD ["java", "-classpath", "lib/*", "clients.VehiclePositionConsumer"]