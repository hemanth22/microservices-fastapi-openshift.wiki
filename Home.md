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
      app: fastapi-webhook-receiver
  replicas: 2
  template:
    metadata:
      labels:
        app: fastapi-webhook-receiver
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

Routes
======

```yaml
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: fastapi-webhook-receiver
  namespace: bitroid-dev
  uid: 28777a46-d8a1-47e2-86ef-75c1aab7ac9e
  resourceVersion: '84966971'
  creationTimestamp: '2024-12-29T10:28:44Z'
  annotations:
    openshift.io/host.generated: 'true'
  managedFields:
    - manager: Mozilla
      operation: Update
      apiVersion: route.openshift.io/v1
      time: '2024-12-29T10:28:44Z'
      fieldsType: FieldsV1
      fieldsV1:
        'f:spec':
          'f:path': {}
          'f:port':
            .: {}
            'f:targetPort': {}
          'f:tls':
            .: {}
            'f:termination': {}
          'f:to':
            'f:kind': {}
            'f:name': {}
            'f:weight': {}
          'f:wildcardPolicy': {}
    - manager: openshift-router
      operation: Update
      apiVersion: route.openshift.io/v1
      time: '2024-12-29T10:28:44Z'
      fieldsType: FieldsV1
      fieldsV1:
        'f:status':
          'f:ingress': {}
      subresource: status
spec:
  host: fastapi-webhook-receiver-bitroid-dev.apps.rm1.0a51.p1.openshiftapps.com
  path: /
  to:
    kind: Service
    name: fastapi-webhook-receiver
    weight: 100
  port:
    targetPort: 8000
  tls:
    termination: edge
  wildcardPolicy: None
status:
  ingress:
    - host: fastapi-webhook-receiver-bitroid-dev.apps.rm1.0a51.p1.openshiftapps.com
      routerName: default
      conditions:
        - type: Admitted
          status: 'True'
          lastTransitionTime: '2024-12-29T10:28:44Z'
      wildcardPolicy: None
      routerCanonicalHostname: router-default.apps.rm1.0a51.p1.openshiftapps.com

```