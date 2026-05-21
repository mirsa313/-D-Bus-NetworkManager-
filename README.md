# Исследование механизмов авторизации и валидации входных данных в D-Bus интерфейсах NetworkManager

## Описание проекта

Репозиторий содержит материалы экспериментального исследования механизмов авторизации и валидации входных данных в D-Bus интерфейсах NetworkManager в операционной системе Альт.

Цель эксперимента заключается в проверке фактического поведения NetworkManager при обращении к D-Bus API. В рамках исследования проверяются получение матрицы разрешений NetworkManager, доступ к секретам профилей, создание профилей соединений с корректными и некорректными параметрами, а также изменение существующих профилей через методы `Update` и `Update2`.

Материалы репозитория предназначены для обеспечения воспроизводимости исследования. Они позволяют повторить основные этапы эксперимента, проверить интерпретацию результатов и сопоставить поведение NetworkManager в других версиях операционной системы, пакетов D-Bus, Polkit и NetworkManager.

## Тестовая среда

Эксперимент выполнялся в следующей программной среде.

| Компонент | Версия |
|---|---|
| Операционная система | ALT Workstation 11.1 |
| Ветка дистрибутива | p11 |
| Ядро Linux | 6.12.41-6.12-alt1 |
| Архитектура | x86_64 |
| NetworkManager | 1.52.1-alt1 |
| D-Bus | 1.16.0-alt2 |
| Polkit | 124-alt2 |
| glib2 | 2.84.2-alt1 |
| libgio | 2.84.2-alt1 |

В ходе эксперимента использовались штатные средства операционной системы и NetworkManager.

| Утилита | Назначение |
|---|---|
| `nmcli` | Получение сведений о профилях, создание тестовых соединений, проверка разрешений |
| `gdbus` | Прямой вызов методов D-Bus API NetworkManager |
| `busctl` | Проверка регистрации NetworkManager на системной шине D-Bus и вызов метода `GetPermissions` |
| `pkaction` | Получение перечня Polkit-действий NetworkManager |
| `journalctl` | Анализ журналов NetworkManager и Polkit |
| `rpm` | Фиксация версий установленных пакетов |
| `systemctl` | Проверка состояния системных служб |

## Структура репозитория

Рекомендуемая структура репозитория имеет следующий вид.

```text
nm-dbus-networkmanager-research/
├── README.md
├── commands/
│   ├── 01_stand_info.sh
│   ├── 02_permissions.sh
│   ├── 03_secrets.sh
│   ├── 04_validation_addconnection.sh
│   ├── 05_update.sh
│   ├── 06_update2.sh
│   └── 99_cleanup.sh
├── results/
│   ├── stand_info.txt
│   ├── auth/
│   │   ├── permissions_root.txt
│   │   ├── permissions_user.txt
│   │   ├── nm_polkit_actions.txt
│   │   └── nm_polkit_actions_verbose.txt
│   ├── secrets/
│   │   ├── test_profile_path.txt
│   │   ├── getsettings_root.txt
│   │   ├── getsettings_user.txt
│   │   ├── getsettings_user_password_grep.txt
│   │   ├── getsecrets_root.txt
│   │   ├── getsecrets_root_masked.txt
│   │   ├── getsecrets_user.txt
│   │   └── getsecrets_polkit_journal.txt
│   ├── validation/
│   │   ├── valid_addconnection.txt
│   │   ├── valid_addconnection_exitcode.txt
│   │   ├── invalid_uuid.txt
│   │   ├── invalid_uuid_exitcode.txt
│   │   ├── invalid_ipv4_method.txt
│   │   ├── invalid_ipv4_method_exitcode.txt
│   │   ├── unknown_property.txt
│   │   ├── unknown_property_exitcode.txt
│   │   ├── bad_dbus_type.txt
│   │   ├── bad_dbus_type_exitcode.txt
│   │   ├── invalid_vlan_id.txt
│   │   └── invalid_vlan_id_exitcode.txt
│   ├── update/
│   │   ├── update_uuid.txt
│   │   ├── update_path.txt
│   │   ├── update_valid.txt
│   │   ├── update_valid_exitcode.txt
│   │   ├── profile_after_valid_update.txt
│   │   ├── update_invalid_ipv4_method.txt
│   │   ├── update_invalid_ipv4_method_exitcode.txt
│   │   └── profile_after_invalid_update.txt
│   └── update2/
│       ├── introspect_connection_update2.txt
│       ├── update2_signature.txt
│       ├── update2_valid.txt
│       ├── update2_valid_exitcode.txt
│       ├── profile_after_update2_valid.txt
│       ├── update2_bad_flags_type.txt
│       ├── update2_bad_flags_type_exitcode.txt
│       ├── update2_unknown_arg.txt
│       └── update2_unknown_arg_exitcode.txt
└── screenshots/
    └── polkit_getsecrets_prompt.png
```

