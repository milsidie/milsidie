---
icon: box
---

# Часть 8.1. Cargo — полный гайд

Cargo создаёт и собирает пакеты Rust, запускает их тесты и публикует пакеты на crates.io. Он управляет зависимостями, профилями, workspace и документацией.

## Глава 48. Начало работы

### 48.1. Создать и запустить проект

```bash
cargo new hello_cargo
cd hello_cargo
cargo run
```

`cargo new` создаёт бинарный пакет: точка входа лежит в `src/main.rs`. Cargo также создаёт `Cargo.toml`, `.gitignore` и Git-репозиторий, если Git доступен.

Для библиотеки используй `--lib`:

```bash
cargo new math_tools --lib
```

Структура библиотеки начинается с `src/lib.rs`. Её код подключают другие пакеты через зависимость.

```
hello_cargo/
├── Cargo.toml      # манифест пакета
├── Cargo.lock      # точные версии зависимостей
└── src/
    └── main.rs     # бинарная цель
```

### 48.2. Главные команды

```bash
cargo check          # проверить типы без финальной сборки
cargo build          # собрать debug-версию
cargo run            # собрать и запустить
cargo test           # запустить тесты
cargo fmt            # отформатировать код
cargo clippy         # найти типичные ошибки
cargo doc --open     # собрать и открыть документацию
cargo clean          # удалить результаты сборки
```

Во время разработки чаще запускай `cargo check`. Он быстрее `cargo build`, потому что не создаёт исполняемый файл.

Аргументы после `--` идут программе, а не Cargo:

```bash
cargo run -- --port 8080
cargo test -- --nocapture
```

## Глава 49. `Cargo.toml`

`Cargo.toml` описывает пакет и его зависимости.

```toml
[package]
name = "task-runner"
version = "0.1.0"
edition = "2024"
description = "Небольшой CLI для задач"
license = "MIT OR Apache-2.0"
repository = "https://github.com/example/task-runner"

[dependencies]
anyhow = "1"
serde = { version = "1", features = ["derive"] }
```

### 49.1. Версии зависимостей

```toml
[dependencies]
serde = "1.0"       # >= 1.0.0 и < 2.0.0
rand = "=0.9.2"     # только эта версия
regex = "^1.11"     # >= 1.11.0 и < 2.0.0
log = ">=0.4, <0.5" # явный диапазон
```

Обычно указывай только мажорную версию: `serde = "1"`. Cargo выберет свежую совместимую версию и зафиксирует её в `Cargo.lock`.

`Cargo.lock` коммить в Git для приложений и бинарных инструментов. Для библиотек его обычно не публикуют, но можно хранить в репозитории для воспроизводимых тестов.

### 49.2. Зависимости из Git и локального пути

```toml
[dependencies]
my-lib = { git = "https://github.com/org/my-lib", tag = "v1.2.0" }
shared = { path = "../shared" }
```

Фиксируй `tag` или `rev` для Git-зависимостей. Ветка `main` делает сборку неповторяемой.

### 49.3. Разные виды зависимостей

```toml
[dependencies]       # нужны обычному коду
serde_json = "1"

[dev-dependencies]   # нужны только тестам и примерам
assert_cmd = "2"

[build-dependencies] # нужны build.rs
cc = "1"
```

`dev-dependencies` не попадают в конечную библиотеку. Это хорошее место для тестовых помощников.

## Глава 50. Добавление и обновление крейтов

### 50.1. `cargo add`

`cargo add` добавляет зависимость в нужную таблицу `Cargo.toml` и подбирает версию:

```bash
cargo add serde --features derive
cargo add reqwest --features json
cargo add tokio --features full
cargo add assert_cmd --dev
cargo add cc --build
```

Cargo подбирает актуальную версию и обновляет `Cargo.toml`.

Полезные команды для исследования зависимостей:

```bash
cargo search tracing         # найти крейт на crates.io
cargo info reqwest           # версия, фичи и метаданные
cargo tree                   # дерево зависимостей
cargo tree -i time           # кто подтянул time
cargo tree -e features       # какие фичи включены
```

### 50.2. Обновление

