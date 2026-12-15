# Руководство: Развертывание RustFS (S3-совместимое объектное хранилище)

[Документация RustFS](https://docs.rustfs.com/en)

**RustFS** - это S3-совместимое объектное хранилище, написанное на Rust. Быстрая и лёгкая альтернатива MinIO/Silo для локальной разработки и лабораторных работ.
#### Чем RustFS лучше Silo?  
Это более молодой проект, релиз состоялся в 2026, но в отличии от заброшенного MinIO, динамика развития куда более многообещающая. \
Хранилище написано на Rust, а не на Go, так что отсутствует garbage collector, что мог бы заморозить свою работу хралища на время очистки мусора и заставить нас подождать, это делает RustFS предпочтительным выбором для нагруженных систем. \
Также RustFS показывает бо́льшую производительность при работе с мелкими файлами.

---

## 1. Запуск RustFS через Docker Compose

Создайте (или дополните) файл `docker-compose.yml` в корне вашего проекта:

```yaml
services:
  rustfs:
    container_name: rustfs_storage
    image: rustfs/rustfs:latest
    ports:
      - "9000:9000" # S3 API
      - "9001:9001" # Веб-консоль управления
    environment:
      RUSTFS_ACCESS_KEY: root
      RUSTFS_SECRET_KEY: rootpassword
      RUSTFS_ADDRESS: ":9000"
      RUSTFS_CONSOLE_ADDRESS: ":9001"
    volumes:
      - rustfs-data:/data
    command: /data

volumes:
  rustfs-data: # Обязательно именованный volume, иначе будем терять данные при каждом --build
```

Запустите контейнер командой:

```bash
docker compose up -d
```

После старта будут доступны два порта:
* `http://localhost:9000` — адрес S3 API (для бэкенда и прямых ссылок на файлы).
* `http://localhost:9001` — веб-интерфейс (Console) RustFS.

---

## 2. Создание бакета и настройка публичного доступа

По умолчанию все создаваемые бакеты приватны. Для лабораторных работ требуется сделать бакет публичным на чтение.

### Способ 1: Настройка через GUI (веб-консоль)

1. Откройте в браузере консоль управления: [`http://localhost:9001`](http://localhost:9001).
2. Авторизуйтесь:
   * **Username:** `root`
   * **Password:** `rootpassword`
   Попадём на главный экран:
   ![alt text](./img/main-page.png)
3. Справа сверху кликнем на "Создать бакет", введём название и подтвердим создание. 
4. Бакет отобразился в списке, перейдём в его настройки
![alt text](./img/where-is-settings.png)
5. Справа от "политики доступа" нажимаем редактировать и в диалоговом окне выбираем публичную политику ![alt text](./img/policy-change.png)

### Способ 2: Настройка через CLI

Внутри Docker-образа `rustfs/rustfs` предустановлен консольный клиент `mc` (MinIO client, совместимый с S3 API), потому можем просто пробросить команду в контейнер и воспользоваться им

1. **Создание псевдонима подключения:**

   ```bash
   docker exec -it rustfs_storage mc alias set myrustfs http://localhost:9000 root rootpassword
   ```

2. **Создание бакета:**

   ```bash
   docker exec -it rustfs_storage mc mb myrustfs/media
   ```

3. **Открытие публичного доступа на чтение:**

   ```bash
   docker exec -it rustfs_storage mc anonymous set public myrustfs/media
   ```

---

## 3. Загрузка файлов и проверка ссылок

1. Перейдём на [`http://localhost:9001`](http://localhost:9001), откроем бакет `media`, нажмите **Upload** и загрузите изображения/видео.
2. Получится такая ссылка на файл:

   ```text
   http://localhost:9000/<имя-бакета>/<имя_файла>.<расширение>
   ```

   Например:
   ```text
   http://localhost:9000/media/car.jpg
   http://localhost:9000/media/preview.mp4
   ```
Убедимся, что файл доступен
![Изображение доступно](./img/upload-result.png)

### Можно ли загрузить через CLI?
Конечно можно, но mc, как сервер RustFS, лежит в docker контейнере, потому нам придётся сначала положить наш файл внутрь \
<img src="img/where-is-settings.png" alt="Как оно на самом деле" width="70%">

1. Перемещаем файл внутрь
```bash
docker cp ./report.csv rustfs_storage:/tmp/report.csv
```
2. Копируем в бакет через mc
```bash
docker exec rustfs_storage mc cp /tmp/report.csv local/media/
```
3. Убираем за собой
```bash
docker exec rustfs_storage rm -rf /tmp/report.csv /tmp/upload
```