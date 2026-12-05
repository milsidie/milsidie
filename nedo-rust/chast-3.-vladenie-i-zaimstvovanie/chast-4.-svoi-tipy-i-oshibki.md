---
icon: cube
---

# Часть 4. Свои типы и ошибки

До сих пор данные у нас были числами, строками и массивами. Теперь опишем **свои** типы, чтобы компилятор различал, например, пользователя и заказ. Также разберём ошибки: ожидаемые ошибки обычно возвращают через `Result`, а неисправимые нарушения могут вызвать `panic!`.

## Глава 17. Структуры

### 17.1. Обычная структура

```rust
struct User {
    name: String,
    age: u32,
    is_active: bool,
}

fn main() {
    let mut u1 = User {
        name: String::from("Аня"),
        age: 30,
        is_active: true,
    };

    println!("{} — {} лет", u1.name, u1.age);
    u1.age = 31; // менять можно, потому что переменная mut
}
```

Структура — как запись в таблице: набор полей с именами и типами. Если переменная не `mut`, менять поля нельзя — даже если само поле когда-то было создано с `mut`. Изменяемость относится ко всему значению.

Если имя переменной совпадает с именем поля, можно не писать дважды:

```rust
fn create_user(name: String, age: u32) -> User {
    User { name, age, is_active: true }
}
```

Обновление структуры через `..`:

```rust
fn main() {
    let a = User {
        name: String::from("Аня"),
        age: 30,
        is_active: true,
    };
    let b = User { age: 31, ..a }; // остальные поля взяты из a
    println!("{} — {}", b.name, b.age);
}
```

{% hint style="warning" %}
Поля не `Copy` при таком обновлении **перемещаются**. После `..a` нельзя использовать перемещённые поля; здесь это `a.name`. Поля с `Copy`, например `a.age`, остаются доступны.
{% endhint %}

### 17.2. Методы

Функции, привязанные к типу, живут в блоке `impl`:

```rust
struct Rectangle {
    width: f64,
    height: f64,
}

impl Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }

    fn perimeter(&self) -> f64 {
        2.0 * (self.width + self.height)
    }

    fn scale(&mut self, k: f64) {
        self.width *= k;
        self.height *= k;
    }

    fn new(width: f64, height: f64) -> Self {
        Self { width, height }
    }
}

fn main() {
    let mut rect = Rectangle::new(3.0, 4.0);
    println!("Площадь: {}", rect.area());
    println!("Периметр: {}", rect.perimeter());
    rect.scale(2.0);
    println!("Новая площадь: {}", rect.area());
}
```

* `&self` — метод читает данные (самый частый случай).
* `&mut self` — меняет.
* `self` передаёт владение методу. После вызова исходную переменную обычно нельзя использовать.
* Функция без `self` — **ассоциированная**, вызывается как `Rectangle::new(...)`. Обычно это конструктор.

`Self` внутри `impl` — сокращение до имени типа. Удобно, если потом переименуешь структуру.

### 17.3. Кортеж-структуры и unit-структуры

```rust
struct Meters(f64);   // одно поле без имени
struct Marker;        // полей нет вообще

fn main() {
    let distance = Meters(3.5);
    println!("{} метров", distance.0);
    let _m = Marker;
}
```

`struct Meters(f64)` — классический newtype: даёт обычному числу смысл и не даёт случайно сложить метры с секундами.

### 17.4. `derive` — бесплатные трейты

```rust
#[derive(Debug, Clone, PartialEq, Default)]
struct Book {
    title: String,
    pages: u32,
}

fn main() {
    let a = Book { title: "Rust".into(), pages: 300 };
    let b = a.clone();
    println!("{:?}", b);
    println!("{}", a == b);
    let empty = Book::default();
    println!("{:?}", empty);
}
```

* `Debug` — `{:?}` и `{:#?}`.
* `Clone` — `.clone()`.
* `PartialEq` — `==`.
* `Default` — `Book::default()`. Каждое поле получает своё значение `Default`: для `u32` это `0`, для `String` — пустая строка.

## Глава 18. Перечисления и `match`

### 18.1. Enum

Enum описывает тип, который может быть одним из нескольких вариантов:

```rust
enum Direction {
    North,
    South,
    West,
    East,
}

enum Payment {
    Cash,
    Card { last4: String }, // вариант со структурой
    Transfer(u32),          // вариант с одним значением
}
```

Варианты могут нести данные. `enum` моделирует закрытый набор вариантов с разными данными. Часто это позволяет обойтись без иерархии классов.

### 18.2. `match` — главный инструмент

```rust
enum Coin {
    Kopeck,
    Ruble,
    TwoRubles,
    TenRubles,
}

fn value_in_kopecks(coin: Coin) -> u32 {
    match coin {
        Coin::Kopeck => 1,
        Coin::Ruble => 100,
        Coin::TwoRubles => 200,
        Coin::TenRubles => 1000,
    }
}
```

