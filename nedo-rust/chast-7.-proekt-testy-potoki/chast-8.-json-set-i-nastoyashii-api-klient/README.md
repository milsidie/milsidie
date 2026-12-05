---
icon: globe
---

# Часть 8. JSON, сеть и настоящий API-клиент

До сих пор программы жили в замкнутом мире: считали, хранили, печатали. Настоящие программы общаются с внешним миром — ходят в API, скачивают файлы, отправляют данные. Здесь мы освоим два крейта, без которых не обходится почти ни один сетевой проект: `serde` с `serde_json` и `reqwest`.

Версии на момент написания: `serde` 1.0.229, `serde_json` 1.0.154, `reqwest` 0.13.5, `tokio` 1.54.1, `anyhow` 1.0.105. Цифры со временем сдвинутся, но API, показанный здесь, стабилен.

## Глава 40. serde: структура в JSON и обратно

### 40.1. Установка

{% tabs %}
{% tab title="cargo add" %}
```bash
cargo new json_demo
cd json_demo
cargo add serde --features derive
cargo add serde_json
```
{% endtab %}

{% tab title="Cargo.toml" %}
```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```
{% endtab %}
{% endtabs %}

`serde` — ядро с трейтами `Serialize` и `Deserialize`. `features = ["derive"]` включает макрос, который генерирует реализации. `serde_json` преобразует Rust-значения в JSON и JSON в Rust-значения.

### 40.2. Первая сериализация

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    name: String,
    age: u32,
    email: String,
}

fn main() {
    let user = User {
        name: String::from("Аня"),
        age: 30,
        email: String::from("anya@example.com"),
    };

    let json = serde_json::to_string(&user).unwrap();
    println!("{json}");
    // {"name":"Аня","age":30,"email":"anya@example.com"}

    let pretty = serde_json::to_string_pretty(&user).unwrap();
    println!("{pretty}");
}
```

Компактный вариант — для сети и файлов, он меньше. Красивый — для логов и вывода человеку.

### 40.3. Десериализация

```rust
use serde::Deserialize;

#[derive(Deserialize, Debug)]
struct User {
    name: String,
    age: u32,
    email: String,
}

fn main() {
    let data = r#"
    {
        "name": "Борис",
        "age": 45,
        "email": "boris@example.com"
    }
    "#; // r#"..."# — сырая строка, кавычки внутри экранировать не надо

    let user: User = serde_json::from_str(data).unwrap();
    println!("{user:?}");
}
```

serde проверяет типы за тебя: если `age` придёт строкой, будет ошибка. Неизвестные поля по умолчанию **игнорируются** — API часто возвращает больше, чем тебе нужно. А вот отсутствие обязательного поля — ошибка.

### 40.4. Ошибки обрабатываем по-настоящему

```rust
use serde::Deserialize;

#[derive(Deserialize, Debug)]
struct User { name: String, age: u32, email: String }

fn main() {
    let broken = r#"{ "name": "Аня" }"#;

    match serde_json::from_str::<User>(broken) {
        Ok(user) => println!("Распарсили: {user:?}"),
        Err(e) => println!("Ошибка JSON: {e}"),
    }
    // missing field `age` at line 1 column 18
}
```

В сообщении есть номер строки и колонки. Публичный метод библиотеки обычно возвращает `Result`, чтобы вызывающий код обработал ошибку. Оператор `?` возвращает ошибку вызывающему коду раньше обычного результата. В приложениях часто используют `anyhow`.

## Глава 41. Атрибуты serde

### 41.1. Имена полей

В Rust принято `snake_case`, во многих API — `camelCase`. Один атрибут на структуру решает всю проблему:

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
struct Repo {
    name: String,          // JSON: "name"
    user_id: u64,          // JSON: "userId"

    #[serde(rename = "forkCount")]
    forks: u64,            // JSON: "forkCount"

    #[serde(alias = "oldName")]
    title: String,         // при чтении подойдёт и title, и oldName
}
```

`rename_all` умеет `camelCase`, `snake_case`, `kebab-case`, `PascalCase`, `SCREAMING_SNAKE_CASE`.

