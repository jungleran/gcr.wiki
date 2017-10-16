```
kubectl run jungle-minikube --image=jungleran/gcr:echoserver-1.4 --port=8080 --image-pull-policy=IfNotPresent
kubectl expose deployment jungle-minikube --type=NodePort
minikube service jungle-minikube --url
```