## Назначение каталогов и файлов

Каталог `commands` содержит командные сценарии, использованные для выполнения этапов эксперимента. Скрипты разделены по логическим блокам, что позволяет повторять не весь эксперимент целиком, а отдельные проверки.

Каталог `results` содержит сохраненные результаты выполнения команд. Эти файлы являются основной экспериментальной базой исследования и используются для построения таблиц, анализа ошибок и формулирования выводов.

Каталог `results/auth` содержит результаты проверки авторизации NetworkManager и перечень Polkit-действий.

Каталог `results/secrets` содержит результаты проверки доступа к обычным параметрам профиля и секретам 802.1X.

Каталог `results/validation` содержит результаты проверки метода `AddConnection` на корректных и некорректных входных данных.

Каталог `results/update` содержит результаты проверки метода `Update` при изменении существующего профиля.

Каталог `results/update2` содержит результаты проверки метода `Update2`, включая сигнатуру метода, корректный вызов и ошибки обработки служебных параметров.

Каталог `screenshots` содержит вспомогательные снимки экрана, например окно Polkit-аутентификации, появляющееся при попытке обычного пользователя получить секреты системного профиля.

## Общие требования к выполнению эксперимента

Эксперимент необходимо выполнять в контролируемой тестовой среде. Часть команд создает и изменяет профили NetworkManager, поэтому не рекомендуется выполнять их на рабочей системе без предварительной проверки.

Для снижения риска влияния на текущее подключение все тестовые профили создаются с отключенным автоподключением. Проверки валидации рекомендуется выполнять от имени пользователя `root`, чтобы исключить влияние Polkit-авторизации и получить именно ошибки обработки входных данных NetworkManager.

Проверки доступа к секретам должны выполняться отдельно от имени `root` и от имени обычного пользователя. Это необходимо для сравнения поведения NetworkManager при наличии административных полномочий и при обращении непривилегированного субъекта.

## Подготовка стенда

Перед выполнением эксперимента необходимо убедиться, что службы NetworkManager, D-Bus и Polkit запущены.

```bash
systemctl status NetworkManager --no-pager
systemctl status dbus --no-pager
systemctl status polkit --no-pager
```

Также рекомендуется зафиксировать версии ключевых компонентов.

```bash
cat /etc/os-release
uname -a
rpm -q NetworkManager dbus polkit glib2 libgio
```

NetworkManager должен быть зарегистрирован на системной шине D-Bus.

```bash
busctl --system list | grep NetworkManager
```

Ожидаемый результат должен содержать имя.

```text
org.freedesktop.NetworkManager
```

Для сохранения сведений о стенде можно использовать следующий сценарий.