`match` обязан покрыть **все** варианты. Забыл ветку — компилятор не соберёт код. Это же относится к `Option` и `Result`: обработать «ничего» или «ошибку» приходится вручную.

Образцы бывают хитрее:

```rust
fn describe(n: i32) -> &'static str {
    match n {
        1 => "один",
        2 | 3 => "два или три",
        4..=6 => "от четырёх до шести",
        x if x % 2 == 0 => "чётное",
        _ => "что-то ещё",
    }
}
```

* `|` — несколько значений на одну ветку.
* `..=` — диапазон.
* `if ...` после образца — защита (guard).
* `_` — всё остальное.

Разбор данных прямо в образце:

```rust
struct Point { x: i32, y: i32 }

fn where_is(p: Point) -> &'static str {
    match p {
        Point { x: 0, y: 0 } => "центр",
        Point { y, .. } if y < 0 => "ниже нуля",
        Point { x, .. } => "где-то ещё",
    }
}
```

### 18.3. `if let`, `let else`, `while let`

Используй `if let`, когда нужна одна ветка. Используй `match`, когда требуется обработать все варианты:

```rust
fn main() {
    let maybe: Option<i32> = Some(5);

    if let Some(n) = maybe {
        println!("Есть число: {n}");
    } else {
        println!("Числа нет");
    }
}
```

`let else` — ранний выход, если образец не подошёл:

```rust
fn print_number(value: Option<i32>) {
    let Some(n) = value else {
        println!("Значения нет");
        return;
    };
    println!("Число: {n}");
}
```

`while let` — цикл, пока образец совпадает:

```rust
fn main() {
    let mut stack = vec![1, 2, 3];
    while let Some(top) = stack.pop() {
        println!("Сняли: {top}");
    }
}
```

## Глава 19. `Option`: нет null

В Rust нет `null`. Вместо него:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Компилятор **заставляет** обработать `None`. Это убирает целый класс ошибок «attempt to read property of null».

Практический пример:

```rust
fn find_user(name: &str) -> Option<u32> {
    if name == "Аня" { Some(30) } else { None }
}

fn main() {
    match find_user("Борис") {
        Some(age) => println!("Возраст: {age}"),
        None => println!("Пользователь не найден"),
    }
}
```

Методы, которые стоит знать наизусть:

```rust
fn main() {
    let maybe: Option<i32> = Some(5);

    println!("{}", maybe.is_some());                  // true
    println!("{}", maybe.is_none());                  // false
    println!("{}", maybe.unwrap_or(0));               // 5
    println!("{}", maybe.unwrap_or_else(|| 10 * 2));  // 5, лениво
    println!("{:?}", maybe.map(|x| x * 2));           // Some(12)
    println!("{:?}", maybe.filter(|&x| x > 3));       // Some(5)

    let none: Option<i32> = None;
    println!("{}", none.unwrap_or(0));                // 0
    println!("{:?}", none.map(|x| x * 2));            // None
}
```

`map` применяет функцию к значению внутри `Some`, `and_then` — когда функция сама возвращает `Option`. `unwrap` и `expect` оставляй в тестах и примерах.

## Глава 20. Ошибки: `panic!`, `Result`, `?`

### 20.1. Паника

```rust
fn main() {
    let nums = vec![1, 2, 3];
    // println!("{}", nums[99]); // паника: index out of bounds
    panic!("Что-то совсем сломалось");
}
```

Паника аварийно завершает текущий поток. Для «невозможных» ситуаций — то, что надо. Для обычных ошибок — нет.

### 20.2. `Result`

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

```rust
use std::num::ParseIntError;

fn parse_age(s: &str) -> Result<u32, ParseIntError> {
    s.parse::<u32>()
}

fn main() {
    match parse_age("тридцать") {
        Ok(n) => println!("Возраст: {n}"),
        Err(e) => println!("Ошибка: {e}"),
    }
}
```

Игнорирование `Result` вызывает предупреждение `unused_must_use`. Оно станет ошибкой при `#![deny(warnings)]`.

### 20.3. Оператор `?`

`?` извлекает значение из `Ok`. Если встречается `Err`, оператор сразу возвращает ошибку из текущей функции. Поэтому функция должна возвращать совместимый `Result`:

```rust
use std::fs;
use std::io::{self, Read};

fn read_file(name: &str) -> Result<String, io::Error> {
    let mut contents = String::new();
    fs::File::open(name)?.read_to_string(&mut contents)?;
    Ok(contents)
}

fn main() -> Result<(), io::Error> {
    let text = read_file("notes.txt")?;
    println!("{}", text.lines().count());
    Ok(())
}
```

`main` тоже может возвращать `Result` — тогда при ошибке программа напечатает её и завершится с ненулевым кодом.

### 20.4. `unwrap`, `expect`, `unwrap_or`

```rust
fn main() {
    let a: i32 = "42".parse().unwrap();
    let b: i32 = "42".parse().expect("Возраст должен быть числом");
    let c: i32 = "abc".parse().unwrap_or(0);
    println!("{a} {b} {c}");
}
```