### 41.2. Необязательные и лишние поля

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Profile {
    name: String,

    #[serde(default)]
    age: u8,                 // нет в JSON → 0

    phone: Option<String>,   // нет в JSON → None

    #[serde(skip_serializing_if = "Option::is_none")]
    bio: Option<String>,     // None → поле вообще не попадёт в JSON

    #[serde(skip_serializing)]
    password: String,        // читать можно, писать в JSON нельзя
}
```

`Option<String>` **без атрибутов** уже умеет отсутствовать: на выходе `None`, при сериализации — `null`. `skip_serializing_if` меняет `null` на отсутствие поля — это часто требуют API.

`deny_unknown_fields` на структуре включает ошибку на лишние поля:

```rust
#[serde(deny_unknown_fields)]
struct Strict { id: u32 }
```

### 41.3. `flatten` — плоский JSON, вложенная структура

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct Point { x: f64, y: f64 }

#[derive(Serialize, Deserialize)]
struct Shape {
    #[serde(flatten)]
    position: Point,
    color: String,
}

fn main() {
    let s: Shape = serde_json::from_str(r#"{"x":1,"y":2,"color":"red"}"#).unwrap();
    println!("{} {}", s.position.x, s.color);
}
```

### 41.4. Enum в JSON

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
enum Status {
    Active,  // "active"
    Banned,  // "banned"
}

#[derive(Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
enum Event {
    Login { user_id: u64 },                 // {"type":"login","user_id":42}
    Purchase { user_id: u64, amount: f64 }, // {"type":"purchase",...}
    Logout,                                  // {"type":"logout"}
}
```

Второй вариант — самый частый в современных API: поле `type` говорит сервису и клиенту, какой вариант собирать. Потом обычный `match` по событию работает без сюрпризов.

## Глава 42. `Value` и файлы

### 42.1. JSON без структуры

Когда формат заранее неизвестен — исследуешь чужой API или пишешь прокси — работай с `serde_json::Value`:

```rust
use serde_json::json;

fn main() {
    let v = json!({
        "name": "Аня",
        "age": 30,
        "tags": ["rust", "serde"],
        "address": { "city": "Новосибирск" }
    });

    println!("{}", v["name"]);            // "Аня"
    println!("{}", v["address"]["city"]); // "Новосибирск"
    println!("{}", v["tags"][0]);         // "rust"
    println!("{}", v["nothing"]);         // Value::Null

    let age: i64 = v["age"].as_i64().unwrap();
    let city: &str = v["address"]["city"].as_str().unwrap();
    println!("{age} {city}");

    if v["age"].is_number() {
        println!("это число");
    }
}
```

Индексация несуществующего ключа возвращает `Value::Null`, а не панику. Она не отличает отсутствующее поле от JSON `null`; для этого используй `v.get("ключ")`. Приведения — через `as_str`, `as_i64`, `as_u64`, `as_f64`, `as_bool`, `as_array`, `as_object`.

Правило: **структуры**, когда формат известен; **Value**, когда он динамический или ты только разведываешь API.

### 42.2. Файлы без промежуточной строки

```rust
use std::fs::File;
use std::io::BufReader;

use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Config {
    theme: String,
    autosave: bool,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let cfg = Config { theme: "тёмная".into(), autosave: true };

    let mut file = File::create("config.json")?;
    serde_json::to_writer_pretty(&mut file, &cfg)?; // прямо в файл

    let file = File::open("config.json")?;
    let reader = BufReader::new(file);
    let loaded: Config = serde_json::from_reader(reader)?;

    println!("{loaded:?}");
    Ok(())
}
```

Для больших файлов это заметно экономнее памяти: данные не собираются целиком в `String`.

### 42.3. serde — не только JSON

Тот же `#[derive(Serialize, Deserialize)]` работает с разными форматами:

* `toml` 1.2 — конфиги, в том числе `Cargo.toml`;
* `csv` 1.4 — таблицы;
* `bincode` 3.0 — компактный бинарный формат;
* для YAML: старый `serde_yaml` помечен как устаревший, сейчас смотрят в сторону `noyalib`.

