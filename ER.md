```mermaid
erDiagram
    USER ||--o{ PROJECT : has 
    PROJECT ||--o{ DEVICE : has
    DEVICE ||--o{ POINT : has 
    POINT ||--o{ WIRESEGMENT : has
    WIRESEGMENT {
        uuid id
        uuid start_point_id
        uuid end_point_id
        jsonb data "eg type, AMP info, manufactor info, color, gauge"
    }
    POINT {
        uuid id
        uuid device_id
        jsonb data "information about the point"
    }
```
