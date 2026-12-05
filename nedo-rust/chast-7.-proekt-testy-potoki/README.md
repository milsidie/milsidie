---
icon: flask
---

# Часть 7. Проект, тесты, потоки

Одиночный `main.rs` рано или поздно становится тесным. Здесь мы научимся раскладывать код по модулям, настраивать Cargo, писать тесты и запускать работу параллельно. А в конце соберём две утилиты, которые уже можно показать людям.

## Глава 34. Модули

### 34.1. `mod`, `pub`, `use`

```rust
mod kitchen;

fn main() {
    kitchen::cook("суп");
}
```

```rust
// src/kitchen.rs
pub fn cook(dish: &str) {
    println!("Готовим {dish}");
    secret_recipe();
}

fn secret_recipe() {   // приватная, снаружи не видно
    println!("Соль и перец");
}
```

По умолчанию всё в модуле приватно. `pub` открывает элемент наружу. Так Rust отделяет публичный API модуля от его внутренней реализации.

Внутри модуля используют три вида путей: `self`, `super` и `crate`.

```rust
mod inner {
    pub fn hello() {
        println!("привет");
    }

    pub fn caller() {
        super::other();               // на уровень выше
        self::hello();                // текущий модуль
    }
}

fn other() {}

fn main() {
    crate::inner::caller();           // от корня крейта
    use crate::inner::hello;
    hello();
}
```

`use` импортирует имя, а не копирует код. `pub use` делает реэкспорт — удобно, когда хочешь спрятать внутреннюю структуру:

```rust
mod models {
    pub struct User { pub name: String }
}
pub use models::User;

fn main() {
    let u = User { name: "Аня".into() };
    println!("{}", u.name);
}
```

### 34.2. Файловая структура

```
проект/
├── Cargo.toml
└── src/
    ├── main.rs      — точка входа бинарника
    ├── lib.rs       — библиотечная часть того же крейта
    ├── models.rs    — типы данных
    ├── utils.rs     — мелкие функции
    └── network/
        ├── mod.rs   — объявления подмодулей
        └── tcp.rs
```

В `network/mod.rs`:

```rust
pub mod tcp;
```

Современный стиль позволяет и `network.rs` + папку `network/` с файлами — оба варианта работают.

## Глава 35. Расширенные возможности Cargo

### 35.1. Возможности зависимостей

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]   # только для тестов и примеров
pretty_assertions = "1"
```

Features — включаемые куски функциональности. Всегда бери минимально нужный набор: `reqwest` с `features = ["json", "blocking"]` соберётся заметно быстрее, чем `tokio` с `features = ["full"]` в простом скрипте.

### 35.2. Workspaces

Несколько крейтов в одном репозитории:

```toml
# Cargo.toml в корне
[workspace]
members = ["app", "core_lib"]
resolver = "3"
```

```
репозиторий/
├── Cargo.toml
├── app/
│   └── Cargo.toml
└── core_lib/
    └── Cargo.toml
```

В `app/Cargo.toml`:

```toml
[dependencies]
core_lib = { path = "../core_lib" }
```

Все члены воркспейса делят один `Cargo.lock` и `target/` — сборка не дублируется.

### 35.3. Профили сборки

```toml
[profile.release]
opt-level = 3
lto = "thin"
strip = true
```

`debug` — быстрая сборка и отладочная информация. `release` — медленная сборка и быстрый код. `cargo build --release` — стандарт для продакшена.

### 35.4. Новое в Cargo 1.100

Cargo теперь предупреждает о неиспользуемых зависимостях:

```
warning: unused dependency `rand`
  --> Cargo.toml:8:1
   |
 8 | rand = "0.10"
   | ^^^^^^^^^^^^^
```

Управляется это через таблицу `[lints.cargo]` в `Cargo.toml`. Если зависимость используется только в тестах — перенеси её в `[dev-dependencies]`.

Ещё появилась настройка «период охлаждения» для зависимостей — в `.cargo/config.toml`:

```toml
[registry]
global-min-publish-age = "3 days"
```

Cargo не будет брать версии, опубликованные меньше трёх дней назад. Это защита от свежих зловредных релизов. `cargo install` это игнорирует.

Полезные команды:

| Команда                     | Зачем                        |
| --------------------------- | ---------------------------- |
| `cargo clippy`              | линтер с подсказками         |
| `cargo fmt`                 | автоформатирование           |
| `cargo test -- --nocapture` | тесты с выводом в консоль    |
| `cargo doc --open`          | документация                 |
| `cargo tree`                | дерево зависимостей          |
| `cargo update`              | обновить версии в lock-файле |
| `cargo build --release`     | оптимизированная сборка      |

## Глава 36. Тесты

### 36.1. Юнит-тесты

```rust
fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_positive() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    fn adds_negative() {
        assert!(add(-2, -3) < 0);
    }

    #[test]
    #[should_panic]
    fn panics_on_bad_input() {
        panic!("ожидаемо");
    }
}
```

Запуск: `cargo test`. `#[cfg(test)]` означает, что модуль компилируется только при тестировании. `use super::*` подтягивает всё из родительского модуля.

