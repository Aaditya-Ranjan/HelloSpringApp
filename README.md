# HelloSpringApp

A Spring Boot REST API project demonstrating various HTTP Methods.

## BridgeLabz - PP01: Hello REST API Messaging App

### Use Cases

| UC | Method | Endpoint | Description |
|----|--------|----------|-------------|
| UC1 | GET | `/hello` | Returns "Hello From BridgeLabz!!!" |
| UC2 | GET | `/hello/query?name=Mark` | Returns "Hello Mark!" using query parameter |
| UC3 | GET | `/hello/param/Mark` | Returns "Hello Mark!" using path variable |
| UC4 | POST | `/hello/post` | Returns "Hello Mark Taylor!" using request body |
| UC5 | PUT | `/hello/put/Mark?lastName=Taylor` | Returns "Hello Mark Taylor!" using path + query |

### Tech Stack
- Java 21
- Spring Boot 3.2.5
- Maven

### How to Run
```bash
./mvnw spring-boot:run
```

### CURL Commands
```bash
# UC1
curl localhost:8080/hello -w "\n"

# UC2
curl localhost:8080/hello/query?name=Mark -w "\n"

# UC3
curl localhost:8080/hello/param/Mark -w "\n"

# UC4
curl -X POST -H "Content-Type: application/json" -d '{"firstName":"Mark","lastName":"Taylor"}' http://localhost:8080/hello/post -w "\n"

# UC5
curl -X PUT localhost:8080/hello/put/Mark/?lastName=Taylor -w "\n"
```
