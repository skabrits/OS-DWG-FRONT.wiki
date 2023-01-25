Microservices must be in packages folder.

Each microservice must follow layout pattern:

```
Microservice
|
|--helm
|    Chart.yaml
|    values.yaml
|----templates
|      *
|
|--src
|    Dockerfile
|    *
```

Code under src subfolder is automatically containerized, helm chart under helm subfolder is automatically packaged and they are pulled to image/package registries in CI pipeline.