```bash
cargo update                  # обновить всё в границах Cargo.toml
cargo update -p serde         # обновить только serde
cargo update -p serde --precise 1.0.220
cargo outdated                # через cargo-outdated, если он установлен
```

Cargo сохраняет версии из `Cargo.lock`. Lockfile меняется, когда новая версия нужна по `Cargo.toml` или после `cargo update`. Это сохраняет одинаковые версии на машине разработчика и в CI.

## Глава 51. Цели пакета

Cargo распознаёт стандартную структуру автоматически.

```
src/
├── lib.rs          # библиотека
├── main.rs         # основной бинарник
└── bin/
    ├── server.rs   # cargo run --bin server
    └── admin.rs    # cargo run --bin admin
examples/
└── parse.rs        # cargo run --example parse
tests/
└── api.rs          # интеграционные тесты
benches/
└── parser.rs       # бенчмарки
```

Явно опиши нестандартную цель в `Cargo.toml`:

```toml
[[bin]]
name = "migrate"
path = "tools/migrate.rs"
```

Запускай конкретную цель так:

```bash
cargo run --bin server
cargo run --example parse
cargo test --test api
```

## Глава 52. Сборка и профили

### 52.1. Debug и release

```bash
cargo build
cargo build --release
cargo run --release
```

Debug-сборка лежит в `target/debug/`. Она быстро компилируется и содержит отладочную информацию. Release-сборка находится в `target/release/` и включает оптимизации.

Не измеряй производительность debug-сборки. Она может работать на порядки медленнее.

### 52.2. Настройка профилей

```toml
[profile.dev]
opt-level = 0
debug = true

[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = "symbols"
panic = "abort"
```

`lto` может уменьшить размер или ускорить программу. `codegen-units = 1` часто улучшает оптимизации, но замедляет сборку. Проверяй эффект измерениями.

### 52.3. Ускорение разработки

```bash
cargo check
cargo build --timings
cargo clean -p problematic_crate
```

`cargo build --timings` создаёт HTML-отчёт о времени компиляции. `cargo clean -p` очищает один пакет и не ломает весь кэш.

## Глава 53. Features и необязательные зависимости

Features — именованные переключатели компиляции. Они могут включать код вашего пакета и необязательные зависимости.

```toml
[dependencies]
serde = { version = "1", optional = true, features = ["derive"] }
serde_json = { version = "1", optional = true }

[features]
default = ["json"]
json = ["dep:serde", "dep:serde_json"]
```

В коде включай условную компиляцию:

```rust
#[cfg(feature = "json")]
pub fn to_json<T: serde::Serialize>(value: &T) -> String {
    serde_json::to_string(value).expect("serializable value")
}
```

Собери нужный вариант:

```bash
cargo build --features json
cargo build --no-default-features
cargo build --all-features
```

Features зависимостей объединяются по всему графу. Библиотека не должна полагаться на отключение feature, которую может включить другой пакет.

## Глава 54. Тесты, форматирование и линтер

### 54.1. Тесты

```bash
cargo test
cargo test parser                 # тесты, чьё имя содержит parser
cargo test --test api             # один интеграционный файл
cargo test --doc                  # тесты из документации
cargo test -- --nocapture         # показать println!
cargo test -- --test-threads=1    # запуск по одному
```

Юнит-тесты держи рядом с кодом:

```rust
pub fn add(left: i32, right: i32) -> i32 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_numbers() {
        assert_eq!(add(2, 3), 5);
    }
}
```

Интеграционные тесты в `tests/` используют библиотеку как внешний пользователь. Поэтому бинарный пакет без `src/lib.rs` неудобно тестировать интеграционно.

### 54.2. Стиль и проверки

```bash
cargo fmt --check
cargo clippy -- -D warnings
cargo fix --allow-dirty
```

`cargo fmt --check` подходит для CI. `-D warnings` превращает предупреждения Clippy в ошибки. Не применяй `cargo fix` без просмотра diff: он меняет исходный код.

## Глава 55. Workspaces

Workspace объединяет несколько связанных пакетов. Он хранит один lockfile и делит каталог `target/`.

```
my-project/
├── Cargo.toml
├── crates/
│   ├── core/
│   │   └── Cargo.toml
│   └── cli/
│       └── Cargo.toml
└── Cargo.lock
```

