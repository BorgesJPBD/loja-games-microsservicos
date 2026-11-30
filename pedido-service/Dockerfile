# ---------- etapa 1: compilar ----------
    FROM eclipse-temurin:25-jdk AS build
    WORKDIR /build
    COPY .mvn .mvn
    COPY mvnw pom.xml ./
    RUN sed -i 's/\r$//' mvnw && chmod +x mvnw
    RUN ./mvnw -q dependency:go-offline
    COPY src src
    RUN ./mvnw -q package -DskipTests
    
    # ---------- etapa 2: executar ----------
    FROM eclipse-temurin:25-jre
    WORKDIR /app
    COPY --from=build /build/target/*.jar app.jar
    EXPOSE 8082
    ENTRYPOINT ["java", "-jar", "app.jar"]