Ты описываешь структуру один раз — и она «переводится» на любой формат. Вот за что serde любят.

## Глава 43. reqwest: HTTP-запросы

### 43.1. Два режима

`reqwest` бывает синхронным (`blocking`) и асинхронным. Начнём с синхронного — он понятнее.

```bash
cargo add reqwest --features json,blocking
```

В `reqwest` 0.13 методы `query` и `form` доступны без отдельных фич. Фича `json` добавляет удобный `.json()`, а `blocking` — синхронный клиент. TLS по умолчанию уже включён (`default-tls` входит в дефолтные фичи).

### 43.2. Первый GET

```rust
fn main() -> Result<(), reqwest::Error> {
    let response = reqwest::blocking::get("https://httpbin.org/get")?;

    println!("Статус: {}", response.status());
    for (name, value) in response.headers() {
        println!("  {name}: {}", value.to_str().unwrap_or("?"));
    }

    let body = response.text()?;
    println!("{body}");
    Ok(())
}
```

`?` пробрасывает ошибку — не надо `unwrap` на каждом шаге. Важная тонкость: **тело ответа можно прочитать только один раз**. После `text()` или `json()` повторный вызов не сработает.

### 43.3. Один клиент на всю программу

`Client` держит пул соединений и общие настройки. Создавать его на каждый запрос дорого:

```rust
use reqwest::blocking::Client;
use std::time::Duration;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::builder()
        .timeout(Duration::from_secs(10))
        .connect_timeout(Duration::from_secs(5))
        .user_agent("MyRustApp/1.0")
        .redirect(reqwest::redirect::Policy::limited(5))
        .build()?;

    let response = client
        .get("https://httpbin.org/headers")
        .send()?
        .error_for_status()?;

    println!("{}", response.status());
    Ok(())
}
```

`error_for_status()` превращает 4xx и 5xx в `Err`. Без него `send()` вернёт `Ok` даже для 404 — это частая ловушка.

### 43.4. Параметры, заголовки, POST

```rust
use reqwest::blocking::Client;
use reqwest::header::{HeaderMap, HeaderValue, AUTHORIZATION, CONTENT_TYPE};
use serde::Serialize;

#[derive(Serialize)]
struct Params {
    q: String,
    page: u32,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new();

    // GET с query-параметрами
    let response = client
        .get("https://httpbin.org/get")
        .query(&Params { q: "rust".into(), page: 2 })
        .send()?;
    println!("{}", response.url());

    // Заголовки
    let mut headers = HeaderMap::new();
    headers.insert(AUTHORIZATION, HeaderValue::from_str("Bearer token123")?);
    headers.insert(CONTENT_TYPE, HeaderValue::from_static("application/json"));

    let _ = client
        .get("https://httpbin.org/headers")
        .headers(headers)
        .send()?;

    // POST JSON: структура туда, структура обратно
    #[derive(Serialize)]
    struct NewUser { name: String, email: String }
    #[derive(serde::Deserialize, Debug)]
    struct CreatedUser { id: u64, name: String }

    let created: CreatedUser = client
        .post("https://reqres.in/api/users")
        .json(&NewUser { name: "Аня".into(), email: "a@example.com".into() })
        .send()?
        .error_for_status()?
        .json()?;
    println!("{created:?}");

    Ok(())
}
```

Форма и произвольное тело:

```rust
let response = client
    .post("https://httpbin.org/post")
    .form(&[("username", "anya"), ("password", "secret")])
    .send()?;

let response = client
    .post("https://httpbin.org/post")
    .body("сырые данные как есть")
    .send()?;
```

`PUT`, `PATCH`, `DELETE` называются так же, как в HTTP:

```rust
client.put("https://api.example.com/users/42").json(&data).send()?;
client.patch("https://api.example.com/users/42").json(&patch).send()?;
client.delete("https://api.example.com/users/42").send()?;
```

Базовая аутентификация — `.basic_auth("user", Some("pass"))`. Bearer-токен стоит держать в переменной окружения:

```rust
let token = std::env::var("API_TOKEN").expect("Задай API_TOKEN");
```

