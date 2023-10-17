```mermaid
flowchart TD
    A[Request to packages.adoptium.net] -->|Fastly| B(Cache Store)
    B --> C{Has URL been cached?}
    C -->|Yes| E[Check Cached response code] --> G{Is Status code 200?}
    C -->|No| D[Fetch From Artifactory] -->|Generate S3 URL| F(Serve from S3) --> J(Cache in Fastly)
    G -->|Yes| H(Serve from Fastly)
    G -->|No| I(Delete Cached Binary) --> C
```