Корневой `Cargo.toml`:

```toml
[workspace]
members = ["crates/core", "crates/cli"]
resolver = "3"

[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT OR Apache-2.0"

[workspace.dependencies]
anyhow = "1"
serde = { version = "1", features = ["derive"] }
```

Пакет использует общие значения так:

```toml
[package]
name = "my-cli"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
anyhow.workspace = true
```

Работа с конкретным пакетом:

```bash
cargo test --workspace
cargo test -p my-core
cargo run -p my-cli
```

Не превращай workspace в монолит. Выделяй пакет, когда у него есть отдельная ответственность или переиспользуемый API.

## Глава 56. Документация и публикация

### 56.1. Rustdoc

Документируй публичный API через `///`:

````rust
/// Складывает два целых числа.
///
/// ```
/// use math_tools::add;
/// assert_eq!(add(2, 3), 5);
/// ```
pub fn add(left: i32, right: i32) -> i32 {
    left + right
}
````

```bash
cargo doc
cargo doc --open
cargo test --doc
```

Пример в документации компилируется как тест. Так документация не устаревает молча.

### 56.2. Публикация на crates.io

Сначала проверь пакет локально:

```bash
cargo package
cargo package --list
cargo publish --dry-run
```

Затем войди с API-токеном crates.io и опубликуй:

```bash
cargo login <TOKEN>
cargo publish
```

Перед публикацией задай `description`, `license`, `repository`, `readme`, `keywords` и `categories`. Версию опубликованного крейта нельзя заменить. Исправления выпускай новой версией.

## Глава 57. Build scripts и переменные окружения

`build.rs` запускается до сборки пакета. Используй его для генерации кода, линковки C-библиотек или реакции на изменения файлов.

```rust
// build.rs
fn main() {
    println!("cargo:rerun-if-changed=schemas/input.json");
}
```

Не помещай в `build.rs` сетевые запросы или недетерминированную логику. Сборка должна работать офлайн и воспроизводимо.

Для конфигурации приложения используй переменные окружения:

```rust
let url = std::env::var("DATABASE_URL")
    .expect("DATABASE_URL must be set");
```

Не коммить секреты в `Cargo.toml`, исходники или `.cargo/config.toml`.

## Глава 58. Конфигурация и CI

Настройки проекта размещай в `.cargo/config.toml`:

```toml
[build]
target-dir = "target"

[alias]
qa = "clippy --all-targets --all-features -- -D warnings"
t = "test --all-features"
```

Теперь доступны короткие команды:

```bash
cargo qa
cargo t
```

Минимальный набор проверок для CI:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo doc --no-deps
```

## Глава 59. Частые проблемы

### «Линкер не найден»

Установи системный компилятор C и инструменты сборки. В Linux часто нужен пакет `build-essential`. В Windows — компонент **Desktop development with C++** из Visual Studio Build Tools.

### «Версии зависимостей конфликтуют»

Сначала посмотри граф:

```bash
cargo tree -d
cargo tree -i problematic_crate
```

Обнови прямую зависимость или согласуй её версию. Не редактируй `Cargo.lock` вручную.

### «Сборка работает у меня, но не в CI»

Проверь чистую и заблокированную сборку:

```bash
cargo clean
cargo build --locked
```

`--locked` запрещает изменять `Cargo.lock`. Это быстро показывает, что lockfile забыли закоммитить.

## Глава 60. Ежедневная шпаргалка

```bash
cargo new app                  # создать бинарный пакет
cargo init                     # инициализировать пакет здесь
cargo add crate_name           # добавить зависимость
cargo check                    # быстрая проверка
cargo run -- args               # запустить с аргументами
cargo test                      # тесты
cargo fmt && cargo clippy       # стиль и линтер
cargo build --release           # оптимизированная сборка
cargo tree                      # граф зависимостей
cargo update -p crate_name      # обновить один крейт
cargo doc --open                # документация
cargo publish --dry-run         # проверить публикацию
```

Используй `cargo check` постоянно, `cargo fmt` перед коммитом и `cargo clippy` перед pull request. Фиксируй зависимости в Git через `Cargo.lock`. Для нескольких пакетов начинай с workspace.
