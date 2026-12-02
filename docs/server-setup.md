# Настройка учебного сервера

## 10. Ansible

Проект находится в каталоге `ansible/`. Управляющий узел обращается к Ubuntu Server 24.04 по SSH через сеть VirtualBox Host-only. В `inventory/bootstrap.ini` используется пользователь `student`, в `inventory/prod.ini` — `devops` и локальный ключ `~/.ssh/devops_vm`.

Роль `base` устанавливает Docker Engine из официального репозитория и зависимости модулей. `ssh` добавляет открытый ключ и ограничивает SSH и UFW. `nginx` включает обратное проксирование с порта 80. `app` выбирает `ghcr.io/neponyaten/devops-ci-app` по полному SHA `app_tag`, публикует порт контейнера только на `127.0.0.1:5000` и проверяет `/health`.

Команды выполняются из каталога `ansible/`.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml
ansible-playbook site.yml
ansible-playbook verify.yml
```

Полный SHA проверенного образа: `5e344bbc8706d48e1d8cf46495e2aca529bbc216`.
