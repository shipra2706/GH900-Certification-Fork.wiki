## High-Level Architecture

The project follows a simple GitHub-centric workflow where contributors work locally and collaborate through Pull Requests.

### Architecture Diagram

```mermaid
flowchart LR
    A[Developer Machine] -->|git clone| B[Local Repository]
    B -->|git commit| B
    B -->|git push| C[GitHub Fork]
    C -->|Pull Request| D[Main Repository]
    D -->|Review & Merge| C
```