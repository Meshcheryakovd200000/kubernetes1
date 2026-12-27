# k8s-troubleshooting practice 1

Репозиторий с манифестами для практики 1 в модуле 8.

## Deploy 
Из репозитория выполнить:
```
kubectl apply -f .
```
## Типичные проверки
```
kubectl get all
kubectl describe pod <pod>
kubectl logs <pod> -c <container>
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get endpoints backend -o wide
```

## Чек лист проверки
- backend pods Ready
- backend service has endpoints
- frontend доступен (внутри кластера)
- job data-init Completed
- cronjob reporter запускается по расписанию и пишет логи