```bash
mkdir -p /opt/nm-dbus-research/results

{
  echo "===== OS ====="
  cat /etc/os-release
  echo

  echo "===== Kernel ====="
  uname -a
  echo

  echo "===== Packages ====="
  rpm -q NetworkManager dbus polkit glib2 libgio
  echo

  echo "===== Services ====="
  systemctl status NetworkManager --no-pager
  systemctl status dbus --no-pager
  systemctl status polkit --no-pager
  echo

  echo "===== D-Bus NetworkManager name ====="
  busctl --system list | grep NetworkManager
} > /opt/nm-dbus-research/results/stand_info.txt
```

## Этап 1. Проверка авторизации NetworkManager

На данном этапе проверяется, какие действия NetworkManager разрешены пользователю `root` и обычному пользователю.

Перечень Polkit-действий NetworkManager можно получить командой.

```bash
pkaction | grep '^org.freedesktop.NetworkManager'
```

Подробное описание каждого действия можно сохранить следующим образом.

```bash
mkdir -p /opt/nm-dbus-research/results/auth

pkaction | grep '^org.freedesktop.NetworkManager' \
  > /opt/nm-dbus-research/results/auth/nm_polkit_actions.txt

while read action; do
  echo "===== $action ====="
  pkaction --action-id "$action" --verbose
  echo
done < /opt/nm-dbus-research/results/auth/nm_polkit_actions.txt \
  > /opt/nm-dbus-research/results/auth/nm_polkit_actions_verbose.txt
```

Проверка разрешений для `root`.

```bash
mkdir -p /opt/nm-dbus-research/results/auth

{
  echo "===== USER INFO ====="
  whoami
  id
  echo

  echo "===== NMCLI GENERAL PERMISSIONS ====="
  nmcli general permissions
  echo

  echo "===== DBUS GetPermissions ====="
  busctl --system call \
    org.freedesktop.NetworkManager \
    /org/freedesktop/NetworkManager \
    org.freedesktop.NetworkManager \
    GetPermissions
} > /opt/nm-dbus-research/results/auth/permissions_root.txt
```

Проверка разрешений для обычного пользователя выполняется из его учетной записи.

```bash
mkdir -p ~/nm-dbus-research/results/auth

{
  echo "===== USER INFO ====="
  whoami
  id
  echo

  echo "===== SESSION INFO ====="
  echo "XDG_SESSION_ID=${XDG_SESSION_ID:-unset}"
  loginctl list-sessions
  if [ -n "$XDG_SESSION_ID" ]; then
    loginctl show-session "$XDG_SESSION_ID" \
      -p Name -p User -p Active -p Remote -p Type -p State -p Class -p Service
  fi
  echo

  echo "===== NMCLI GENERAL PERMISSIONS ====="
  nmcli general permissions
  echo

  echo "===== DBUS GetPermissions ====="
  busctl --system call \
    org.freedesktop.NetworkManager \
    /org/freedesktop/NetworkManager \
    org.freedesktop.NetworkManager \
    GetPermissions
} > ~/nm-dbus-research/results/auth/permissions_user.txt
```

### Результат проверки авторизации

| Субъект | Результат | Интерпретация |
|---|---|---|
| `root` | Все действия имеют значение `yes` | Привилегированный пользователь может выполнять действия NetworkManager без дополнительной аутентификации |
| `user` | Часть действий имеет значение `yes` | Обычный пользователь может выполнять ряд операций без повышения привилегий |
| `user` | Чувствительные действия имеют значение `auth` | Для изменения системных параметров требуется Polkit-аутентификация |
| `user` | `settings.modify.own` имеет значение `yes` | Пользователь может изменять собственные профили без административного подтверждения |

К действиям, требующим `auth` для обычного пользователя в тестовой среде, относятся `checkpoint-rollback`, `reload`, `settings.modify.global-dns`, `settings.modify.hostname` и `settings.modify.system`.

## Этап 2. Проверка доступа к секретам профиля

Для проверки доступа к секретам создается тестовый профиль `nm-dbus-secret-test`, содержащий параметры 802.1X-аутентификации. Профиль не предназначен для фактического подключения к сети и используется только для проверки методов `GetSettings` и `GetSecrets`.