### 36.2. Интеграционные тесты и doctests

Файл `tests/cli.rs` — отдельный крейт, который использует твой публичный API:

```rust
use my_crate::add;

#[test]
fn works_from_outside() {
    assert_eq!(add(1, 1), 2);
}
```

А ещё примеры в документации — настоящие тесты:

````rust
/// Складывает два числа.
///
/// # Примеры
///
/// ```
/// assert_eq!(add(2, 2), 4);
/// ```
fn add(a: i32, b: i32) -> i32 { a + b }
````

`cargo test` выполнит и этот пример. Документация, которая не работает, ломает сборку — очень растовский подход.

## Глава 37. Многопоточность

### 37.1. `thread::spawn`

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let worker = thread::spawn(|| {
        for i in 1..=3 {
            println!("Поток: {i}");
            thread::sleep(Duration::from_millis(100));
        }
    });

    for i in 1..=3 {
        println!("Главный: {i}");
        thread::sleep(Duration::from_millis(100));
    }

    worker.join().expect("Поток упал");
}
```

### 37.2. Каналы

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        for msg in ["раз", "два", "три"] {
            tx.send(msg).unwrap();
        }
    });

    for received in rx {
        println!("Получено: {received}");
    }
}
```

В этом примере `move` передаёт `tx` во владение замыкания, потому что поток может пережить текущую функцию. Канал (`mpsc` — multiple producer, single consumer) передаёт данные между потоками.

### 37.3. Общая память: `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u32));
    let mut handles = Vec::new();

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            let mut n = counter.lock().unwrap();
            *n += 1;
        })); // блокировка освобождается сама
    }

    for h in handles { h.join().unwrap(); }
    println!("Итог: {}", *counter.lock().unwrap()); // 10
}
```

`Arc` — атомарный подсчёт ссылок, несколько владельцев из разных потоков. `Mutex` — взаимное исключение: менять данные может только один поток.

Доступ к данным внутри `Mutex<T>` возможен через `lock()` или `try_lock()`. Блокировка гарантирует, что данные одновременно меняет только один поток.

### 37.4. Ошибки, `RwLock` и атомики

`Mutex::lock()` возвращает `Result`: поток мог запаниковать, удерживая блокировку. В приложении иногда уместен `unwrap`, но в библиотечном коде лучше обработать эту ситуацию:

```rust
let value = counter.lock().map_err(|e| e.to_string())?;
```

Когда чтений много, а записей мало, подойдёт `RwLock`. Он допускает несколько читателей или одного писателя:

```rust
use std::sync::{Arc, RwLock};

let settings = Arc::new(RwLock::new(String::from("dark")));
let reader = settings.read().unwrap();
println!("{reader}");
drop(reader); // освобождаем read-lock до записи

*settings.write().unwrap() = String::from("light");
```

Для простого счётчика не нужен `Mutex`. Атомики работают без блокировок:

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

let counter = Arc::new(AtomicUsize::new(0));
let handles: Vec<_> = (0..10).map(|_| {
    let counter = Arc::clone(&counter);
    thread::spawn(move || {
        counter.fetch_add(1, Ordering::Relaxed);
    })
}).collect();

for handle in handles { handle.join().unwrap(); }
println!("{}", counter.load(Ordering::Relaxed)); // 10
```

`Ordering::Relaxed` годится для независимой статистики. Не выбирай порядок памяти наугад: для передачи данных между потоками обычно нужны `Release` при записи и `Acquire` при чтении. Если не можешь объяснить порядок, начни с `Mutex` или канала.

### 37.5. `Send`, `Sync` и проектирование

`Send` означает, что значение можно передать другому потоку. `Sync` означает, что на `&T` можно безопасно ссылаться из нескольких потоков. Большинство обычных типов реализуют оба трейта. `Rc<T>` не реализует `Send`, поэтому в многопоточном коде его заменяет `Arc<T>`.

Не держи `MutexGuard` во время сети, диска или долгих вычислений. Забери нужные данные, отпусти блокировку и только затем выполняй работу:

```rust
let job = {
    let mut queue = queue.lock().unwrap();
    queue.pop()
}; // MutexGuard уничтожен здесь

if let Some(job) = job {
    process(job);
}
```

Так меньше риск задержек и взаимных блокировок. Если нужны несколько mutex, всегда захватывай их в одном и том же порядке.

### 37.6. Ленивая инициализация

`const` подставляет значение в каждое место использования. `static` создаёт один объект на всю программу. Для значения, которое дорого строить или требует функции, используй `LazyLock`:

```rust
use std::collections::HashMap;
use std::sync::LazyLock;

static HTTP_CODES: LazyLock<HashMap<u16, &'static str>> = LazyLock::new(|| {
    HashMap::from([
        (200, "OK"),
        (404, "Not Found"),
        (500, "Internal Server Error"),
    ])
});

fn main() {
    println!("{}", HTTP_CODES[&200]);
}
```

