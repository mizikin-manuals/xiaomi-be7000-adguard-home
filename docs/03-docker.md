# 03. Подготовка Docker и накопителя

[К оглавлению](../README.md) · [Назад: архитектура](02-architecture.md) · [Далее: установка](04-installation.md)

## 1. Проверка среды

В испытаниях Docker был установлен штатным способом ранее и управляется через SimpleDocker. В Mi Home убедитесь, что Docker активен и внешний накопитель доступен. Откройте локальную панель SimpleDocker (в испытанном случае `http://192.168.31.1:9001/`) и её консоль. Если панель недоступна, не продолжайте установку. Точные шаги первоначальной установки Docker/SimpleDocker в разных редакциях Mi Home не подтверждены данным руководством.

```sh
docker version
docker info --format 'Architecture={{.Architecture}} DockerRootDir={{.DockerRootDir}} Drivers={{json .Plugins.Network}}'
docker ps -a
docker network ls
docker network inspect bridge
```

Ожидаются Linux/aarch64, работоспособные `bridge` и `macvlan`, штатный Docker Root Dir на накопителе. Если форматированный вывод не поддерживается, используйте `docker info`. Не публикуйте полный вывод: он может содержать идентификаторы и параметры сети.

## 2. Диагностический образ

В испытаниях использовался `alpine:3.23`. Если его нет, скачайте, пока работает штатный DNS:

```sh
docker pull alpine:3.23
docker image inspect alpine:3.23 --format '{{.Os}}/{{.Architecture}}'
```

Ожидается `linux/arm64`. Далее в диагностических командах применяется `--pull never`, чтобы не загружать образ при каждом измерении. Если `pull` недоступен, не меняйте DNS всей сети ради загрузки образа: сначала восстановите доступ к Registry либо импортируйте доверенный ARM64-образ штатными средствами.

```sh
docker run --rm --pull never --network host alpine:3.23 sh -c '
  echo "=== INTERFACES ==="
  ip -4 addr show
  echo "=== ROUTES ==="
  ip -4 route show
  echo "=== LISTENERS ==="
  netstat -lntu
  echo "=== MEMORY ==="
  free -m
'
```

Проверить `br-lan`, LAN-адрес, шлюз Docker, занятые порты. На стенде 53 TCP/UDP и 8080 заняты. Хостовая диагностика не меняет сеть. Вывод интерфейсов/маршрутов может содержать публичный IP: не размещайте его в открытом доступе без обезличивания.

В используемом Alpine апплет `httpd` отсутствовал; не рассчитывайте на него как на тестовый HTTP-сервер.

## 3. Подготовка образа AdGuard Home

Испытанная версия: v1.0.0, ARM64. Идентификатор содержимого образа, зафиксированный при развёртывании:

```sh
AGH_IMAGE=adguard/adguardhome@sha256:f00a586f0d1caa74f149340bfb225014960310488ffa838406b89256900a96c2
```

Digest — не пароль. Он нужен для воспроизводимости; ранее образ был получен через `docker pull adguard/adguardhome:latest`, затем закреплён по digest. На новом устройстве рекомендуемый порядок — сначала получить именно испытанный образ, если он доступен и пригоден по безопасности на момент установки:

```sh
docker pull "$AGH_IMAGE"
docker image inspect "$AGH_IMAGE" --format 'OS={{.Os}} Arch={{.Architecture}} User={{json .Config.User}} Digests={{json .RepoDigests}}'
```

Проверить `OS=linux`, `Arch=arm64`, digest. На стенде `Config.User` был пустым (штатный root). Не применять случайный сторонний образ. Если digest недоступен, не подменяйте его молча на `latest`: выберите поддерживаемую официальную версию и повторите проверки, отмечая различия. Перед эксплуатацией сверяйте исправления безопасности по [выпускам AdGuard Home](https://github.com/AdguardTeam/AdGuardHome/releases). Доступность исторического digest в момент чтения и наличие новых исправлений данным руководством не гарантируются.

## 4. Постоянные каталоги на SSD

Из `DockerRootDir` и сведений о накопителе определите фактическую точку монтирования. Например, если DockerRootDir имеет вид `/mnt/usb-XXXX/mi_docker/lib/docker`, предполагаемый корень накопителя — `/mnt/usb-XXXX`; подтвердите его по панели и выводу `df`. Не используйте путь из примера без замены.

```sh
SSD=/mnt/usb-XXXX
```

Задайте переменную с реальным путём. Следующая проверка использует `--mount`, а не `-v`: отсутствующий источник должен привести к ошибке вместо автоматического создания пустого каталога.

```sh
docker run --rm --pull never --network none \
  --mount "type=bind,source=$SSD,target=/disk,readonly" \
  alpine:3.23 sh -c 'df -h /disk; ls -ld /disk /disk/adguard_home 2>/dev/null || true'
```

Убедитесь, что `df` показывает нужный USB-том, а не внутреннюю файловую систему роутера. Если на диске уже есть `adguard_home`, изучите его состояние: не инициализируйте повторно и не перезаписывайте данные. Для чистой установки создайте каталоги:

```sh
docker run --rm --pull never --network none --user 0:0 \
  --mount "type=bind,source=$SSD,target=/disk" \
  alpine:3.23 sh -ec '
    umask 077
    test ! -e /disk/adguard_home
    mkdir -p /disk/adguard_home/conf /disk/adguard_home/work /disk/adguard_home/backups
    chmod 700 /disk/adguard_home /disk/adguard_home/conf /disk/adguard_home/work /disk/adguard_home/backups
    ls -ld /disk/adguard_home /disk/adguard_home/*
  '
```

Структура:

```text
<SSD>/adguard_home/
  conf/       # Настройки и учётные записи
  work/       # Фильтры, журналы и статистика
  backups/    # Локальные резервные копии
```

Это отдельное хранилище AdGuard Home. Не помещайте его в общедоступный сетевой каталог. Не меняйте права или владельцев остальных директорий накопителя. Приведённая проверка отсутствия каталога — защитное дополнение к процедуре первой установки; восстановление существующих данных описано в [разделе 13](13-backup-restore.md).
