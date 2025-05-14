```mermaid
graph TD;
    Nginx-->frontend;
    Nginx-->auth-service;
    Nginx-->user-service;
    Nginx-->upload-service;
    upload-service-->upload-volume;
    user-service-->user-db;
    Nginx-->chat-service;
    chat-service-->chat-db;
    Nginx-->game-service;
    game-service-->game-db;
```