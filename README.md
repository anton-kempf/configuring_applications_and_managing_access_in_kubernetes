# Домашнее задание к занятию «Настройка приложений и управление доступом в Kubernetes»

## Цель задания

Научиться:

- настраивать конфигурацию приложений с помощью ConfigMaps и Secrets;
- управлять доступом пользователей через RBAC.

Это задание помогает освоить ключевые механизмы Kubernetes для работы с конфигурацией и безопасностью. На практике эти навыки используются для:

- хранения чувствительных данных через Secrets;
- гибкого управления настройками приложений через ConfigMaps;
- контроля доступа пользователей и сервисов через RBAC.

## Задание 1: Работа с ConfigMaps

### Задача

Развернуть приложение `nginx + multitool`, решить проблему конфигурации через ConfigMap и подключить веб-страницу.

### Шаги выполнения

1. Создан `Deployment` с двумя контейнерами:
   - `nginx`;
   - `multitool`.
2. Веб-страница подключена через `ConfigMap`.
3. Для доступа к приложению используется сервис `web-service`.
4. Доступность приложения проверена через `curl` или браузер.

### Манифесты

- [deployment.yaml](./deployment.yaml)
- [configmap-web.yaml](./configmap-web.yaml)
- [service.yaml](./service.yaml)

### Команды

```bash
kubectl apply -f configmap-web.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get svc
```

### Проверка

![Скриншот вывода curl или браузера](img/Скриншот%20вывода%20curl%20или%20браузера.png)

## Задание 2: Настройка HTTPS с Secrets

### Задача

Развернуть приложение с доступом по HTTPS, используя самоподписанный сертификат.

### Шаги выполнения

1. Сгенерирован SSL-сертификат.
2. Создан TLS Secret.
3. Настроен `Ingress` для доступа по HTTPS.
4. Проверен HTTPS-доступ командой `curl -k`.

### Команды генерации сертификата

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=myapp.example.com"
```

### Манифесты

- [secret-tls.yaml](./secret-tls.yaml)
- [ingress-tls.yaml](./ingress-tls.yaml)

### Команды

```bash
kubectl apply -f secret-tls.yaml
kubectl apply -f ingress-tls.yaml
kubectl get ingress
curl -k https://myapp.example.com
```

### Проверка

![Скриншот вывода curl -k](img/скриншот%20вывода%20curl%20-k.png)

## Задание 3: Настройка RBAC

### Задача

Создать пользователя с ограниченными правами: только просмотр описания подов и логов.

### Шаги выполнения

1. В `microk8s` включен RBAC:

```bash
microk8s enable rbac
```

2. Сгенерированы сертификаты пользователя `developer`.
3. Созданы `Role` и `RoleBinding`.
4. Права пользователя проверены отдельной командой `kubectl`.

### Команды генерации сертификатов

```bash
openssl genrsa -out developer.key 2048
```

```bash
openssl req -new \
  -key developer.key \
  -out developer.csr \
  -subj "/CN=developer"
```

```bash
openssl x509 -req \
  -in developer.csr \
  -CA /var/snap/microk8s/current/certs/ca.crt \
  -CAkey /var/snap/microk8s/current/certs/ca.key \
  -CAcreateserial \
  -out developer.crt \
  -days 365
```

```bash
kubectl config set-credentials developer \
  --client-certificate=developer.crt \
  --client-key=developer.key
```

### Манифесты

- [role-pod-reader.yaml](./role-pod-reader.yaml)
- [rolebinding-developer.yaml](./rolebinding-developer.yaml)

### Команды

```bash
kubectl apply -f role-pod-reader.yaml
kubectl apply -f rolebinding-developer.yaml
kubectl get pods --as=developer
kubectl auth can-i get pods --as=developer
kubectl auth can-i get pods/log --as=developer
kubectl auth can-i create pods --as=developer
```

### Проверка

![Скриншот проверки прав (kubectl get pods --as=developer)](img/Скриншот%20проверки%20прав%20%28kubectl%20get%20pods%20--as%3Ddeveloper%29.png)
