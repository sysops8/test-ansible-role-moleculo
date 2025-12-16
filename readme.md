# Руководство по тестированию Ansible-ролей с Molecule

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e921933e-2610-498c-9d55-9dd5f1ba122d" />

## Введение

Тестирование инфраструктурного кода критически важно для обеспечения стабильности и надежности развертываний. Molecule представляет собой мощный фреймворк для тестирования Ansible-ролей, который позволяет автоматизировать проверку конфигураций на различных платформах.

## Проблемы, которые решает Molecule

### 1. Локальная разработка и проверка ролей
- Быстрая проверка изменений без необходимости поднимать полноценные виртуальные машины
- Сокращение времени разработки с 40 минут до 2-3 минут
- Возможность отладки на локальной машине

### 2. Командная разработка
- Автоматизированное тестирование при каждом изменении
- Раннее обнаружение багов и проблем совместимости
- Единообразное окружение для всех членов команды

## Почему Molecule?

### Выбор фреймворка
На рынке существует несколько инструментов для тестирования Ansible:
- **Kitchen CI**
- **ServerSpec**
- **Molecule**

**Причины выбора Molecule:**
- Ansible написан на Python
- Molecule написан на Python
- TestInfra (тестовый фреймворк) написан на Python
- Не требуется внедрение дополнительного стека технологий (Ruby)
- Единая экосистема инструментов

### Преимущества Molecule

#### 1. Управляемые тестовые сценарии
- Поддержка множественных сценариев в рамках одной роли
- Тестирование standalone и кластерных конфигураций
- Гибкость в настройке тестовых окружений

#### 2. Поддержка различных провижнеров (драйверов)
- Docker
- Vagrant
- Облачные провайдеры (AWS, Azure, GCP)
- Delegated провайдер для существующих машин

#### 3. Тестирование идемпотентности
- Автоматическая проверка идемпотентности ролей
- Гарантия воспроизводимости результатов

#### 4. Автоматизация CI/CD
- Легкая интеграция с GitLab CI, Jenkins, GitHub Actions
- Автоматический запуск тестов при изменениях

#### 5. Возможность отладки
- Быстрая локальная отладка
- Доступ к тестовым инстансам для инспекции

## Установка и инициализация

### Установка Molecule

```bash
# Установка через pip
pip install molecule

# Установка с поддержкой Docker
pip install molecule[docker]

# Установка с дополнительными драйверами
pip install molecule[vagrant]
```

### Инициализация проекта

#### Создание новой роли с Molecule

```bash
# Создание новой роли с встроенной поддержкой Molecule
molecule init role my-role-name

# Результат: готовая структура роли + папка molecule/
```

#### Добавление тестов в существующую роль

```bash
# Переход в директорию роли
cd my-existing-role

# Создание дефолтного сценария
molecule init scenario default

# Создание дополнительного сценария (например, кластерного)
molecule init scenario cluster
```

### Структура проекта

```
my-role/
├── defaults/
├── files/
├── handlers/
├── meta/
├── molecule/
│   ├── default/              # Дефолтный сценарий
│   │   ├── molecule.yml      # Конфигурация Molecule
│   │   ├── converge.yml      # Плейбук для применения роли
│   │   ├── verify.yml        # Ansible-based тесты (опционально)
│   │   └── tests/
│   │       └── test_default.py  # TestInfra тесты
│   └── cluster/              # Кластерный сценарий
│       ├── molecule.yml
│       ├── converge.yml
│       └── tests/
│           └── test_cluster.py
├── tasks/
├── templates/
└── vars/
```

## Конфигурация Molecule

### Файл molecule.yml

```yaml
---
dependency:
  name: galaxy
  options:
    requirements-file: requirements.yml

driver:
  name: docker

platforms:
  - name: centos7
    image: geerlingguy/docker-centos7-ansible:latest
    privileged: true
    pre_build_image: true
    groups:
      - webservers
    
  - name: ubuntu2004
    image: geerlingguy/docker-ubuntu2004-ansible:latest
    privileged: true
    pre_build_image: true
    groups:
      - webservers

provisioner:
  name: ansible
  options:
    vvv: true  # Verbose режим (опционально)
  env:
    ANSIBLE_CONFIG: ./ansible.cfg
  inventory:
    group_vars:
      webservers:
        nginx_port: 8080

verifier:
  name: testinfra
  options:
    v: 1

scenario:
  test_sequence:
    - dependency
    - lint
    - cleanup
    - destroy
    - syntax
    - create
    - prepare
    - converge
    - idempotence
    - side_effect
    - verify
    - cleanup
    - destroy
```

