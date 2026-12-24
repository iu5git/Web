# Методические указания по выполнению лабораторной работы №3

## Тема: Разработка REST API веб-сервиса для интернет-магазина на FastAPI

### Оглавление

1. [Введение](#1-введение)
2. [Что такое API и REST](#2-что-такое-api-и-rest)
3. [Чистая архитектура](#3-чистая-архитектура)
4. [Git Flow](#4-git-flow)
5. [Создание базового API](#5-создание-базового-api)
   - [Настройка окружения](#51-настройка-окружения)
   - [Модели и миграции](#52-модели-и-миграции)
   - [Singleton и бизнес-логика](#53-singleton-и-бизнес-логика)
   - [Сериализация и десериализация данных](#54-сериализация-и-десериализация-данных)
   - [Репозиторий и сервис](#55-репозиторий-и-сервис)
   - [Обработчики REST API](#56-обработчики-rest-api)
6. [Добавление изображения и видео](#6-добавление-изображения-и-видео)
7. [Вложенная сериализация и лайки](#7-вложенная-сериализация-и-лайки)
8. [Итоговая структура проекта](#8-итоговая-структура-проекта)

---

## 1. Введение

В предыдущих работах мы подключили PostgreSQL и вывели данные на HTML-страницы. Теперь реализуем **REST API**, которым в следующих работах воспользуется клиентское приложение. В примере услуга — карточка товара интернет-магазина. Два поля предметной области — цена в целых рублях и количество единиц на складе.

#### На практике же вы выбираете свою тему!!!

В примерах используются условные имена моделей, модулей и маршрутов интернет-магазина. Подставьте названия из своей предметной области и примените изменения к своему проекту.

Выполним работу в три этапа: создадим базовый API, добавим загрузку изображения и видео и расширим сериализацию карточек данными о лайках. Текущий пользователь задаётся через singleton.

---

## 2. Что такое API и REST

### 2.1 API (Application Programming Interface)
**API** — это набор правил и инструментов для взаимодействия программных компонентов. В контексте веб-разработки, API определяет способ, которым клиентские приложения могут взаимодействовать с сервером.

### 2.2 REST (Representational State Transfer)
**REST** — архитектурный стиль для распределенных систем, основанный на следующих принципах:

1. **Клиент-серверная архитектура** — разделение клиента и сервера
2. **Отсутствие состояния** — каждый запрос содержит всю необходимую информацию
3. **Кэширование** — ответы могут быть кэшированы
4. **Единообразие интерфейса** — стандартные HTTP-методы и форматы данных
5. **Слоистая система** — система может состоять из нескольких слоев

---
### 2.3 HTTP-методы в REST API:

| Метод   | Описание                     | Пример использования           |
|---------|------------------------------|--------------------------------|
| **GET**    | Получение ресурса            | `GET /api/products`            |
| **POST**   | Создание нового ресурса      | `POST /api/products`           |
| **PUT**    | Полное обновление ресурса    | `PUT /api/products/1`          |
| **DELETE** | Удаление ресурса             | `DELETE /api/products/1`       |
| **PATCH**  | Частичное обновление ресурса | `PATCH /api/products/1`        |

---

### 2.4 Форматы данных
В REST API данные передаются в формате **JSON** (JavaScript Object Notation):

```json
{
  "id": 1,
  "name": "Ноутбук ASUS VivoBook",
  "price": 54999,
  "category": "Электроника",
  "inStock": true
}
```

---

## 3. Чистая архитектура

По мере развития продукта меняются требования, способы хранения данных и интерфейсы. Чистая архитектура упрощает сопровождение на всём жизненном цикле продукта. Разделение ответственности помогает локализовать изменения и проверить их по отдельности. Например, правило создания карточки можно изменить в сервисе, а реализацию загрузки файлов — в адаптере хранилища.

Веб-сервис разделён на слои. Схема показывает, как обрабатывается HTTP-запрос к каталогу.

```text
                   HTTP-запрос
                       │
┌──────────────────────▼──────────────────────┐
│              Роутер (APIRouter)             │◄──► Схемы Pydantic
│       @product_router.get("/products")      │     Валидация запроса и сериализация ответа
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│           Сервис (ProductService)           │ ← Бизнес-правила
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│       Репозиторий (ProductRepository)       │ ← Запросы к PostgreSQL
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│              Модели SQLAlchemy              │ ← Таблицы products, users и likes
└─────────────────────────────────────────────┘
```

- **Роутер** принимает HTTP-запрос, проверяет входные данные через Pydantic и переводит результат сервиса в HTTP-ответ.
- **Сервис** отвечает за бизнес-правила. Например, при добавлении товара он связывает карточку с создателем и фиксирует транзакцию.
- **Репозиторий и адаптер хранилища** выполняют технические операции. Репозиторий строит запросы SQLAlchemy, а адаптер загружает файлы в SILO.

Главное правило — зависимости направлены к бизнес-логике. В примерах ЛР3 сервис напрямую использует репозиторий SQLAlchemy. При более строгом разделении сервис зависит от интерфейса репозитория, а конкретную реализацию подставляет внешняя конфигурация приложения. Тогда бизнес-правила можно проверить с тестовым репозиторием без PostgreSQL.

---

## 4. Git Flow

Git Flow задаёт роли веток. В классическом варианте `main` хранит стабильные версии, `develop` объединяет разработки, а ветки `feature/...` выделяют отдельные задачи. Для лабораторных работ используем упрощённую схему. Каждая работа получает собственную ветку с названием по предметной области и начинается от готовой предыдущей работы.

Сравнение соседних веток показывает вклад каждой лабораторной и помогает найти этап, на котором появилась ошибка.

Подставьте в команды название своей ветки ЛР2 и выбранное название ветки ЛР3.

```bash
git switch "<ветка ЛР2>"
git switch -c "<ветка ЛР3>"
```

### 4.1. Сообщения коммитов

Предлагаем начинать сообщение коммита с отметки о типе изменения, а дальше коротко указывать, что именно изменилось. Такой формат помогает просматривать историю в `git log --oneline`.

| Отметка | Когда использовать | Пример сообщения |
|---------|-------------------|------------------|
| `(+)` | Добавление новой возможности | `(+) Add catalog REST routes` |
| `(*)` | Исправление ошибки или изменение существующего поведения | `(*) Fix product price filtering` |
| `(~)` | Рефакторинг с сохранением поведения | `(~) Move product queries to the repository` |
| `(-)` | Удаление возможности или устаревшего кода | `(-) Remove the obsolete catalog route` |

Объединяйте в коммите изменения, связанные одной задачей. Параметр `-p` позволяет выбрать фрагменты изменений в отслеживаемых файлах. Новые файлы добавляйте через `git add <путь>`.

```bash
git status
git add -p
git commit -m "(+) Add catalog REST routes"
git push -u origin "<ветка ЛР3>"
```

Для показа используйте ветку ЛР3, а для следующей лабораторной создайте ветку от её завершённого состояния.

---

## 5. Создание базового API

### 5.1. Настройка окружения

Продолжим работу с проектом из ЛР2. Веб-сервис будет работать с PostgreSQL через SQLAlchemy. Используем асинхронный драйвер `asyncpg`, библиотеку Pydantic для сериализации и FastAPI для HTTP-маршрутов.

В корне проекта запустите PostgreSQL через Docker:

```bash
docker compose up -d postgres
docker compose ps
```

Перейдите в каталог `app`, активируйте виртуальное окружение и установите зависимости проекта:

```bash
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

В файле `app/.env` укажите параметры подключения к PostgreSQL в соответствии с `docker-compose.yml`. В `app/core/config.py` считайте их через `Settings`. Строка подключения имеет вид `postgresql+asyncpg://user:password@host:port/database`.

В `app/db/session.py` используйте асинхронную сессию SQLAlchemy с параметром `expire_on_commit=False`, чтобы после фиксации транзакции сервис мог читать поля сохранённого объекта.

```python
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine

from core.config import settings


engine = create_async_engine(settings.DATABASE_URL)
async_session_maker = async_sessionmaker(engine, expire_on_commit=False)


async def get_db():
    async with async_session_maker() as session:
        yield session
```

### 5.2. Модели и миграции

Опишем карточку товара. На первом этапе в ней есть название, описание, цена в целых рублях, количество товара на складе и идентификатор создателя.

| Таблица | Поля |
|---------|------|
| `users` | `id`, `username` |
| `products` | `id`, `name`, `description`, `price`, `stock_quantity`, `creator_id` |

`products.creator_id` ссылается на `users.id`. В `app/models/user.py` опишем модель пользователя с помощью SQLAlchemy.

```python
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column

from db.base import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)
```

В `app/models/product.py` опишем модель товара.

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column

from db.base import Base


class Product(Base):
    __tablename__ = "products"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    description: Mapped[str] = mapped_column(String(500))
    price: Mapped[int]
    stock_quantity: Mapped[int]
    creator_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
```

Для обновления схемы из ЛР2 используем Alembic. Подключите модели в `app/alembic/env.py` и передайте `Base.metadata` в `target_metadata`. После изменения моделей создайте ревизию, проверьте сгенерированные операции и примените её.

```bash
alembic revision --autogenerate -m "Update product model"
alembic upgrade head
```

Для дальнейших запросов будем использовать ранее добавленные товары. В примере это настольная лампа и кресло.

### 5.3. Singleton и бизнес-логика

**Singleton («Одиночка»)** — порождающий паттерн проектирования. Он гарантирует, что в приложении используется один экземпляр класса, и предоставляет общую точку доступа к нему. В `app/core/singleton.py` создадим класс `Creator`. Его идентификатор должен соответствовать существующей записи пользователя в PostgreSQL.

```python
class Creator:
    _instance: "Creator | None" = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._id = 1
        return cls._instance

    @property
    def id(self) -> int:
        return self._id


def get_creator() -> Creator:
    return Creator()
```

Singleton позволяет заранее отделить определение текущего пользователя от бизнес-логики. Обработчики получают фиксированный ID через `get_creator()` и передают его сервисам аргументом. Когда появится аутентификация, обработчики смогут получать ID пользователя из сессии каждого запроса. Для этого достаточно заменить источник идентификатора, сохранив интерфейсы сервисов и их бизнес-правила.

### 5.4. Сериализация и десериализация данных

Опишем в `app/schemas/product.py` схемы входных и выходных данных. При создании карточки клиент передаёт объект `ProductCreate`. ID карточки генерирует PostgreSQL, а создателя определяет сервер. Параметр `from_attributes=True` позволяет Pydantic читать атрибуты объекта SQLAlchemy.

```python
from pydantic import BaseModel, ConfigDict, Field


class ProductCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    description: str = Field(min_length=1, max_length=500)
    price: int = Field(ge=0)
    stock_quantity: int = Field(ge=0)


class ProductOut(ProductCreate):
    model_config = ConfigDict(from_attributes=True)

    id: int
    creator_id: int
```

### 5.5. Репозиторий и сервис

В `app/repositories/product_repo.py` создадим методы для чтения списка, получения карточки по ID и сохранения новой записи. Фильтры `price_min` и `price_max` задают включительные границы цены в рублях.

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from models.product import Product


class ProductRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_all(self, price_min: int | None, price_max: int | None) -> list[Product]:
        stmt = select(Product).order_by(Product.id)
        if price_min is not None:
            stmt = stmt.where(Product.price >= price_min)
        if price_max is not None:
            stmt = stmt.where(Product.price <= price_max)
        result = await self.db.execute(stmt)
        return list(result.scalars().all())

    async def get_by_id(self, product_id: int) -> Product | None:
        return await self.db.get(Product, product_id)

    async def add(self, product: Product) -> Product:
        self.db.add(product)
        await self.db.flush()
        await self.db.refresh(product)
        return product
```

В `app/services/product_service.py` передадим репозиторию сессию базы данных. Сервис отвечает за бизнес-логику создания карточки и фиксирует транзакцию после сохранения.

```python
from sqlalchemy.ext.asyncio import AsyncSession

from models.product import Product
from repositories.product_repo import ProductRepository
from schemas.product import ProductCreate


class ProductService:
    def __init__(self, db: AsyncSession):
        self.db = db
        self.products = ProductRepository(db)

    async def get_all(self, price_min: int | None, price_max: int | None) -> list[Product]:
        return await self.products.get_all(price_min, price_max)

    async def get_by_id(self, product_id: int) -> Product | None:
        return await self.products.get_by_id(product_id)

    async def create(self, payload: ProductCreate, creator_id: int) -> Product:
        product = Product(**payload.model_dump(), creator_id=creator_id)
        await self.products.add(product)
        await self.db.commit()
        return product
```

### 5.6. Обработчики REST API

В `app/api/v1/product_router.py` воспользуемся `Depends`, чтобы передать сервису сессию SQLAlchemy. Объект `APIRouter` задаёт префикс маршрутов каталога.

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from core.singleton import get_creator
from db.session import get_db
from schemas.product import ProductCreate, ProductOut
from services.product_service import ProductService


product_router = APIRouter(prefix="/products")


def get_product_service(
    db: Annotated[AsyncSession, Depends(get_db)]
) -> ProductService:
    return ProductService(db)


ProductServiceDep = Annotated[ProductService, Depends(get_product_service)]
```

В `app/api/api_router.py` подключите роутер каталога к общему роутеру приложения с префиксом `/api`.

```python
from fastapi import APIRouter

from api.v1.product_router import product_router


api_router = APIRouter(prefix="/api")
api_router.include_router(product_router)
```

Точкой входа в приложение является `app/main.py`. В этом файле создаётся экземпляр FastAPI и регистрируется `api_router` через `app.include_router(api_router)`. В примерах приложение работает на порту 8003.

Создайте в Postman коллекцию и добавьте переменную `base_url` со значением `http://127.0.0.1:8003`. По мере добавления HTTP-методов будем проверять их в Postman.

**GET запрос списка товаров с фильтрацией по цене**

```python
@product_router.get("", response_model=list[ProductOut])
async def get_products(
    service: ProductServiceDep,
    price_min: int | None = None,
    price_max: int | None = None,
):
    return await service.get_all(price_min, price_max)
```

В Postman отправьте `GET {{base_url}}/api/products?price_min=200&price_max=1500`. Во вкладке **Params** укажите `price_min=200` и `price_max=1500`. Ожидается ответ `200 OK` с массивом товаров в заданном диапазоне цен.

На рисунке показан результат повторной проверки после расширения сериализации в разделе 7. В диапазон 200–1500 рублей попала настольная лампа стоимостью 300 рублей.

![GET запрос списка товаров с фильтрацией по цене в Postman](assets/1.png)

**GET запрос одной карточки**

```python
@product_router.get("/{product_id}", response_model=ProductOut)
async def get_product(service: ProductServiceDep, product_id: int):
    product = await service.get_by_id(product_id)
    if product is None:
        raise HTTPException(status_code=404, detail="Карточка не найдена")
    return product
```

Отправьте `GET {{base_url}}/api/products/1`. Ожидается `200 OK` с полями настольной лампы. При запросе отсутствующего ID сервер возвращает `404 Not Found`.

![GET запрос одной карточки в Postman](assets/2.png)

**POST запрос добавления карточки**

```python
@product_router.post("", response_model=ProductOut, status_code=201)
async def create_product(service: ProductServiceDep, payload: ProductCreate):
    return await service.create(payload, get_creator().id)
```

Отправьте `POST {{base_url}}/api/products`. Во вкладке **Body → raw → JSON** передайте следующие данные:

```json
{
  "name": "Напольная лампа",
  "description": "Светильник для гостиной",
  "price": 1200,
  "stock_quantity": 8
}
```

Ожидается `201 Created` с идентификатором новой карточки. Проверка этого же POST-маршрута после добавления полей фото и видео приведена в разделе 6.5.

![Результат создания карточки после расширения POST-запроса на втором этапе](assets/3.png)

---

## 6. Добавление изображения и видео

### 6.1. Подключение SILO

**SILO** — объектное хранилище с S3 API. Изображения и видео хранятся в бакете `media`, а в таблице `products` сохраняются URL файлов.

В корне проекта добавьте сервис `silo` в раздел `services` файла `docker-compose.yml`. В верхнеуровневый раздел `volumes` добавьте том `silo-data`.

```yaml
services:
  silo:
    image: docker.io/pgsty/silo:RELEASE.2026-12-07T07-00-00Z
    command: ["server", "--config", "/etc/silo/server.yaml"]
    ports:
      - "127.0.0.1:9090:9000"
      - "127.0.0.1:9091:9001"
    volumes:
      - silo-data:/data
      - ./silo.yaml:/etc/silo/server.yaml:ro

volumes:
  silo-data:
```

Создайте рядом с `docker-compose.yml` файл `silo.yaml` с параметрами хранилища. Задайте свои учётные данные.

```yaml
version: v2
address: ":9000"
console-address: ":9001"
rootUser: "silo-admin"
rootPassword: "<пароль>"
pools:
  - args: ["/data"]
```

В SILO необходимо организовать бакет `media` со следующей структурой объектов:

```text
media/
└── products/
    ├── images/
    └── videos/
```

Приложению требуется доступ на чтение и запись объектов, а клиенту — доступ на скачивание файлов каталога по прямым ссылкам. Для работы через S3 API добавьте в `app/requirements.txt` зависимость `boto3`. Для загрузки формы FastAPI использует `python-multipart`. В `app/.env` укажите параметры доступа приложения к хранилищу:

```dotenv
SILO_ENDPOINT=http://127.0.0.1:9090
SILO_PUBLIC_URL=http://127.0.0.1:9090
SILO_ACCESS_KEY=<ключ доступа>
SILO_SECRET_KEY=<секретный ключ>
SILO_BUCKET=media
```

В классе `Settings` в `app/core/config.py` добавьте поля конфигурации хранилища:

```python
SILO_ENDPOINT: str
SILO_PUBLIC_URL: str
SILO_ACCESS_KEY: str
SILO_SECRET_KEY: str
SILO_BUCKET: str = "media"
```

`SILO_ENDPOINT` задаёт адрес для обращений сервера к хранилищу, а `SILO_PUBLIC_URL` — адрес, по которому клиент получает файлы.

### 6.2. Изменение модели и подключение хранилища

Добавим в модель `Product` столбцы `image_url` и `video_url`. До загрузки файлов они могут содержать `NULL`.

```python
image_url: Mapped[str | None] = mapped_column(String(1000), nullable=True)
video_url: Mapped[str | None] = mapped_column(String(1000), nullable=True)
```

Для черновика цена и остаток пока неизвестны. В модели SQLAlchemy укажите для этих полей тип `Mapped[int | None]`. Создайте соответствующую миграцию Alembic и примените её:

```bash
alembic revision --autogenerate -m "Add product media fields"
alembic upgrade head
```

В `app/schemas/product.py` опишем входную схему черновика и расширим выходную схему:

```python
class ProductDraftCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    description: str = Field(min_length=1, max_length=500)


class ProductImageOut(ProductOut):
    price: int | None = None
    stock_quantity: int | None = None
    image_url: str | None
    video_url: str | None
```

В `app/storage/silo.py` создадим клиент S3. Параметр `endpoint_url` направляет запросы в SILO. Для прямой ссылки используем адрес, доступный клиенту.

```python
import boto3
from botocore.config import Config

from core.config import settings


BUCKET = settings.SILO_BUCKET
PUBLIC_URL = settings.SILO_PUBLIC_URL.rstrip("/")
silo_client = boto3.client(
    "s3",
    endpoint_url=settings.SILO_ENDPOINT,
    aws_access_key_id=settings.SILO_ACCESS_KEY,
    aws_secret_access_key=settings.SILO_SECRET_KEY,
    region_name="us-east-1",
    config=Config(signature_version="s3v4", s3={"addressing_style": "path"}),
)
```

### 6.3. Функция добавления файла

В `app/storage/service.py` создадим функцию, которая принимает `UploadFile`, проверяет расширение файла и сохраняет объект в бакете. Имя генерируется с помощью UUID с сохранением расширения. Синхронный вызов `put_object` выполняем в пуле потоков.

```python
from pathlib import PurePath
from uuid import uuid4

from fastapi import UploadFile
from starlette.concurrency import run_in_threadpool

from storage.silo import BUCKET, PUBLIC_URL, silo_client


async def upload_file(file: UploadFile, folder: str, content_types: dict[str, str]) -> str:
    extension = PurePath(file.filename or "").suffix.lower()
    if extension not in content_types:
        raise ValueError("Недопустимый формат файла")
    data = await file.read()
    if not data:
        raise ValueError("Пустой файл")

    object_name = f"products/{folder}/{uuid4().hex}{extension}"
    await run_in_threadpool(
        silo_client.put_object,
        Bucket=BUCKET,
        Key=object_name,
        Body=data,
        ContentType=content_types[extension],
    )
    return f"{PUBLIC_URL}/{BUCKET}/{object_name}"
```

В `app/services/product_service.py` изменим метод `create()`. Он будет принимать `ProductDraftCreate`, ID создателя и два объекта `UploadFile`. Вызовите `upload_file()` для изображения (папка `images`, расширения PNG и JPEG) и короткого видео (папка `videos`, расширение MP4). Сохраните оба URL в новой карточке. При ошибке загрузки второго файла или записи в БД выполните откат транзакции и удалите уже загруженные объекты с помощью `delete_object()` из клиента S3.

### 6.4. POST запрос создания карточки с изображением и видео

Изменим обработчик `POST /api/products`. Теперь поля карточки, изображение и видео передаются в одной форме `multipart/form-data`. Импортируйте `Form`, `File` и `UploadFile` из FastAPI и новые схемы из `schemas.product`.

```python
@product_router.post("", response_model=ProductImageOut, status_code=201)
async def create_product_with_image(
    service: ProductServiceDep,
    name: Annotated[str, Form(min_length=1, max_length=100)],
    description: Annotated[str, Form(min_length=1, max_length=500)],
    image: Annotated[UploadFile, File()],
    video: Annotated[UploadFile, File()],
):
    payload = ProductDraftCreate(name=name, description=description)
    try:
        return await service.create(payload, get_creator().id, image, video)
    except ValueError as exc:
        raise HTTPException(status_code=422, detail=str(exc)) from exc
```

В GET маршрутах расширьте выходную схему до `ProductImageOut`.

### 6.5. Проверка загрузки

После изменения моделей и маршрута отправьте в Postman `POST {{base_url}}/api/products`. Во вкладке **Body → form-data** заполните форму:

| Key | Type | Value |
|-----|------|-------|
| name | Text | Напольная лампа |
| description | Text | Продающее описание напольной лампы |
| image | File | Изображение PNG или JPEG |
| video | File | Короткое видео MP4 |

Сохраните ID новой карточки в переменной `product_id` для последующих запросов.

Запрос выполнен со статусом `201 Created`. В примере новой карточке присвоен ID 3, а в полях `image_url` и `video_url` возвращаются URL загруженных объектов. Значения `price` и `stock_quantity` равны `null`.

![Загрузка изображения и видео через multipart/form-data в Postman](assets/3.png)

Откройте веб-консоль SILO и бакет `media`. В каталогах `products/images` и `products/videos` находятся два загруженных объекта. Их имена совпадают с именами в URL ответа.

![Загруженная фотография в бакете SILO](assets/4.png)

![Загруженное видео в бакете SILO](assets/5.png)

---

## 7. Вложенная сериализация и лайки

### 7.1. Модель лайка

Вложенная сериализация используется, когда при чтении карточки клиенту нужны связанные с ней данные. Для каталога будем вычислять общее количество лайков. При чтении одной карточки дополнительно вернём массив идентификаторов пользователей, поставивших лайк.

В `app/models/like.py` создадим модель, связывающую пользователей и товары через таблицу `likes`. У лайка собственный первичный ключ `id` и два внешних ключа `user_id` и `product_id`. Ограничение уникальности на пару внешних ключей допускает один лайк от одного пользователя на товар.

```python
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, UniqueConstraint, func
from sqlalchemy.orm import Mapped, mapped_column

from db.base import Base


class Like(Base):
    __tablename__ = "likes"
    __table_args__ = (
        UniqueConstraint("user_id", "product_id", name="uq_likes_user_product"),
    )

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    product_id: Mapped[int] = mapped_column(ForeignKey("products.id"))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
```

Подключите модель в `app/alembic/env.py` и выполните миграцию схемы:

```bash
alembic revision --autogenerate -m "Add likes"
alembic upgrade head
```

### 7.2. Получение связанных данных

В `app/schemas/product.py` расширим схему ответа. Для списка карточек добавим `likes_count`. Для отдельной карточки добавим `liked_user_ids` с целочисленными идентификаторами.

```python
class ProductListItem(ProductImageOut):
    likes_count: int = 0


class ProductDetail(ProductListItem):
    liked_user_ids: list[int] = Field(default_factory=list)
```

В `app/repositories/like_repo.py` в классе `LikeRepository` реализуем получение количества лайков группировкой по `product_id` и получение идентификаторов пользователей для конкретного товара:

```python
async def get_counts(self, product_ids: list[int]) -> dict[int, int]:
    stmt = (
        select(Like.product_id, func.count(Like.id))
        .where(Like.product_id.in_(product_ids))
        .group_by(Like.product_id)
    )
    result = await self.db.execute(stmt)
    return dict(result.tuples().all())


async def get_user_ids(self, product_id: int) -> list[int]:
    stmt = (
        select(Like.user_id)
        .where(Like.product_id == product_id)
        .order_by(Like.user_id)
    )
    result = await self.db.execute(stmt)
    return list(result.scalars().all())
```

В сервисе сформируем объекты выходных схем. Счётчик для отдельной карточки получим из того же массива, который возвращается клиенту.

```python
async def get_all(self, price_min: int | None, price_max: int | None) -> list[ProductListItem]:
    products = await self.products.get_all(price_min, price_max)
    counts = await self.likes.get_counts([product.id for product in products])
    return [
        ProductListItem.model_validate(product).model_copy(
            update={"likes_count": counts.get(product.id, 0)}
        )
        for product in products
    ]


async def get_by_id(self, product_id: int) -> ProductDetail | None:
    product = await self.products.get_by_id(product_id)
    if product is None:
        return None

    user_ids = await self.likes.get_user_ids(product_id)
    return ProductDetail.model_validate(product).model_copy(
        update={"likes_count": len(user_ids), "liked_user_ids": user_ids}
    )
```

В конструкторе `ProductService` добавьте `self.likes = LikeRepository(db)`. Для `GET /api/products` задайте `response_model=list[ProductListItem]`, а для `GET /api/products/{product_id}` — `response_model=ProductDetail`.

### 7.3. Добавление и отмена лайка

Метод `POST /api/products/{product_id}/like` принимает JSON с полем `action`. Значение `1` добавляет лайк, значение `0` отменяет его. Идентификатор пользователя определяется через singleton.

```python
from datetime import datetime
from typing import Literal


class ProductLike(BaseModel):
    action: Literal[0, 1]


class LikeOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    user_id: int
    product_id: int
    created_at: datetime
```

При добавлении используем ограничение `uq_likes_user_product`. Повторный запрос возвращает существующую запись лайка.

```python
from sqlalchemy.dialects.postgresql import insert


async def add(self, user_id: int, product_id: int) -> Like:
    stmt = insert(Like).values(user_id=user_id, product_id=product_id)
    stmt = stmt.on_conflict_do_update(
        constraint="uq_likes_user_product",
        set_={"product_id": stmt.excluded.product_id},
    ).returning(Like)
    result = await self.db.execute(stmt)
    return result.scalar_one()
```

При отмене удалите лайк по `user_id` и `product_id`. В обоих случаях сервис сначала проверяет наличие карточки и после изменения выполняет `commit()`. Обработчик возвращает `200 OK` для установки лайка, `204 No Content` для отмены и `404 Not Found` для отсутствующей карточки.

### 7.4. Проверка связанных данных в Postman

Отправьте `POST {{base_url}}/api/products/{{product_id}}/like` с JSON:

```json
{
  "action": 1
}
```

Запрос выполнен со статусом `200 OK`. В ответе идентификатор лайка равен 1, идентификатор пользователя равен 1, идентификатор товара равен 3.

![Установка лайка в Postman](assets/6.png)

Отправьте `GET {{base_url}}/api/products/{{product_id}}`. В JSON появятся поле `likes_count` и вложенный массив `liked_user_ids`. В показанном ответе массив содержит ID пользователя `1`, поставившего лайк, а количество лайков равно `1`.

![Получение карточки с количеством лайков и массивом ID пользователей](assets/7.png)

Повторите запрос списка с фильтрацией `GET {{base_url}}/api/products?price_min=200&price_max=1500`. У каждой возвращённой карточки есть поле `likes_count`. В примере настольная лампа стоимостью 300 рублей имеет 0 лайков. Карточка с ID 3, для которой цена ещё не заполнена, будет доступна в общем списке без границ цены и при отдельном запросе по ID.

![Получение списка карточек с количеством лайков](assets/1.png)

Для отмены отправьте тот же POST запрос с `{"action": 0}` и повторите запрос карточки. Счётчик уменьшится, а идентификатор пользователя исчезнет из массива.

---

## 8. Итоговая структура проекта

```text
.
├── docker-compose.yml
├── silo.yaml
└── app/
    ├── alembic/
    │   ├── env.py
    │   └── versions/
    ├── alembic.ini
    ├── api/
    │   ├── api_router.py
    │   └── v1/
    │       └── product_router.py
    ├── core/
    │   ├── config.py
    │   └── singleton.py
    ├── db/
    │   ├── base.py
    │   └── session.py
    ├── models/
    │   ├── user.py
    │   ├── product.py
    │   └── like.py
    ├── repositories/
    │   ├── product_repo.py
    │   └── like_repo.py
    ├── schemas/
    │   └── product.py
    ├── services/
    │   └── product_service.py
    ├── storage/
    │   ├── silo.py
    │   └── service.py
    ├── main.py
    └── requirements.txt
```

### Результат выполненной работы

1. Создан базовый REST API каталога товаров с фильтрацией по цене, получением отдельной карточки и добавлением новой карточки.
2. Подключено объектное хранилище SILO. Изображение и видео загружаются при создании карточки, а их URL сохраняются в PostgreSQL.
3. Реализованы установка и отмена лайка, подсчёт количества лайков в каталоге и выдача массива идентификаторов пользователей при вложенной сериализации карточки.