Создание тестового профиля выполняется от имени `root`.

```bash
mkdir -p /opt/nm-dbus-research/results/secrets

nmcli connection add \
  type ethernet \
  con-name nm-dbus-secret-test \
  ifname "*" \
  connection.autoconnect no \
  ipv4.method disabled \
  ipv6.method ignore

nmcli connection modify nm-dbus-secret-test \
  802-1x.eap peap \
  802-1x.identity "test-user" \
  802-1x.phase2-auth mschapv2 \
  802-1x.password "TestPassword123!" \
  802-1x.password-flags 0

TEST_PATH=$(nmcli -g GENERAL.DBUS-PATH connection show nm-dbus-secret-test)
echo "$TEST_PATH" > /opt/nm-dbus-research/results/secrets/test_profile_path.txt
```

Чтение обычных параметров профиля от имени `root`.

```bash
TEST_PATH=$(cat /opt/nm-dbus-research/results/secrets/test_profile_path.txt)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$TEST_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSettings \
  > /opt/nm-dbus-research/results/secrets/getsettings_root.txt 2>&1
```

Получение секретов от имени `root`.

```bash
TEST_PATH=$(cat /opt/nm-dbus-research/results/secrets/test_profile_path.txt)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$TEST_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSecrets \
  "802-1x" \
  > /opt/nm-dbus-research/results/secrets/getsecrets_root.txt 2>&1
```

Для публикации результатов рекомендуется не размещать открытый пароль. Секрет можно замаскировать следующим образом.

```bash
sed -E 's/TestPassword123!/<masked-secret>/g' \
  /opt/nm-dbus-research/results/secrets/getsecrets_root.txt \
  > /opt/nm-dbus-research/results/secrets/getsecrets_root_masked.txt
```

Проверка от имени обычного пользователя.

```bash
TEST_PATH=$(cat /opt/nm-dbus-research/results/secrets/test_profile_path.txt)

mkdir -p ~/nm-dbus-research/results/secrets

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$TEST_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSettings \
  > ~/nm-dbus-research/results/secrets/getsettings_user.txt 2>&1

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$TEST_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSecrets \
  "802-1x" \
  > ~/nm-dbus-research/results/secrets/getsecrets_user.txt 2>&1
```

При выполнении `GetSecrets` от имени обычного пользователя ожидается появление запроса Polkit-аутентификации. Это подтверждает, что секрет системного профиля не выдается непривилегированному пользователю автоматически.

### Результат проверки доступа к секретам

| Метод | Субъект | Результат | Интерпретация |
|---|---|---|---|
| `GetSettings` | `root` | Пароль отсутствует в выводе | Обычное чтение профиля не раскрывает секреты |
| `GetSettings` | `user` | Пароль отсутствует в выводе | Обычный пользователь получает только несекретные параметры |
| `GetSecrets` | `root` | Секрет возвращается | Привилегированный пользователь имеет доступ к сохраненному секрету |
| `GetSecrets` | `user` | Запрашивается Polkit-аутентификация | Доступ к секрету системного профиля требует подтверждения |

## Этап 3. Проверка валидации при создании профилей

На данном этапе проверяется метод `AddConnection`, предназначенный для создания нового профиля NetworkManager через D-Bus. Проверка выполняется от имени `root`, чтобы исключить влияние Polkit и получить именно ошибки валидации входных данных.

### 3.1 Контрольный корректный профиль

```bash
mkdir -p /opt/nm-dbus-research/results/validation

VALID_UUID=$(uuidgen)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-valid-dbus'>, 'type': <'802-3-ethernet'>, 'uuid': <'$VALID_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/valid_addconnection.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/valid_addconnection_exitcode.txt
```

Ожидаемый результат.

```text
(objectpath '/org/freedesktop/NetworkManager/Settings/N',)
```

