```mermaid
erDiagram
    USER ||--o{ PROJECT : has 
    PROJECT ||--o{ DEVICE : has
    PROJECT ||--o{ WIRE : has
    WIRE }o--o{ POINT : has
    WIRE {
        uuid id
        string type "power, data, etc"
        string group "2C or Harness 25; used as a label"
        jsonb meta "eg AMP info, manufactor info, color, gauge"
    }
    DEVICE }o..o{ COMPONENT : has
    COMPONENT }o..o{ POINT : has
    COMPONENT {
        uuid id
        string label "P1002 COMM"
        jsonb meta "eg breaker rating"
    }
    POINT {
        uuid id
        uuid wire_id
        uuid component_id
        int order "When there are many points on a wire, this is the order they are displayed"
        string identifier "eg 25, + terminal"
        string label "Passthru Output"
        string group "grouping of pins, eg connector P1002"
        string type "eg splice, connector, bare, place, switch, shield"
        jsonb meta "information about the point"
    }
```