Замыкание выполнится ровно один раз — при первом обращении. Для инициализации, которую контролируешь вручную, используй `OnceLock`:

```rust
use std::sync::OnceLock;

static CONFIG_PATH: OnceLock<String> = OnceLock::new();

fn set_config_path(path: String) {
    CONFIG_PATH.set(path).expect("путь уже задан");
}

fn config_path() -> &'static str {
    CONFIG_PATH.get().expect("сначала вызови set_config_path")
}
```

`LazyLock` лучше для постоянных глобальных данных. `OnceLock` — для значения, которое появляется после разбора аргументов или конфигурации. Не используй изменяемые глобальные переменные для обычного состояния приложения: передавай состояние явно или держи его в структуре.

## Глава 38. Async

Async нужен не «для скорости», а когда много операций ввода-вывода и потоки простаивают в ожидании сети или диска.

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
futures = "0.3"
```

```rust
use tokio::time::{sleep, Duration};

async fn slow_task(n: u32) -> u32 {
    sleep(Duration::from_secs(1)).await;
    n * 2
}

#[tokio::main]
async fn main() {
    let result = slow_task(21).await;
    println!("Результат: {result}");
}
```

`async fn` возвращает `Future`, описывающий незавершённую операцию. Рантайм Tokio опрашивает `Future`, а `.await` ждёт её завершения. `#[tokio::main]` запускает рантайм.

Параллельные запросы:

```rust
use futures::future;
use tokio::time::{sleep, Duration};

async fn fetch(id: u32) -> u32 {
    sleep(Duration::from_millis(100)).await;
    id * 2
}

#[tokio::main]
async fn main() {
    let ids = [1, 2, 3, 4, 5];
    let results = future::join_all(ids.iter().copied().map(fetch)).await;
    println!("{results:?}");
}
```

Пять задач по 100 мс займут примерно 100 мс, а не 500. В синхронном коде они шли бы по очереди.

{% hint style="warning" %}
Blocking-вызов внутри async-функции блокирует весь поток рантайма. Для тяжёлого CPU-кода используй `tokio::task::spawn_blocking`. И не гонись за async без нужды: для простого скрипта обычный синхронный код понятнее.
{% endhint %}

## Глава 39. Два проекта

### 39.1. `grep` — поиск по файлу

```rust
use std::env;
use std::fs;
use std::process;

fn main() {
    let args: Vec<String> = env::args().collect();

    if args.len() < 3 {
        eprintln!("Использование: grep <запрос> <файл>");
        process::exit(1);
    }

    let query = &args[1];
    let path = &args[2];

    let contents = fs::read_to_string(path).unwrap_or_else(|err| {
        eprintln!("Не удалось прочитать {path}: {err}");
        process::exit(1);
    });

    for (line_no, line) in contents.lines().enumerate() {
        if line.contains(query) {
            println!("{}: {}", line_no + 1, line);
        }
    }
}
```

Запуск: `cargo run -- слово notes.txt`. `eprintln!` пишет в поток ошибок — это правильно для сообщений об ошибках.

### 39.2. Калькулятор с тестами

```rust
fn calculate(a: f64, op: char, b: f64) -> Option<f64> {
    match op {
        '+' => Some(a + b),
        '-' => Some(a - b),
        '*' => Some(a * b),
        '/' if b != 0.0 => Some(a / b),
        _ => None,
    }
}

fn main() {
    println!("Формат: число операция число (например, 2 + 3)");
    println!("«выход» — завершить");

    loop {
        let mut input = String::new();
        std::io::stdin().read_line(&mut input).expect("Ошибка ввода");
        let input = input.trim();
        if input == "выход" { break; }

        let parts: Vec<&str> = input.split_whitespace().collect();
        if parts.len() != 3 {
            println!("Неверное выражение: используй число, оператор и число.");
            continue;
        }

        let a: f64 = parts[0].parse().unwrap_or(f64::NAN);
        let b: f64 = parts[2].parse().unwrap_or(f64::NAN);
        let op = parts[1].chars().next().unwrap_or('?');

        match calculate(a, op, b) {
            Some(v) => println!("= {v}"),
            None => println!("Операция недоступна или деление на ноль."),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn division_by_zero_is_none() {
        assert_eq!(calculate(1.0, '/', 0.0), None);
    }

    #[test]
    fn math_works() {
        assert_eq!(calculate(2.0, '+', 3.0), Some(5.0));
        assert_eq!(calculate(2.0, '*', 3.0), Some(6.0));
    }
}
```

## Итог

* `mod`, `pub`, `use` — три кита организации кода.
* Cargo умеет features, workspace, профили и линты; 1.100 добавил предупреждение о лишних зависимостях.
* Тесты пишутся рядом с кодом; doctests проверяют примеры в документации.
* `spawn`, каналы, `Arc<Mutex>` — параллелизм без гонок данных.
* Async — про ожидание, а не про «сделать быстрее любой ценой».

Последняя часть — самая практичная: JSON, сеть и настоящий API-клиент.