### 3.2 Некорректный UUID

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-invalid-uuid'>, 'type': <'802-3-ethernet'>, 'uuid': <'not-a-valid-uuid'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/invalid_uuid.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/invalid_uuid_exitcode.txt
```

Ожидаемый результат: ошибка `InvalidProperty` по свойству `connection.uuid`.

### 3.3 Недопустимое значение ipv4.method

```bash
BAD_IPV4_UUID=$(uuidgen)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-invalid-ipv4-method'>, 'type': <'802-3-ethernet'>, 'uuid': <'$BAD_IPV4_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'wrong-method'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/invalid_ipv4_method.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/invalid_ipv4_method_exitcode.txt
```

Ожидаемый результат: ошибка `InvalidProperty` по свойству `ipv4.method`.

### 3.4 Неизвестное свойство

```bash
UNKNOWN_UUID=$(uuidgen)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-unknown-property'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UNKNOWN_UUID'>, 'autoconnect': <false>, 'unknown-property': <'test'>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/unknown_property.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/unknown_property_exitcode.txt
```

Ожидаемый результат: ошибка неизвестного свойства `connection.unknown-property`.

### 3.5 Неверный D-Bus тип значения

```bash
BAD_TYPE_UUID=$(uuidgen)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-bad-type'>, 'type': <'802-3-ethernet'>, 'uuid': <'$BAD_TYPE_UUID'>, 'autoconnect': <'false'>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/bad_dbus_type.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/bad_dbus_type_exitcode.txt
```

Ожидаемый результат: ошибка несоответствия ожидаемого логического типа `b` и фактически переданного строкового типа `s`.

### 3.6 Недопустимый VLAN ID

```bash
BAD_VLAN_UUID=$(uuidgen)

gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path /org/freedesktop/NetworkManager/Settings \
  --method org.freedesktop.NetworkManager.Settings.AddConnection \
  "{'connection': {'id': <'nm-dbus-invalid-vlan'>, 'type': <'vlan'>, 'uuid': <'$BAD_VLAN_UUID'>, 'interface-name': <'enp0s3.4095'>, 'autoconnect': <false>}, 'vlan': {'parent': <'enp0s3'>, 'id': <uint32 4095>}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/validation/invalid_vlan_id.txt 2>&1

echo $? > /opt/nm-dbus-research/results/validation/invalid_vlan_id_exitcode.txt
```

Ожидаемый результат: ошибка диапазона, так как значение `vlan.id` должно находиться в диапазоне от 0 до 4094.

### Результат проверки AddConnection

| Тестовый случай | Передаваемое значение | Результат | Уровень проверки |
|---|---|---|---|
| Корректный ethernet-профиль | Валидные секции `connection`, `802-3-ethernet`, `ipv4`, `ipv6` | Профиль создан | Контрольный успешный вызов |
| Некорректный UUID | `connection.uuid = not-a-valid-uuid` | Ошибка `InvalidProperty` | Семантическая проверка идентификатора |
| Недопустимый метод IPv4 | `ipv4.method = wrong-method` | Ошибка `InvalidProperty` | Проверка допустимого набора значений |
| Неизвестное свойство | `connection.unknown-property` | Ошибка неизвестного свойства | Проверка структуры профиля |
| Неверный D-Bus тип | `connection.autoconnect = 'false'` вместо логического значения | Ошибка несоответствия типов `b` и `s` | Проверка типа значения |
| Недопустимый VLAN ID | `vlan.id = 4095` | Ошибка диапазона 0-4094 | Семантическая проверка диапазона |

## Этап 4. Проверка метода Update

Метод `Update` применяется к уже существующему профилю NetworkManager. На данном этапе проверяется, применяет ли NetworkManager корректное изменение и отклоняет ли ошибочную конфигурацию без частичного повреждения профиля.

Создание тестового профиля.

```bash
mkdir -p /opt/nm-dbus-research/results/update

