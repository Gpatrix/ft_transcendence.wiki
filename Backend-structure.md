```mermaid
graph TD;
    Nginx-->frontend;
    Nginx-->auth-service;
    auth-service-->user-db;
    Nginx-->chat-service;
    chat-service-->chat-db;
    Nginx-->game-service;
    game-service-->game-db;
```