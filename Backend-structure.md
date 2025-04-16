```mermaid
graph TD;
    Nginx-->api_gateway;
    Nginx-->frontend;
    api_gateway-->auth-service;
    api_gateway-->auth-service;
    C-->D;
```