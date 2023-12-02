# The Ideal CI/CD Pipeline
1. Source
>  Require x Reviewers
2. Build
> Compile Source and Dependencies
> Style Checkers
> Run Unit tests
> Check end Enforce Code Coverage 90% +
> Create container image
3. Test Environment
> Run integration tests (business logical)
> Ui tests
4. Prod Environment (1 box)
> Monitor code in production to quickly detect errors
> Rollback alarms to rollback based on errors, latency, key business metrics
> Anomaly detection
> Canary
5. Prod Environment