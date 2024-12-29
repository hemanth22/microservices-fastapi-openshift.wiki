Welcome to the microservices-fastapi-openshift wiki!


Deployment YAML file
====================

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: bitroid-dev
  name: fastapi-webhook-receiver
  annotations: {}
spec:
  selector:
    matchLabels:
      app: fastapi-webhook
  replicas: 2
  template:
    metadata:
      labels:
        app: fastapi-webhook
    spec:
      containers:
        - name: container
          image: 'quay.io/hemanth22/fastapi-webhook-receiver:releasev6'
          ports:
            - containerPort: 8000
              protocol: TCP
          env: []
      imagePullSecrets: []
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  paused: false
```



Services
========

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-webhook-receiver
  namespace: bitroid-dev
spec:
  selector:
    app: fastapi-webhook-receiver
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
```