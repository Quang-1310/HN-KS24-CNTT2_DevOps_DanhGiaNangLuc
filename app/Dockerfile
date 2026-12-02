# Giai đoạn 1: Build JAR bằng image có Gradle và JDK 17
FROM gradle:8-jdk17-alpine AS build
WORKDIR /src

COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
RUN chmod +x gradlew

COPY src ./src
RUN ./gradlew bootJar --no-daemon

# Giai đoạn 2: Chỉ dùng JRE 17 nhẹ và file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tạo user thường tên shop (không phải root)
RUN addgroup -S shop && adduser -S shop -G shop

# Copy file jar đã build và cấp quyền cho user shop
COPY --from=build --chown=shop:shop /src/build/libs/*.jar /app/shoplite.jar

USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]