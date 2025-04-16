```mermaid
graph TD;
    Nginx-->api_gateway;
    Nginx-->frontend;
    api_gateway-->auth-service;
    auth-service-->auth-db;
    api_gateway-->chat-service;
    api_gateway-->game-service;
    game-service-->game-db;
```