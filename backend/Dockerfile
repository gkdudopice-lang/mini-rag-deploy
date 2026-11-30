
# 1단계: Spring Boot 빌드
FROM eclipse-temurin:21-jdk AS build

WORKDIR /app

COPY . .

RUN chmod +x gradlew
RUN ./gradlew bootJar --no-daemon

# 2단계: 애플리케이션 실행
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8111

ENTRYPOINT ["java", "-jar", "app.jar"]