### Использование Docker образов

**Рекомендуемые образы от Jeff Geerling:**
- `geerlingguy/docker-centos7-ansible`
- `geerlingguy/docker-ubuntu2004-ansible`
- `geerlingguy/docker-debian10-ansible`

Эти образы специально подготовлены для работы с systemd внутри контейнера.

### Драйверы (провижнеры)

#### Docker (рекомендуется для большинства случаев)

```yaml
driver:
  name: docker

platforms:
  - name: instance
    image: geerlingguy/docker-centos7-ansible:latest
    privileged: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:ro
```

#### Vagrant

```yaml
driver:
  name: vagrant

platforms:
  - name: instance
    box: centos/7
    memory: 2048
    cpus: 2
```

#### Delegated (для существующих машин)

```yaml
driver:
  name: delegated

platforms:
  - name: production-server
    ansible_host: 192.168.1.100
    ansible_user: ansible
    ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

#### Облачные провайдеры

```yaml
driver:
  name: ec2

platforms:
  - name: aws-instance
    image: ami-0c55b159cbfafe1f0
    instance_type: t2.micro
    region: us-east-1
```

## Этапы выполнения тестов

### Полный цикл тестирования

```bash
# Запуск всех этапов тестирования
molecule test

# Запуск конкретного сценария
molecule test -s cluster
```

### Подробное описание этапов

#### 1. Dependency (Зависимости)

Установка зависимых ролей из Ansible Galaxy.

```yaml
# В molecule.yml
dependency:
  name: galaxy
  options:
    requirements-file: requirements.yml
```

```yaml
# requirements.yml
---
- src: geerlingguy.nginx
  version: 2.8.0
```

#### 2. Lint (Линтинг)

Проверка качества кода.

**YAML Lint:**
- Проверка синтаксиса YAML
- Проверка отступов
- Проверка переносов строк
- Проверка лишних пробелов

**Ansible Lint:**
- Использование полных имен модулей
- Проверка идемпотентности
- Рекомендации по использованию модулей вместо команд
- Проверка использования `command` vs `shell`

**Пример вывода YAML Lint:**
```
./tasks/main.yml
  1:1       warning  missing document start "---"
  15:81     error    line too long (85 > 80 characters)
  23:1      error    too many blank lines (3 > 2)
```

**Исключение ролей из Galaxy от линтинга:**

```yaml
provisioner:
  name: ansible
  lint:
    name: ansible-lint
    options:
      exclude:
        - molecule/default/roles/
```

**Flake8 для Python-тестов:**
```bash
# Автоматически проверяет Python код в tests/
```

#### 3. Cleanup & Destroy

Очистка окружения перед созданием нового.

```bash
# Уничтожение инстансов
molecule destroy
```

**Дополнительные задачи при destroy:**

```yaml
# В molecule.yml
scenario:
  name: default
  destroy:
    sequence:
      - destroy
      - cleanup

# Создание файла cleanup.yml
---
- name: Cleanup
  hosts: localhost
  tasks:
    - name: Deregister node from Consul
      uri:
        url: "http://consul.example.com:8500/v1/agent/service/deregister/{{ item }}"
        method: PUT
      loop: "{{ groups['all'] }}"
```

#### 4. Create

Создание тестовых инстансов.

```bash
# Создание инстансов
molecule create

# Просмотр созданных инстансов
molecule list
```

#### 5. Prepare

Подготовка инстансов (опциональный этап).

```yaml
# prepare.yml
---
- name: Prepare
  hosts: all
  tasks:
    - name: Install OpenSSH server
      package:
        name: openssh-server
        state: present
    
    - name: Create application user
      user:
        name: appuser
        state: present
    
    - name: Create application directories
      file:
        path: "{{ item }}"
        state: directory
        owner: appuser
        group: appuser
      loop:
        - /opt/app
        - /var/log/app
```

**Использование prepare для имитации production окружения:**
- Установка базовых пакетов
- Создание пользователей и групп
- Подготовка файловой структуры

#### 6. Converge

Применение роли к инстансам.

```yaml
# converge.yml
---
- name: Converge
  hosts: all
  vars:
    some_variable: value
  tasks:
    - name: Include role
      include_role:
        name: my-role
```

**Переменные специфичные для тестов:**

```yaml
- name: Converge
  hosts: all
  vars:
    # Отключение systemd операций в контейнере
    skip_systemd_operations: true
  tasks:
    - include_role:
        name: my-role