### 43.5. Статус, ошибки и скачивание

Ошибки сети (DNS, таймаут, нет интернета) и ошибки HTTP (404, 500) — **разные вещи**:

```rust
use reqwest::blocking::Client;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new();
    let response = client.get("https://httpbin.org/status/404").send()?;

    if response.status().is_client_error() {
        println!("Ошибка клиента: {}", response.status());
    }

    match client
        .get("https://httpbin.org/status/500")
        .send()
        .and_then(|response| response.error_for_status())
    {
        Ok(_) => {}
        Err(e) if e.is_connect() => println!("Сеть или DNS"),
        Err(e) if e.is_timeout() => println!("Таймаут"),
        Err(e) if e.is_status() => println!("HTTP-ошибка"),
        Err(e) => println!("Другое: {e}"),
    }

    Ok(())
}
```

`is_status()` появился потому, что `error_for_status()` тоже создаёт `reqwest::Error`. Различать причины удобно, например, чтобы повторить запрос при таймауте.

Большие файлы качай потоково:

```rust
use std::fs::File;
use std::io;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut response = reqwest::blocking::get("https://example.com/big.zip")?;
    let mut file = File::create("big.zip")?;
    io::copy(&mut response, &mut file)?; // кусками, почти без памяти
    Ok(())
}
```

## Глава 44. Async-вариант reqwest

{% tabs %}
{% tab title="Зависимости" %}
```bash
cargo add reqwest --features json
cargo add tokio --features full
cargo add futures
```
{% endtab %}

{% tab title="Код" %}
```rust
use futures::future;
use reqwest::Client;

async fn fetch(client: &Client, url: &str) -> Result<String, reqwest::Error> {
    let body = client.get(url).send().await?.text().await?;
    Ok(body.chars().take(60).collect())
}

#[tokio::main]
async fn main() {
    let client = Client::new();
    let urls = [
        "https://httpbin.org/get",
        "https://httpbin.org/headers",
        "https://httpbin.org/ip",
    ];

    let results = future::join_all(urls.iter().map(|u| fetch(&client, u))).await;

    for r in results {
        match r {
            Ok(text) => println!("{text}..."),
            Err(e) => println!("Ошибка: {e}"),
        }
    }
}
```
{% endtab %}
{% endtabs %}

Три `Future` выполняются конкурентно в рантайме Tokio. При ожидании I/O общее время примерно равно самому медленному запросу, а не сумме. В blocking-режиме они шли бы по очереди.

Разница минимальна: `async fn`, `.await`, `#[tokio::main]`. Логика та же.

## Глава 45. Проект: API-клиент

Соберём учебный клиент для JSONPlaceholder — API без регистрации.

```
api_client/
├── Cargo.toml
└── src/
    ├── main.rs
    ├── models.rs
    └── api.rs
```

```toml
[package]
name = "api_client"
version = "0.1.0"
edition = "2024"

[dependencies]
reqwest = { version = "0.13", features = ["json", "blocking"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
anyhow = "1.0"
```

### 45.1. Модели

```rust
// src/models.rs
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug, Clone)]
#[serde(rename_all = "camelCase")]
pub struct Post {
    pub user_id: u32,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub id: Option<u32>,   // при создании id присвоит сервер
    pub title: String,
    pub body: String,
}

#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
pub struct Comment {
    pub post_id: u32,
    pub id: u32,
    pub name: String,
    pub email: String,
    pub body: String,
}
```

### 45.2. Клиент

