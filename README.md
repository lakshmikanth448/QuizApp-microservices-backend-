Quiz Platform — Microservices Architecture
Spring Boot · Spring Cloud · Netflix Eureka · API Gateway · React · Vite · Axios · REST

Architected and built a distributed quiz application using microservices principles from scratch.

Designed two decoupled Spring Boot microservices — Question Service (CRUD, category filtering, random question generation) and Quiz Service (quiz creation, question aggregation, score calculation)
Implemented Netflix Eureka service registry for dynamic service discovery and registration
Configured Spring Cloud API Gateway (port 8765) with load-balanced routing (lb://) to proxy all inter-service traffic
Built inter-service communication using OpenFeign declarative REST client
Developed a React + Vite SPA with four modules: question browser, question creation, quiz builder, and quiz runner with live scoring
Handled cross-cutting concerns including CORS configuration, route predicates, and centralized error handling via Axios interceptors