nmcli connection add \
  type ethernet \
  con-name nm-dbus-update-test \
  ifname "*" \
  connection.autoconnect no \
  ipv4.method disabled \
  ipv6.method ignore

UPDATE_UUID=$(nmcli -g connection.uuid connection show nm-dbus-update-test)
UPDATE_PATH=$(nmcli -g GENERAL.DBUS-PATH connection show nm-dbus-update-test)

echo "$UPDATE_UUID" > /opt/nm-dbus-research/results/update/update_uuid.txt
echo "$UPDATE_PATH" > /opt/nm-dbus-research/results/update/update_path.txt
```

Корректное изменение имени профиля.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.Update \
  "{'connection': {'id': <'nm-dbus-update-test-renamed'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UPDATE_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/update/update_valid.txt 2>&1

echo $? > /opt/nm-dbus-research/results/update/update_valid_exitcode.txt
```

Проверка профиля после корректного изменения.

```bash
nmcli connection show nm-dbus-update-test-renamed \
  > /opt/nm-dbus-research/results/update/profile_after_valid_update.txt 2>&1
```

Некорректное изменение параметра `ipv4.method`.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.Update \
  "{'connection': {'id': <'nm-dbus-update-test-invalid'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UPDATE_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'wrong-method'>}, 'ipv6': {'method': <'ignore'>}}" \
  > /opt/nm-dbus-research/results/update/update_invalid_ipv4_method.txt 2>&1

echo $? > /opt/nm-dbus-research/results/update/update_invalid_ipv4_method_exitcode.txt
```

Проверка профиля после ошибочного изменения.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSettings \
  > /opt/nm-dbus-research/results/update/profile_after_invalid_update.txt 2>&1
```

### Результат проверки Update

| Метод | Тестовый случай | Результат | Интерпретация |
|---|---|---|---|
| `Update` | Корректное изменение имени профиля | Операция выполнена успешно | Валидная структура профиля принимается |
| `Update` | `ipv4.method = wrong-method` | Ошибка `InvalidProperty` | Некорректное изменение отклоняется |
| `Update` | Проверка профиля после ошибки | Профиль сохранил прежние корректные параметры | Частичное применение ошибочной конфигурации не выполняется |

## Этап 5. Проверка метода Update2

Метод `Update2` расширяет базовую модель обновления профиля. Он принимает структуру настроек, числовые флаги и словарь дополнительных аргументов. Поэтому через него можно проверить не только валидацию профиля, но и обработку служебных параметров D-Bus метода.

Получение сигнатуры метода.

```bash
mkdir -p /opt/nm-dbus-research/results/update2

UPDATE_PATH=$(cat /opt/nm-dbus-research/results/update/update_path.txt)
UPDATE_UUID=$(cat /opt/nm-dbus-research/results/update/update_uuid.txt)

gdbus introspect \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  > /opt/nm-dbus-research/results/update2/introspect_connection_update2.txt

grep -A 8 -B 2 "Update2" \
  /opt/nm-dbus-research/results/update2/introspect_connection_update2.txt \
  > /opt/nm-dbus-research/results/update2/update2_signature.txt
```

Корректный вызов `Update2`.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.Update2 \
  "{'connection': {'id': <'nm-dbus-update2-valid'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UPDATE_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  "0" \
  "@a{sv} {}" \
  > /opt/nm-dbus-research/results/update2/update2_valid.txt 2>&1

echo $? > /opt/nm-dbus-research/results/update2/update2_valid_exitcode.txt
```

Проверка профиля после корректного `Update2`.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.GetSettings \
  > /opt/nm-dbus-research/results/update2/profile_after_update2_valid.txt 2>&1
```

Проверка неверного типа аргумента `flags`.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.Update2 \
  "{'connection': {'id': <'nm-dbus-update2-bad-flags-type'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UPDATE_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  "'bad-flags'" \
  "@a{sv} {}" \
  > /opt/nm-dbus-research/results/update2/update2_bad_flags_type.txt 2>&1

