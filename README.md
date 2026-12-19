# КУБ-КВЕСТ · Печать 10 — Пульс

ПЕЧАТЬ 10 — ПУЛЬС

Примени pulse.yaml. Под то поднимается, то падает —
смотри на RESTARTS:

    kubectl get pods -l app=pulse -w

Лекарь (livenessProbe) слушает сердце не там.
Узнай, куда он смотрит, и куда надо:

    kubectl describe pod -l app=pulse

Исправь порт пробы (nginx слушает 80), примени,
дождись стабильного пульса и забери страницу:

    kubectl port-forward deploy/pulse 8080:80
    curl localhost:8080

KUBE

---
Следующий репозиторий откроет преподаватель.
