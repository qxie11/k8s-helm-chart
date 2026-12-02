# ⛵ Helm Demo: Primitive & Experimental Playground

Простой интерактивный проект для изучения и экспериментов с **Helm** в Kubernetes.

---

## 📁 Структура проекта

```
helm-demo/
└── mini-app/
    ├── Chart.yaml              # Паспорт пакета (имя, версия чарта, версия приложения)
    ├── values.yaml             # Настройки по умолчанию
    ├── values-dev.yaml         # Настройки для DEV: 1 реплика, синяя тема, статус "DEVELOPMENT"
    ├── values-prod.yaml        # Настройки для PROD: 3 реплики, зеленая тема, статус "PRODUCTION"
    └── templates/              # Шаблоны Kubernetes манифестов
        ├── _helpers.tpl        # Вспомогательные функции именования и лейблов
        ├── configmap.yaml      # HTML-страничка (генерируется из значений values.yaml)
        ├── deployment.yaml     # Деплоймент Nginx
        └── service.yaml        # Сервис доступа
```

---

## 🚀 Эксперименты (попробуйте по очереди)

Все команды выполняются из директории `helm-demo`:
```bash
cd /Users/evgeniy/Desktop/devops/helm-demo
```

### 1. Проверить синтаксис (Linting)
```bash
helm lint ./mini-app
```

### 2. Посмотреть, какой YAML сгенерирует Helm без установки (Dry-run)
```bash
helm template my-test ./mini-app -f ./mini-app/values-dev.yaml
```

### 3. Установить в наш локальный Kubernetes кластер (DEV)
```bash
helm install my-app-dev ./mini-app -f ./mini-app/values-dev.yaml -n dev --create-namespace
```

Посмотреть статус релиза:
```bash
helm list -n dev
kubectl get pods -n dev
```

### 4. Открыть в браузере
Запустите проброс порта:
```bash
kubectl port-forward svc/my-app-dev-mini-app 8089:80 -n dev
```
Откройте в браузере: **http://localhost:8089** — вы увидите стильную синюю страницу dev-окружения!

---

### 5. Обновление на лету (Upgrade) без простоя
Переключим приложение на PROD (зеленая тема, 3 реплики):
```bash
helm upgrade my-app-dev ./mini-app -f ./mini-app/values-prod.yaml -n dev
```
* Обновите страницу в браузере — тема стала зеленой!
* Проверьте поды: `kubectl get pods -n dev` — теперь их ровно 3 штуки!

### 6. Проверить историю и откатиться назад (Rollback)
```bash
# Посмотреть историю ревизий:
helm history my-app-dev -n dev

# Мгновенно откатиться к первой версии (ревизия 1):
helm rollback my-app-dev 1 -n dev
```
Обновите страницу — приложение моментально вернулось к синей dev-версии с 1 репликой!

---

### 7. Удалить всё одним движением
```bash
helm uninstall my-app-dev -n dev
```
Все поды, сервисы и конфигмапы мгновенно удалятся.

