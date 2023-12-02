# The Ideal CI/CD Pipeline
1. Source
>  Require x Reviewers
2. Build
> Compile Source and Dependencies
> Run Unit tests
> Check end Enforce Code Coverage 90% +
3. Test Environment
> Run integration tests (business logical)
4. Prod Environment (1 box)
> Rollback alarms to rollback based on errors, latency, key business metrics
> Anomaly detection
> Canary
5. Prod Environment
# # 