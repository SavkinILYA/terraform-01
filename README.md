# Домашнее задание к занятию «Введение в Terraform»
 
## Чек-лист готовности
 
### Terraform установлен
 
```
Terraform v1.13.3
on darwin_arm64
```
 
### Docker установлен и запущен
 
```
Client:
 Version:           28.5.1
 OS/Arch:           darwin/arm64
```
 
---
 
## Задание 1
 
### 1.2 — Файл для хранения секретной информации
 
Согласно `.gitignore`, для хранения логинов, паролей, ключей и токенов предназначен файл:
 
```
personal.auto.tfvars
```
 
Этот файл добавлен в `.gitignore` и не попадёт в git-репозиторий. Terraform автоматически подхватывает файлы с расширением `*.auto.tfvars`.
 
---
 
### 1.3 — Секретное содержимое ресурса random_password
 
После выполнения `terraform apply` в файле `terraform.tfstate` был найден следующий ключ и его значение:
 
```
"result": "o5AJUZYV3fd3Z3H5"
```
 
> **Вывод:** В выводе команды `terraform apply` значение скрыто как `(sensitive value)`, однако в файле `terraform.tfstate` оно хранится в открытом виде. Это означает, что state-файл необходимо защищать и не хранить в публичных репозиториях.
 
---
 
### 1.4 — Ошибки в main.tf и их исправление
 
После раскомментирования блока кода команда `terraform validate` выявила следующие ошибки:
 
**Ошибка 1 — отсутствует имя ресурса:**
```
Error: Missing name for resource
  on main.tf line 23, in resource "docker_image":
  23: resource "docker_image" {
All resource blocks must have 2 labels (type, name).
```
У каждого ресурса должно быть два лейбла: тип и имя. Имя было пропущено.
 
**Ошибка 2 — имя ресурса начинается с цифры:**
```
Error: Invalid resource name
  on main.tf line 28, in resource "docker_container" "1nginx":
  28: resource "docker_container" "1nginx" {
A name must start with a letter or underscore and may contain only letters, digits, underscores, and dashes.
```
Имя ресурса не может начинаться с цифры.
 
**Дополнительные скрытые ошибки** (не обнаруженные `validate`, но приводящие к ошибке при `apply`):
- `random_password.random_string_FAKE` — обращение к несуществующему ресурсу, должно быть `random_string`
- `.resulT` — неверный регистр атрибута, должно быть `.result`
 
**Исправленный фрагмент кода:**
 
```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}
 
resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"
  ports {
    internal = 80
    external = 9090
  }
}
```
 
---
 
### 1.5 — Вывод docker ps после применения кода
 
```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
dfbf75de9d83   bc45d248c4e1   "/docker-entrypoint.…"   10 seconds ago  Up 9 seconds   0.0.0.0:9090->80/tcp   example_o5AJUZYV3fd3Z3H5
```
 
Имя контейнера `example_o5AJUZYV3fd3Z3H5` сформировано через интерполяцию: `"example_${random_password.random_string.result}"` — Terraform подставил сгенерированный пароль прямо в имя контейнера.
 
---
 
### 1.6 — Применение с флагом -auto-approve
 
Имя контейнера изменено на `hello_world` в блоке `docker_container`:
 
```hcl
name = "hello_world"
```
 
Выполнена команда:
 
```bash
terraform apply -auto-approve
```
 
**Вывод docker ps:**
 
```
CONTAINER ID   IMAGE          COMMAND                  CREATED        STATUS        PORTS                  NAMES
9a9ebebf2140   bc45d248c4e1   "/docker-entrypoint.…"   6 seconds ago  Up 5 seconds  0.0.0.0:9090->80/tcp   hello_world
```
 
**Опасность флага `-auto-approve`:**
 
Флаг пропускает интерактивный шаг подтверждения (`yes/no`). В данном примере Terraform автоматически удалил старый контейнер и создал новый без запроса подтверждения. В реальном проекте это может привести к непреднамеренному удалению критической инфраструктуры — например, базы данных или продакшн-сервера — без возможности отката.
 
**Польза флага `-auto-approve`:**
 
Незаменим в CI/CD пайплайнах (GitLab CI, GitHub Actions и др.), где отсутствует человек, способный вручную ввести `yes`. Автоматическое подтверждение позволяет встраивать `terraform apply` в автоматизированные процессы деплоя.
 
---
 
### 1.8 — Уничтожение ресурсов
 
Все ресурсы уничтожены командой `terraform destroy`.
 
**Содержимое terraform.tfstate после destroy:**
 
```json
{
  "version": 4,
  "terraform_version": "1.13.3",
  "serial": 11,
  "lineage": "b826734d-5463-9635-458d-d6dcf4edae5e",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```
 
Поле `"resources": []` подтверждает, что все ресурсы удалены.
 
---
 
### 1.9 — Почему не был удалён образ nginx:latest
 
Docker-образ `nginx:latest` не был удалён, потому что в коде `main.tf` у ресурса `docker_image` задан параметр `keep_locally = true`:
 
```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}
```
 
Это подтверждается документацией провайдера [kreuzwerker/docker](https://library.tf/providers/kreuzwerker/docker/latest/docs/resources/image):
 
> `keep_locally` (Boolean) — If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.
 
Таким образом, при `keep_locally = true` Terraform намеренно оставляет образ локально после уничтожения инфраструктуры.
