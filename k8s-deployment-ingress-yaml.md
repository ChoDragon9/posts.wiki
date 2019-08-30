#### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-deploy
  labels:
    app: demo
spec:
  selector:
    matchLabels:
      app: demo
  replicas: 2
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: demo
          image: <Repo URL in Dockerhub>
          imagePullPolicy: Always
          ports:
            - containerPort: 3000
```

#### Ingress
```yaml

---
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: demo-ing
spec:
  rules:
    - host: <Service Domain Address>
      http:
        paths:
          - path: /
            backend:
              serviceName: demo-svc
              servicePort: 80
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: demo
  name: demo-svc
spec:
  ports:
    - port: 80
      protocol: TCP
      targetPort: 3000
  selector:
    app: demo
  type: ClusterIP
```