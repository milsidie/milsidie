---
icon: book
---

# Rust для своих — курс под Rust 1.100.1

Восемь частей, от первой программы до собственного API-клиента. Все примеры проверены на Rust 1.100.1 (редакция 2024), с актуальными версиями крейтов на декабрь 2026 года.

## О курсе и авторе

Курс написал **sinvides**, также известный как **(! mislidie)**.

Он объясняет Rust через короткие примеры и практические задачи. Начните с первой части и последовательно проходите материал.

## Содержание

1. [Старт: установка, Cargo, переменные, типы](chast-1.-start-do-pervoi-rabotayushei-programmy/) — главы 1–6
2. [Функции, условия, циклы, первые ошибки](chast-1.-start-do-pervoi-rabotayushei-programmy/chast-2.-funkcii-resheniya-i-cikly.md) — главы 7–12
3. [Владение и заимствование](chast-3.-vladenie-i-zaimstvovanie/) — главы 13–16
4. [Свои типы и ошибки](chast-3.-vladenie-i-zaimstvovanie/chast-4.-svoi-tipy-i-oshibki.md) — главы 17–22
5. [Коллекции и строки](chast-5.-kollekcii-i-stroki/) — главы 23–27
6. [Дженерики, трейты, замыкания](chast-5.-kollekcii-i-stroki/chast-6.-dzheneriki-treity-zamykaniya.md) — главы 28–33
7. [Проект, тесты, потоки](chast-7.-proekt-testy-potoki/) — главы 34–39
8. [JSON, сеть, API-клиент](chast-7.-proekt-testy-potoki/chast-8.-json-set-i-nastoyashii-api-klient/) — главы 40–47
   1. [Cargo — полный гайд](chast-7.-proekt-testy-potoki/chast-8.-json-set-i-nastoyashii-api-klient/chast-8.1.-cargo-polnyi-gaid.md)
   2. [Идиоматичный Rust](chast-7.-proekt-testy-potoki/chast-8.-json-set-i-nastoyashii-api-klient/chast-8.2.-idiomatichnyi-rust.md)

## Как учиться

* Читай по порядку: каждая часть опирается на предыдущую.
* Запускай каждый пример через `cargo run` или `cargo check`.
* Задачи с решениями сначала решай сам — так материал запоминается лучше.
* Держи под рукой `rustc --explain E0384` и `cargo clippy`.

## Версии

```
rustc 1.100.1 (20ddd0171 2026-11-25)
cargo 1.100.1 (3acc79c0c 2026-11-05)
edition = "2024"
```

Обновление: `rustup update stable`.