```

#### 7. Idempotence (Идемпотентность)

Автоматическая проверка идемпотентности роли.

Molecule повторно применяет роль и проверяет, что не происходит изменений (changed=0).

**Обход проверки идемпотентности (не рекомендуется):**

```yaml
# В molecule.yml - исключение этапа
scenario:
  test_sequence:
    - dependency
    - lint
    - cleanup
    - destroy
    - create
    - converge
    # idempotence закомментирована
    - verify
    - destroy
```

**Правильный способ - использование changed_when:**

```yaml
# В tasks
- name: Get Hadoop version
  command: hadoop version
  register: hadoop_version
  changed_when: false  # Команда не вносит изменений
  failed_when: hadoop_version.rc != 0
```

#### 8. Side Effect (Побочные эффекты)

Выполнение дополнительных действий после конфигурации.

```yaml
# side_effect.yml
---
- name: Side Effect
  hosts: all
  tasks:
    - name: Create test user in FreeIPA
      ipa_user:
        name: testuser
        givenname: Test
        sn: User
        password: SecurePassword123
        state: present
    
    - name: Load test data into database
      mysql_db:
        name: testdb
        state: import
        target: /tmp/test_data.sql
    
    - name: Simulate failure scenario
      service:
        name: zookeeper
        state: stopped
      when: "'zk-node-3' in inventory_hostname"
```

**Примеры использования:**
- Создание тестовых пользователей в FreeIPA
- Загрузка тестовых данных в базу
- Симуляция отказа узлов в кластере
- Проверка отказоустойчивости

#### 9. Verify (Верификация)

Запуск тестов для проверки корректности работы роли.

```bash
# Запуск только тестов
molecule verify
```

### Доступ к инстансам

```bash
# Логин в созданный инстанс
molecule login

# Логин в конкретный инстанс
molecule login -h centos7

# Получение списка инстансов
molecule list
```

**Вывод команды `molecule list`:**
```
Instance Name    Driver Name    Provisioner Name    State      Scenario Name
---------------  -------------  ------------------  ---------  ---------------
centos7          docker         ansible             created    default
ubuntu2004       docker         ansible             created    default
```

## Написание тестов

### TestInfra (рекомендуется)

TestInfra предоставляет Python API для тестирования инфраструктуры.

#### Базовая структура теста

```python
# tests/test_default.py
import os
import testinfra.utils.ansible_runner

testinfra_hosts = testinfra.utils.ansible_runner.AnsibleRunner(
    os.environ['MOLECULE_INVENTORY_FILE']
).get_hosts('all')


def test_service_running(host):
    """Проверка, что служба запущена"""
    service = host.service('nginx')
    assert service.is_running
    assert service.is_enabled


def test_package_installed(host):
    """Проверка установки пакета"""
    pkg = host.package('nginx')
    assert pkg.is_installed


def test_file_exists(host):
    """Проверка существования файла"""
    f = host.file('/etc/nginx/nginx.conf')
    assert f.exists
    assert f.is_file
    assert f.user == 'root'
    assert f.group == 'root'
    assert f.mode == 0o644


def test_socket_listening(host):
    """Проверка открытого порта"""
    socket = host.socket('tcp://0.0.0.0:80')
    assert socket.is_listening


def test_user_exists(host):
    """Проверка существования пользователя"""
    user = host.user('nginx')
    assert user.exists
    assert user.group == 'nginx'


def test_command_output(host):
    """Проверка вывода команды"""
    cmd = host.run('nginx -v')
    assert cmd.rc == 0
    assert 'nginx/1.18' in cmd.stderr
```

#### Специфичные для ОС тесты

```python
def test_package_name_by_os(host):
    """Проверка пакета в зависимости от ОС"""
    os_family = host.system_info.distribution
    
    if os_family in ['centos', 'redhat']:
        pkg = host.package('httpd')
    elif os_family in ['debian', 'ubuntu']:
        pkg = host.package('apache2')
    
    assert pkg.is_installed
```

#### Использование групп хостов

```python
# Тесты только для группы webservers
testinfra_hosts = testinfra.utils.ansible_runner.AnsibleRunner(
    os.environ['MOLECULE_INVENTORY_FILE']
).get_hosts('webservers')


def test_webserver_config(host):
    """Тест только для веб-серверов"""
    f = host.file('/etc/nginx/sites-enabled/default')
    assert f.exists