```rust
// src/api.rs
use anyhow::{Context, Result};
use reqwest::blocking::Client;
use serde::de::DeserializeOwned;
use std::time::Duration;

use crate::models::{Comment, Post};

pub struct ApiClient {
    client: Client,
    base_url: String,
}

impl ApiClient {
    pub fn new(base_url: &str) -> Result<Self> {
        Ok(Self {
            client: Client::builder()
                .timeout(Duration::from_secs(30))
                .user_agent("LearningClient/1.0")
                .build()?,
            base_url: base_url.trim_end_matches('/').to_string(),
        })
    }

    fn get<T: DeserializeOwned>(&self, path: &str) -> Result<T> {
        let url = format!("{}{}", self.base_url, path);

        self.client
            .get(&url)
            .send()
            .with_context(|| format!("Не удалось подключиться к {url}"))?
            .error_for_status()
            .context("Сервер вернул ошибку")?
            .json::<T>()
            .context("Не удалось разобрать JSON")
    }

    pub fn get_posts(&self) -> Result<Vec<Post>> {
        self.get("/posts")
    }

    pub fn get_post(&self, id: u32) -> Result<Post> {
        self.get(&format!("/posts/{id}"))
    }

    pub fn get_comments(&self, post_id: u32) -> Result<Vec<Comment>> {
        self.get(&format!("/posts/{post_id}/comments"))
    }

    pub fn create_post(&self, title: &str, body: &str, user_id: u32) -> Result<Post> {
        let new_post = Post {
            user_id,
            id: None,
            title: title.into(),
            body: body.into(),
        };

        self.client
            .post(format!("{}/posts", self.base_url))
            .json(&new_post)
            .send()?
            .error_for_status()?
            .json::<Post>()
            .context("Не удалось разобрать ответ на создание")
    }

    pub fn delete_post(&self, id: u32) -> Result<()> {
        self.client
            .delete(format!("{}/posts/{id}", self.base_url))
            .send()?
            .error_for_status()?;
        Ok(())
    }
}
```

Тут три приёма, которые стоит унести с собой:

* `T: DeserializeOwned` — один метод `get` на все типы ответов. Это дженерики и трейты из Части 6 в деле.
* `anyhow::Context` — понятные сообщения вместо сухого `error sending request`.
* `error_for_status()` — не даёт молча продолжить при 404 или 500.

### 45.3. Точка входа

```rust
// src/main.rs
mod api;
mod models;

use anyhow::Result;

fn main() -> Result<()> {
    let client = api::ApiClient::new("https://jsonplaceholder.typicode.com")?;

    println!("=== Посты (первые три) ===");
    for post in client.get_posts()?.iter().take(3) {
        println!("[{:?}] {} — {}", post.id, post.title, post.body);
    }

    println!("\n=== Пост #1 ===");
    let post = client.get_post(1)?;
    println!("{}:\n{}", post.title, post.body);

    println!("\n=== Комментарии ===");
    for c in client.get_comments(1)?.iter().take(2) {
        println!("{} ({}): {}", c.name, c.email, c.body);
    }

    println!("\n=== Создаём пост ===");
    let created = client.create_post("Мой пост", "Текст", 1)?;
    println!("Сервер ответил: {created:?}");

    Ok(())
}
```

`cargo run` — готово. Если сети нет, увидишь понятную ошибку с контекстом, а не панику.

### 45.4. Тест без сети

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parses_saved_response() {
        let json = r#"{"userId":1,"id":1,"title":"t","body":"b"}"#;
        let post: Post = serde_json::from_str(json).unwrap();
        assert_eq!(post.user_id, 1);
        assert_eq!(post.id, Some(1));
    }
}
```

Для теста без сети сохрани ответ в `tests/fixtures/post.json` и загрузи его через `include_str!`.

## Глава 46. Ловушки и приёмы

### 46.1. Response читается один раз

```rust
let response = client.get(url).send()?;
let status = response.status();  // сначала статус
let body = response.text()?;     // потом тело
// println!("{}", response.status()); // ошибка: response уже использован
```

### 46.2. Таймаут обязателен

```rust
Client::builder().timeout(Duration::from_secs(30)).build()?
```

{% hint style="warning" %}
Таймаут ограничивает ожидание ответа и позволяет приложению корректно обработать сбой сети.
{% endhint %}

### 46.3. Проверяй статус вместе с телом

```rust
let response = client.get(url).send()?;
if !response.status().is_success() {
    let status = response.status();
    let body = response.text().unwrap_or_default();
    anyhow::bail!("Сервер вернул {status}: {body}");
}
```

Так в логах будет не просто «ошибка», а сообщение от сервера.

### 46.4. Разведка нового API

```rust
let v: serde_json::Value = client.get(url).send()?.json()?;
println!("{v:#?}"); // красивый вывод всей структуры
```

Посмотрел, что приходит, — потом описал строгую структуру и убрал `Value` из прода.

### 46.5. Шпаргалка

```rust
// serde_json
serde_json::to_string(&x)?;                       // struct -> String
serde_json::to_string_pretty(&x)?;                // struct -> красивая String
serde_json::from_str::<T>(s)?;                    // String -> struct
serde_json::to_writer(&mut file, &x)?;            // struct -> файл
serde_json::from_reader(BufReader::new(file))?;   // файл -> struct
serde_json::from_value::<T>(value)?;              // Value -> struct

