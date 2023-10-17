```mermaid
flowchart TD
    A[Request to packages.adoptium.net] -->|Fastly| B(Cache Store)
    B --> C{Has URL been cached?}
    C -->|Yes| D[Fetch From Artifactory] -->|Generate S3 URL| F(Serve from S3)
    C -->|No| E[Serve from Fastly]
```