```

#### Тестирование конкретных хостов

```python
def test_master_node_only(host):
    """Тест только для master узла"""
    if 'master' in host.ansible.get_variables()['inventory_hostname']:
        service = host.service('consul')
        assert service.is_running
        
        cmd = host.run('consul members')
        assert 'leader' in cmd.stdout


def test_worker_nodes(host):
    """Тест только для worker узлов"""
    if 'worker' in host.ansible.get_variables()['inventory_hostname']:
        service = host.service('kubelet')
        assert service.is_running
```

#### Продвинутые примеры

```python
def test_freeipa_user_created(host):
    """Проверка создания пользователя в FreeIPA"""
    cmd = host.run('ipa user-show testuser')
    assert cmd.rc == 0
    assert 'testuser' in cmd.stdout


def test_file_content(host):
    """Проверка содержимого файла"""
    f = host.file('/etc/app/config.yml')
    assert f.exists
    assert f.contains('database_host: localhost')
    assert f.contains('port: 5432')


def test_mysql_database_exists(host):
    """Проверка существования базы данных"""
    cmd = host.run('mysql -e "SHOW DATABASES LIKE \'myapp\'"')
    assert 'myapp' in cmd.stdout


def test_port_connectivity(host):
    """Проверка доступности порта"""
    cmd = host.run('nc -zv localhost 8080')
    assert cmd.rc == 0


def test_process_running(host):
    """Проверка запущенного процесса"""
    processes = host.process.filter(comm='java')
    assert len(processes) > 0
```

#### Параметризованные тесты

```python
import pytest

@pytest.mark.parametrize('port', [80, 443, 8080])
def test_multiple_ports(host, port):
    """Проверка нескольких портов"""
    socket = host.socket(f'tcp://0.0.0.0:{port}')
    assert socket.is_listening


@pytest.mark.parametrize('pkg', [
    'nginx',
    'nginx-module-geoip',
    'nginx-module-image-filter'
])
def test_multiple_packages(host, pkg):
    """Проверка установки нескольких пакетов"""
    package = host.package(pkg)
    assert package.is_installed
```

### Ansible Assert для production-тестов

Для тестирования на production окружении можно использовать модуль `assert` в handlers.

```yaml
# tasks/main.yml
- name: Install Hadoop
  package:
    name: hadoop
    state: present
  notify: verify hadoop installation


# handlers/main.yml
- name: verify hadoop installation
  block:
    - name: Get Hadoop version
      command: hadoop version
      register: hadoop_version
      changed_when: false
    
    - name: Check Hadoop version output
      assert:
        that:
          - "'Hadoop 3.3' in hadoop_version.stdout"
          - hadoop_version.rc == 0
        fail_msg: "Hadoop installation failed or wrong version"
        success_msg: "Hadoop installed successfully"
    
    - name: Verify HDFS is accessible
      command: hdfs dfs -ls /
      register: hdfs_check
      changed_when: false
    
    - name: Assert HDFS is working
      assert:
        that:
          - hdfs_check.rc == 0
        fail_msg: "HDFS is not accessible"
```

## Интеграция с CI/CD

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - test

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"

cache:
  paths:
    - .cache/pip

before_script:
  - python3 -m pip install --upgrade pip
  - pip3 install molecule[docker] docker testinfra

test_default_scenario:
  stage: test
  image: python:3.9
  services:
    - docker:dind
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - molecule test
  tags:
    - docker

test_cluster_scenario:
  stage: test
  image: python:3.9
  services:
    - docker:dind
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - molecule test -s cluster
  tags:
    - docker
  only:
    - master
    - merge_requests
```

### GitHub Actions

```yaml
# .github/workflows/molecule.yml
name: Molecule Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        scenario: [default, cluster]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install molecule[docker] docker testinfra
      
      - name: Run Molecule tests
        run: molecule test -s ${{ matrix.scenario }}
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_HOST = 'unix:///var/run/docker.sock'
    }
    
    stages {
        stage('Setup') {
            steps {
                sh '''
                    python3 -m pip install --upgrade pip
                    pip3 install molecule[docker] docker testinfra
                '''
            }
        }
        
        stage('Lint') {
            steps {
                sh 'molecule lint'
            }
        }
        
        stage('Test Default Scenario') {
            steps {
                sh 'molecule test -s default'
            }
        }
        
        stage('Test Cluster Scenario') {
            when {
                branch 'master'
            }
            steps {
                sh 'molecule test -s cluster'
            }
        }
    }
    
    post {
        always {
            sh 'molecule destroy'
        }
    }
}
```

