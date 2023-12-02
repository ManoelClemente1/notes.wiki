Experiments power the engine of rapid innovation
#Pillars of realizing modern applications
1. Infra as a code
2. Continuous integration
3. Continous Deployment

# The Ideal CI/CD Pipeline (Code pipeline)
1. Source (Code commit)
>  Require x Reviewers
2. Build (Code build / *it like Jenkins)
> Compile Source and Dependencies
> Style Checkers
> Run Unit tests
> Check end Enforce Code Coverage 90% +
> Create container image
3. Test Environment (Code Build )
> Run integration tests (business logical)
> Ui tests
4. Deploy (Code Deploy)
5. Prod Environment (1 box)
> Monitor code in production to quickly detect errors (X-Ray and cloud watch)
> Rollback alarms to rollback based on errors, latency, key business metrics
> Anomaly detection
> Canary
6. Prod Environment 