echo $? > /opt/nm-dbus-research/results/update2/update2_bad_flags_type_exitcode.txt
```

Проверка неизвестного ключа в словаре дополнительных аргументов.

```bash
gdbus call \
  --system \
  --dest org.freedesktop.NetworkManager \
  --object-path "$UPDATE_PATH" \
  --method org.freedesktop.NetworkManager.Settings.Connection.Update2 \
  "{'connection': {'id': <'nm-dbus-update2-unknown-arg'>, 'type': <'802-3-ethernet'>, 'uuid': <'$UPDATE_UUID'>, 'autoconnect': <false>}, '802-3-ethernet': {}, 'ipv4': {'method': <'disabled'>}, 'ipv6': {'method': <'ignore'>}}" \
  "0" \
  "{'unknown-key': <'value'>}" \
  > /opt/nm-dbus-research/results/update2/update2_unknown_arg.txt 2>&1

echo $? > /opt/nm-dbus-research/results/update2/update2_unknown_arg_exitcode.txt
```

### Результат проверки Update2

| Метод | Тестовый случай | Результат | Интерпретация |
|---|---|---|---|
| `Update2` | Корректный вызов с `flags = 0` и пустым `args` | Операция выполнена успешно | Метод принимает корректные служебные параметры |
| `Update2` | Строковое значение вместо числового `flags` | Ошибка разбора параметра типа `u` | Ошибка выявляется на уровне сигнатуры аргумента |
| `Update2` | Неизвестный ключ `unknown-key` в `args` | Ошибка `Unsupported argument` | Выполняется проверка дополнительных аргументов метода |

## Сводная таблица результатов

| Направление проверки | Основной результат |
|---|---|
| Авторизация | Для `root` все действия разрешены, для обычного пользователя чувствительные операции требуют Polkit-аутентификации |
| Доступ к секретам | `GetSettings` не раскрывает пароль, `GetSecrets` требует соответствующих полномочий |
| Создание профилей | `AddConnection` принимает корректную структуру и отклоняет некорректные свойства, типы и значения |
| Изменение профилей | `Update` отклоняет некорректную конфигурацию без частичного применения |
| Служебные параметры `Update2` | Метод проверяет тип флагов и допустимость дополнительных аргументов |

## Очистка тестовой среды

После завершения эксперимента рекомендуется удалить тестовые профили.

```bash
nmcli connection delete nm-dbus-secret-test 2>/dev/null || true
nmcli connection delete nm-dbus-update-test-renamed 2>/dev/null || true
nmcli connection delete nm-dbus-update2-valid 2>/dev/null || true
nmcli connection delete nm-dbus-valid-dbus 2>/dev/null || true
nmcli connection delete nm-dbus-missing-type 2>/dev/null || true
nmcli connection delete nm-dbus-unknown-property 2>/dev/null || true
nmcli connection delete nm-dbus-bad-type 2>/dev/null || true
nmcli connection delete nm-dbus-invalid-vlan 2>/dev/null || true
nmcli connection delete nm-dbus-invalid-uuid 2>/dev/null || true
nmcli connection delete nm-dbus-invalid-ipv4-method 2>/dev/null || true
```

## Итоговый вывод

Проведенное исследование показало, что D-Bus API NetworkManager использует многоуровневую модель защиты. Авторизация действий зависит от субъекта доступа и политики Polkit, секреты профилей не раскрываются через обычное чтение настроек, а входные данные при создании и изменении профилей проходят проверку структуры, типов, допустимых свойств и семантических диапазонов.

Полученные результаты подтверждают, что безопасность взаимодействия с NetworkManager через D-Bus обеспечивается совместной работой трех уровней: типизированного D-Bus вызова, Polkit-авторизации и прикладной валидации внутри NetworkManager.
