# Установка Git на Debian и RedHat одним плейбуком

## Состав
- `inventory.ini` — инвентарь с хостами `web1` (Debian) и `redhat1` (RedHat)
- `install_git.yml` — плейбук установки Git с условиями по `ansible_os_family`
- `ansible.cfg` — конфигурация Ansible
- `.gitignore` — исключения для Git

## Проверка фактов

```bash
ansible web1,redhat1 -m setup -a "filter=ansible_os_family,ansible_distribution"
```

Результат:
- `web1`: `ansible_os_family = Debian`
- `redhat1`: `ansible_os_family = RedHat`

## Запуск (show_details=false, по умолчанию)

```bash
ansible-playbook install_git.yml
```

Результат:
- `web1`: задача `apt` — changed, задача `dnf` — skipped, `debug` — skipped
- `redhat1`: задача `dnf` — changed, задача `apt` — skipped, `debug` — skipped
- `failed=0`

## Проверка Git

```bash
ansible web1,redhat1 -m command -a "git --version"
```

Оба хоста возвращают версию Git.

## Запуск с show_details=true

```bash
ansible-playbook install_git.yml -e "show_details=true"
```

Задача `debug` выполняется на обоих хостах и выводит дистрибутив.
Задачи установки возвращают `ok` (пакеты не меняются).

## Идемпотентность

Повторный запуск без изменения параметров:

```bash
ansible-playbook install_git.yml
```

Обе задачи установки — `ok`, `changed=0`, `failed=0`. Git уже установлен,
пакеты не изменяются.

## Соответствие требованиям

| Требование | Статус |
|---|---|
| На каждом сервере выполнена одна подходящая задача установки | выполнено |
| `git --version` доступен на обоих серверах | выполнено |
| Неподходящий пакетный менеджер пропущен, ошибок нет | выполнено |
| `show_details` — булево значение, влияет на вывод | выполнено |
| Повторная установка не меняет пакеты | выполнено |