## Best Practices

### 1. Версионирование зависимостей

Всегда указывайте конкретные версии пакетов:

```dockerfile
# Dockerfile для CI
FROM python:3.9-slim

RUN pip install \
    molecule==4.0.4 \
    molecule-docker==2.1.0 \
    testinfra==7.0.0 \
    ansible==6.7.0
```

### 2. Использование .yamllint для настройки линтера

```yaml
# .yamllint
---
extends: default

rules:
  line-length:
    max: 120
    level: warning
  
  indentation:
    spaces: 2
    indent-sequences: true
  
  comments:
    min-spaces-from-content: 1
  
  braces:
    max-spaces-inside: 1
```

### 3. Исключение правил Ansible Lint

```yaml
# .ansible-lint
---
skip_list:
  - '306'  # Shells that use pipes should set the pipefail option
  - '204'  # Lines should be no longer than 160 chars
  - '301'  # Commands should not change things

warn_list:
  - experimental
```

### 4. Оптимизация для быстрой разработки

```bash
# Создание инстансов без уничтожения
molecule create

# Применение изменений
molecule converge

# Запуск только тестов
molecule verify

# Логин для инспекции
molecule login

# Уничтожение после работы
molecule destroy
```

### 5. Использование prepare для Production-like окружения

```yaml
# prepare.yml
---
- name: Prepare production-like environment
  hosts: all
  tasks:
    - name: Install common packages
      package:
        name:
          - vim
          - curl
          - wget
          - net-tools
        state: present
    
    - name: Configure timezone
      timezone:
        name: Europe/Moscow
    
    - name: Set up monitoring agent user
      user:
        name: monitoring
        system: yes
        create_home: no
```

### 6. Разделение тестов по сценариям

```
molecule/
├── default/              # Базовые тесты
│   └── tests/
│       └── test_basic.py
├── cluster/              # Кластерные конфигурации
│   └── tests/
│       ├── test_cluster.py
│       └── test_failover.py
└── upgrade/              # Тесты обновления
    ├── prepare.yml       # Установка старой версии
    ├── converge.yml      # Обновление до новой
    └── tests/
        └── test_upgrade.py
```

### 7. Отладка падающих тестов

```bash
# Запуск с подробным выводом
molecule --debug test

# Остановка на первой ошибке
molecule test --destroy=never

# После падения теста - инспекция
molecule login
```

## Troubleshooting

### Проблема: Ansible Lint обновился и тесты падают

**Решение:**
```bash
# Зафиксируйте версию в requirements
pip install ansible-lint==6.10.0
```

### Проблема: Docker контейнеры не могут использовать systemd

**Решение:** Используйте специальные образы с systemd:
```yaml
platforms:
  - name: centos7
    image: geerlingguy/docker-centos7-ansible:latest
    privileged: true
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:ro
```

### Проблема: Тесты проходят локально, но падают в CI

**Возможные причины:**
1. Разные версии Python/Ansible/Molecule
2. Отсутствие Docker privileged режима
3. Проблемы с сетью в CI окружении

**Решение:**
```yaml
# Явно указывайте версии в CI
before_script:
  - pip install molecule==4.0.4 ansible==6.7.0
```

### Проблема: Медленные тесты

**Оптимизация:**
1. Используйте кеширование pip в CI
2. Переиспользуйте Docker образы
3. Запускайте только измененные сценарии
4. Используйте параллельное выполнение тестов

## Заключение

### Достигнутые результаты

1. **Ускорение разработки**: с 40 минут до 2-3 минут
2. **Воспроизводимость**: единое окружение для всей команды
3. **Автоматизация**: интеграция в CI/CD pipeline
4. **Уверенность**: тесты гарантируют работоспособность ролей

### Рекомендации

- Используйте Molecule для всех новых ролей
- Пишите тесты вместе с кодом роли
- Не пропускайте этапы lint и idempotence
- Используйте TestInfra для комплексных проверок
- Настройте автоматический запуск тестов в CI
- Документируйте специфичные тестовые сценарии

### Полезные ссылки

- [Документация Molecule](https://molecule.readthedocs.io/)
- [Документация TestInfra](https://testinfra.readthedocs.io/)
- [Ansible Lint Rules](https://ansible-lint.readthedocs.io/rules/)
- [Docker образы Jeff Geerling](https://hub.docker.com/u/geerlingguy)

---

