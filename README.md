# Config Server

Servidor de configuración centralizada basado en Spring Cloud Config Server.
Actúa como intermediario entre el repositorio de configuración en GitHub y la API de CozyBites.

## Tecnologías

- Java 21
- Spring Boot 3.2.5
- Spring Cloud Config Server 2023.0.1

## Configuración

El servidor lee los archivos de configuración del repositorio:
`https://github.com/Nallepuz/API_SpringCloud_Config`

Puerto por defecto: `8888`

## Ejecución

1. Asegúrate de tener Java 21 instalado
2. Ejecuta el proyecto con Maven:

```bash
mvn spring-boot:run
```

3. Verifica que funciona correctamente accediendo a:
http://localhost:8888/apicozybites/dev
http://localhost:8888/apicozybites/prod

## Orden de arranque
El Config Server debe arrancarse **antes** que la API, ya que esta lo necesita
para obtener su configuración al iniciarse.