// Value
v["key"];                               // доступ без паники
v["a"]["b"][0];                         // вложенность
v.as_str(); v.as_i64(); v.as_bool();    // приведения
v.is_object(); v.is_array(); v.is_null();
json!({ "k": 1, "arr": [1, 2] });

// reqwest (blocking)
let client = Client::builder().timeout(Duration::from_secs(30)).build()?;
client.get(url).send()?;                          // GET
client.post(url).json(&data).send()?;             // POST + JSON
client.post(url).form(&params).send()?;           // POST + форма
client.put(url).json(&data).send()?;              // PUT
client.delete(url).send()?;                       // DELETE
.query(&params)  .headers(map)  .basic_auth("u", Some("p"))
.error_for_status()        // 4xx/5xx -> Err
.text()?  .json::<T>()?   .status()  .headers()  .url()
```

## Глава 47. Итог курса

Восемь частей назад мы запустили `Hello, world!`. Теперь ты умеешь:

| Тема               | Ключевая идея                                              |
| ------------------ | ---------------------------------------------------------- |
| Переменные         | Неизменяемы по умолчанию; `mut` — честная подпись          |
| Владение           | Один владелец, перемещение вместо копирования              |
| Заимствование      | Много читателей **или** один писатель                      |
| Структуры и enum   | Свои типы + `match` на все варианты                        |
| Option / Result    | Нет null и исключений — есть значения                      |
| Коллекции          | `Vec`, `String`, `HashMap`; итераторы вместо ручных циклов |
| Дженерики и трейты | Один код для многих типов                                  |
| Времена жизни      | Ссылка не переживает данные                                |
| Модули и Cargo     | Проект, features, workspace, тесты                         |
| Потоки и async     | Параллелизм без гонок данных                               |
| JSON и сеть        | serde + reqwest, ошибки с контекстом                       |

Из нового в Rust 1.100/1.100.1 стоит помнить: стабилизировался never type `!`, появились `DropGuard`, `Allocator`, `Vec::from_fn`, `Vec::new_in`, `str::trim_prefix` / `trim_suffix`, `bool::toggle`, Cargo начал ругаться на неиспользуемые зависимости и умеет «период охлаждения» для свежих версий. Патч 1.100.1 починил регрессию вывода `Iterator` — обновляйся через `rustup update stable`.

Куда двигаться дальше:

{% stepper %}
{% step %}
## The Rust Programming Book

[The Rust Programming Book](https://doc.rust-lang.org/book/) — эталон, особенно главы про `unsafe` и макросы.
{% endstep %}

{% step %}
## Rustlings

**Rustlings** — интерактивные задачки на закрепление.
{% endstep %}

{% step %}
## Rust by Example

**Rust by Example** — короткие примеры по темам.
{% endstep %}

{% step %}
## Изучай экосистему

`tokio` подробно, `axum` для серверов, `sqlx` для баз данных, `clap` для аргументов командной строки.
{% endstep %}

{% step %}
## Напиши что-то своё

И главное — напиши что-то своё: монитор цен, парсер логов, бота, конвертер. Практика важнее теории.
{% endstep %}
{% endstepper %}

Советы напоследок, уже от себя: читай ошибки компилятора целиком, пиши понемногу но каждый день, не спорь с borrow checker — он спасает тебя от бага, который иначе искал бы неделю. `cargo fmt` и `cargo clippy` с первого дня — лучшие друзья.

Удачи. 🦀