`unwrap` при ошибке вызовет панику. Используй его в тестах или когда ошибку можно доказуемо исключить. Для внешнего ввода выбирай `match`, `if let`, `?` или `unwrap_or_default()`.

### 20.5. Свой тип ошибки

```rust
use std::fmt;

#[derive(Debug)]
enum AppError {
    NotFound,
    InvalidFormat(String),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::NotFound => write!(f, "Не найдено"),
            AppError::InvalidFormat(s) => write!(f, "Неверный формат: {s}"),
        }
    }
}

impl std::error::Error for AppError {}

fn load(id: u32) -> Result<String, AppError> {
    if id == 0 {
        Err(AppError::NotFound)
    } else {
        Ok(format!("запись {id}"))
    }
}
```

В реальных проектах почти всегда берут готовые крейты: `anyhow` (1.0.x) для приложений и `thiserror` (2.0.x) для библиотек. Они убирают горы шаблонного кода.

### 20.6. `DropGuard`: продолжение истории про `Drop`

В Rust 1.100 стабилизировали `std::mem::DropGuard`. Это обёртка вокруг значения, которая при уничтожении выполняет замыкание — даже если из функции вышли через `?` или `return`.

```rust
use std::mem::DropGuard;
use std::num::ParseIntError;

fn parse_all(nums: &mut Vec<u32>, strings: &[&str]) -> Result<(), ParseIntError> {
    let len = nums.len();
    let mut nums = DropGuard::new(nums, move |nums| {
        nums.truncate(len); // откат при любой ошибке
    });

    for s in strings {
        nums.push(s.parse()?); // ошибка — guard откатит изменения
    }

    DropGuard::dismiss(nums); // успех — guard больше не нужен
    Ok(())
}

fn main() {
    let mut values = vec![1u32];
    println!("{:?}", parse_all(&mut values, &["2", "bad", "3"]));
    println!("После ошибки: {values:?}"); // [1]
}
```

`DropGuard` реализует `Deref` и `DerefMut`, поэтому с обёрнутым значением работают как с обычным. `dismiss` — ассоциированная функция, не метод: так избежали конфликта с методом у внутреннего значения из-за `DerefMut`.

## Глава 21. Два мини-проекта

### 21.1. «Угадай число»

Классика из официальной книги, но с актуальным `rand` 0.10:

```bash
cargo add rand
```

```rust
use rand::RngExt;
use std::cmp::Ordering;
use std::io;

fn main() {
    println!("Угадай число от 1 до 100!");

    let secret = rand::rng().random_range(1..=100);

    loop {
        println!("Твой вариант:");

        let mut guess = String::new();
        io::stdin()
            .read_line(&mut guess)
            .expect("Не удалось прочитать строку");

        let guess: u32 = match guess.trim().parse() {
            Ok(n) => n,
            Err(_) => {
                println!("Нужно число, а не текст");
                continue;
            }
        };

        match guess.cmp(&secret) {
            Ordering::Less => println!("Больше!"),
            Ordering::Greater => println!("Меньше!"),
            Ordering::Equal => {
                println!("Угадал!");
                break;
            }
        }
    }
}
```

Обрати внимание на `use rand::RngExt`. В rand 0.10 именно этот трейт даёт метод `random_range`; старый вариант `thread_rng().gen_range(...)` из более ранних версий здесь уже не работает.

### 21.2. Список задач в памяти

```rust
use std::io;

#[derive(Debug)]
struct Task {
    text: String,
    done: bool,
}

fn main() {
    let mut tasks: Vec<Task> = Vec::new();

    loop {
        println!("Введи задачу (или «стоп»):");
        let mut input = String::new();
        io::stdin().read_line(&mut input).expect("Ошибка ввода");
        let input = input.trim();

        if input == "стоп" { break; }
        if input.is_empty() { continue; }

        tasks.push(Task { text: input.to_string(), done: false });
    }

    println!("\nТвои задачи:");
    for (i, task) in tasks.iter().enumerate() {
        let mark = if task.done { "x" } else { " " };
        println!("[{}] {}. {}", mark, i + 1, task.text);
    }
}
```

Добавь команду `готово N`, которая отмечает задачу выполненной. Разбери ввод на действие и номер. Проверь, что `N >= 1`, затем вызови `tasks.get_mut(N - 1)` и обработай `None`.

## Глава 22. Что запомнить

* `struct` описывает данные, `impl` — поведение.
* `enum` описывает «один из вариантов», вариант может нести данные.
* `match` обязан покрывать все варианты — это защита от забытых случаев.
* `Option` вместо null, `Result` вместо исключений.
* `?` пробрасывает ошибку наверх; `unwrap` — только там, где ошибка невозможна или это тест.
* Свои ошибки — через `Display` + `Error`, а в реальных проектах — `anyhow` или `thiserror`.

Дальше — коллекции и строки. Именно там владение и ссылки пригодятся в полную силу.
