---
icon: puzzle-piece
---

# Часть 6. Дженерики, трейты, замыкания

Теперь перейдём к дженерикам, трейтам и замыканиям. Они помогают повторно использовать код без копирования реализаций. Дженерики позволяют написать функцию один раз, трейты описывают общее поведение, а замыкания передают логику как значение.

## Глава 28. Дженерики

### 28.1. Зачем

Допустим, нужна функция поиска максимума. Для `i32`. Потом понадобилось для `f64`, потом для строк. Писать три копии — уныло:

```rust
fn largest<T: PartialOrd + Copy>(list: &[T]) -> Option<T> {
    let mut best = *list.first()?;
    for &x in list {
        if x > best { best = x; }
    }
    Some(best)
}

fn main() {
    println!("{:?}", largest(&[3, 9, 2, 8]));   // Some(9)
    println!("{:?}", largest(&[3.5, 1.0, 7.2])); // Some(7.2)
    println!("{:?}", largest::<i32>(&[]));       // None
}
```

`<T>` — обобщённый тип. `T: PartialOrd + Copy` — ограничения: тип умеет сравниваться и копироваться. `list.first()?` возвращает `None` для пустого среза — вместо паники. Запомни этот приём, он пригодится часто.

### 28.2. Дженерики в структурах

```rust
struct Pair<T, U> {
    first: T,
    second: U,
}

impl<T, U> Pair<T, U> {
    fn new(first: T, second: U) -> Self {
        Self { first, second }
    }
}

fn main() {
    let answer = Pair::new(42, "ответ");
    println!("{} — {}", answer.first, answer.second);
}
```

Ограничение можно вынести в `where` — когда их много, читается лучше:

```rust
fn describe<T>(value: T)
where
    T: std::fmt::Display + std::fmt::Debug,
{
    println!("{value} ({value:?})");
}
```

### 28.3. Что происходит под капотом

Rust **мономорфизирует** код: для `largest::<i32>` и `largest::<f64>` компилятор создаст две отдельные функции. Поэтому дженерики не медленнее ручного копирования — как раз наоборот, компилятор ещё и оптимизирует каждую версию отдельно.

## Глава 29. Трейты

### 29.1. Интерфейс по-растовски

Трейт — набор методов, которые тип обязан реализовать. Похоже на интерфейс в Java или протокол в Swift:

```rust
trait Describe {
    fn describe(&self) -> String;

    fn greet(&self) -> String {   // метод с реализацией по умолчанию
        format!("Я — {}", self.describe())
    }
}

struct Dog;
struct Cat;

impl Describe for Dog {
    fn describe(&self) -> String { String::from("собака") }
}

impl Describe for Cat {
    fn describe(&self) -> String { String::from("кот") }
}

fn main() {
    let animals: Vec<Box<dyn Describe>> = vec![Box::new(Dog), Box::new(Cat)];
    for animal in &animals {
        println!("{}", animal.greet());
    }
}
```

`dyn Describe` скрывает конкретный тип за трейтом. Метод выбирается во время работы через таблицу методов. `Box<dyn Describe>` также размещает значение в куче. Дженерик или `impl Describe` подходят для одного конкретного типа. `Box<dyn Describe>` нужен, например, для одной коллекции разных типов.

### 29.2. Ограничения

```rust
use std::fmt::{Debug, Display};

fn print_value(value: impl Display) {
    println!("{value}");
}

fn report<T: Display + Debug>(x: T) {
    println!("{x} ({x:?})");
}

fn main() {
    print_value(42);
    report("привет");
}
```

`impl Trait` в аргументе — синтаксический сахар над дженериком. Не путай с `dyn Trait`: `impl Trait` — «какой-то один конкретный тип», `dyn Trait` — «любой тип, реализующий трейт, выбранный во время работы».

### 29.3. Стандартные трейты

| Трейт                | Смысл                        |
| -------------------- | ---------------------------- |
| `Display`            | печать для пользователя `{}` |
| `Debug`              | отладочная печать `{:?}`     |
| `Clone`              | `.clone()`                   |
| `Copy`               | копируется при присваивании  |
| `PartialEq` / `Eq`   | `==`                         |
| `PartialOrd` / `Ord` | `<`, `>`, сортировка         |
| `Default`            | `T::default()`               |
| `Iterator`           | перебор                      |
| `From` / `Into`      | преобразование типов         |

`#[derive(...)]` выводит `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `PartialOrd`, `Ord` и `Default`. `Display`, `Iterator`, `From` и `Into` реализуют вручную.

### 29.4. Перегрузка операторов

```rust
use std::ops::{Add, Mul};

#[derive(Debug, Clone, Copy, PartialEq)]
struct Vec2 { x: f64, y: f64 }

impl Add for Vec2 {
    type Output = Vec2;
    fn add(self, other: Vec2) -> Vec2 {
        Vec2 { x: self.x + other.x, y: self.y + other.y }
    }
}

impl Mul<f64> for Vec2 {
    type Output = Vec2;
    fn mul(self, k: f64) -> Vec2 {
        Vec2 { x: self.x * k, y: self.y * k }
    }
}

fn main() {
    let a = Vec2 { x: 1.0, y: 2.0 };
    let b = Vec2 { x: 3.0, y: 4.0 };
    println!("{:?}", (a + b) * 2.0); // Vec2 { x: 8.0, y: 12.0 }
}
```

Злоупотреблять не стоит: `+` должен быть похож на сложение. Для всего остального лучше обычный метод с понятным именем.

## Глава 30. Замыкания

Замыкание — анонимная функция, которая может захватывать переменные из окружения:

```rust
fn main() {
    let double = |x: i32| x * 2;
    println!("{}", double(21)); // 42

    let prefix = String::from("Ответ: ");
    let answer = |n| format!("{prefix}{n}");
    println!("{}", answer(42));

    let mut counter = 0;
    let mut increment = || counter += 1;
    increment();
    increment();
    println!("Счётчик: {counter}"); // 2
}
```

Типы параметров обычно выводятся. Замыкание, меняющее захваченное, само должно быть `mut`.

### 30.1. `Fn`, `FnMut`, `FnOnce`

* `FnOnce` может потребить замыкание при вызове. Поэтому его нельзя гарантированно вызвать повторно.
* `FnMut` — меняет захваченное, нужна `mut`-ссылка.
* `Fn` — только читает окружение.

Каждое следующее в этом списке подходит и туда, где требуется предыдущее: `Fn` — это и `FnMut`, и `FnOnce`.

```rust
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(x)
}

fn main() {
    let k = 3;
    println!("{}", apply(|x| x * k, 5)); // 15
}
```

Ключевое слово `move` захватывает значения по значению. Типы с `Copy` копируются, а другие значения обычно перемещаются:

```rust
fn main() {
    let name = String::from("Аня");
    let greet = move || println!("Привет, {name}");
    greet();
    greet();
    // println!("{name}"); // ошибка: name перемещён в замыкание
}
```

Это обязательно при передаче замыкания в поток — поток может жить дольше текущего стека.

## Глава 31. Итераторы подробнее

### 31.1. Цепочки

```rust
fn main() {
    let nums = vec![1, 2, 3, 4, 5, 6];

    let sum: i32 = nums.iter()
        .filter(|x| **x % 2 == 0)
        .map(|x| x * x)
        .sum();

    let all_positive = nums.iter().all(|&x| x > 0);
    let first_big = nums.iter().find(|&&x| x > 4);
    let pos = nums.iter().position(|&x| x == 4);

    let pairs: Vec<_> = nums.iter().take(3).zip(10..).collect();
    let flat: Vec<_> = nums.iter().map(|x| x * 2).chain(100..=102).collect();

    println!("{sum} {all_positive} {first_big:?} {pos:?} {pairs:?} {flat:?}");
}
```

`map` ничего не делает до тех пор, пока не вызовешь `collect`, `sum`, `for` или другой **потребитель**. Это и называется ленивость: цепочка не создаёт промежуточных векторов.

### 31.2. `collect` умеет больше, чем собирать вектор

```rust
fn main() {
    let good = ["1", "2", "three", "4"];

    let nums: Result<Vec<i32>, _> = good.iter().map(|s| s.parse::<i32>()).collect();
    println!("{nums:?}"); // Err(ParseIntError { .. })

    let joined = ["a", "b", "c"].join("-");
    println!("{joined}");
}
```

`collect::<Result<Vec<_>, _>>()` останавливается на первой ошибке — очень удобно для парсинга списков.

### 31.3. Свой итератор

```rust
struct Counter { current: u32, max: u32 }

impl Counter {
    fn new(max: u32) -> Self { Self { current: 0, max } }
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.current >= self.max { return None; }
        self.current += 1;
        Some(self.current)
    }
}

fn main() {
    let sum: u32 = Counter::new(5).filter(|x| x % 2 == 1).sum();
    println!("{sum}"); // 1 + 3 + 5 = 9
}
```

Достаточно реализовать один метод `next` — все остальные (`map`, `filter`, `sum`...) приходят бесплатно.

## Глава 32. Времена жизни

Самая пугающая тема, которая на практике встречается реже, чем кажется. Компилятор всего лишь проверяет: **ссылка не живёт дольше данных**.

### 32.1. Когда всё выводится само

```rust
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}
```

Одна входная ссылка — результат связывается с ней автоматически. Это правило элизии. Поэтому в большинстве обычных функций аннотаций нет.

### 32.2. Когда нужна аннотация

```rust
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let first = String::from("короткий");
    let second = String::from("очень длинный текст");
    let result = longest(&first, &second);
    println!("{result}");
}
```

`'a` читается так: «результат живёт не дольше, чем обе входные ссылки». Аннотация **не продлевает** жизнь — она только описывает связь, чтобы компилятор мог её проверить.

Структура со ссылкой:

```rust
struct Excerpt<'a> {
    text: &'a str,
}

impl<'a> Excerpt<'a> {
    fn first_word(&self) -> &'a str {
        self.text.split_whitespace().next().unwrap_or("")
    }
}
```

Такой тип не может пережить исходную строку — и это хорошо.

### 32.3. `'static`

`'static` означает «живёт всю программу». Строковые литералы имеют именно такое время жизни:

```rust
fn describe() -> &'static str { "всегда доступно" }
```

Не путай с `String`: владеющая строка может жить сколь угодно долго, но это не `'static`, если создана во время работы.

### 32.4. Что реально важно помнить

* Аннотация нужна, когда компилятор не может вывести связь между входными ссылками и возвращаемой ссылкой.
* При ошибке `borrowed value does not live long enough` сначала определи владельца данных. Иногда нужен `String`, а иногда достаточно сократить область жизни ссылки.
* В 99% прикладного кода явно писать времена жизни не приходится.

## Глава 33. Умные указатели

### 33.1. `Box<T>`

`Box<T>` хранит `T` в куче, а в переменной остаётся указатель фиксированного размера. Он нужен рекурсивным типам и полезен, когда большие данные не должны лежать в стеке:

```rust
fn main() {
    let b = Box::new(5);
    println!("{b}"); // печатается как 5 — Deref делает своё дело

    enum List {
        Cons(i32, Box<List>),
        Nil,
    }
    use List::{Cons, Nil};
    let list = Cons(1, Box::new(Cons(2, Box::new(Nil))));
    let _ = list;
}
```

Без `Box` размер `List` был бы бесконечным: тип содержал бы сам себя.

### 33.2. `Rc<T>` и `RefCell<T>`

`Rc` — подсчёт ссылок для нескольких владельцев в одном потоке:

```rust
use std::rc::Rc;

fn main() {
    let shared = Rc::new(String::from("общие данные"));
    let a = Rc::clone(&shared);
    let b = Rc::clone(&shared);

    println!("{} {} {}", shared, a, b);
    println!("Владельцев: {}", Rc::strong_count(&shared)); // 3
}
```

`RefCell` добавляет изменяемость во время работы, с проверкой правил заимствования в рантайме. Нарушение правил вызывает панику во время выполнения, а не ошибку компиляции:

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let data = Rc::new(RefCell::new(5));
    let copy = Rc::clone(&data);

    *data.borrow_mut() += 1;
    println!("{}", copy.borrow()); // 6
}
```

Комбинация `Rc<RefCell<T>>` — типичный «общий mutable граф» в одном потоке. Для нескольких потоков есть `Arc<Mutex<T>>` — Часть 7.

### 33.3. `Drop` и новый `Allocator`

`Drop` вызывается сам при выходе значения из области видимости:

```rust
struct Logger(String);

impl Drop for Logger {
    fn drop(&mut self) {
        println!("Удаляем: {}", self.0);
    }
}

fn main() {
    let _l = Logger(String::from("ресурс"));
    println!("Работаем");
} // напечатает «Удаляем: ресурс»
```

В Rust 1.100 стабилизирован трейт `std::alloc::Allocator` и методы `Vec::new_in` / `Box::new_in`. Это пока инструмент для авторов библиотек: можно использовать свой аллокатор под конкретную задачу. Прикладному разработчику достаточно знать, что такой API теперь есть.

## Итог

* Дженерики убирают дублирование, трейты задают общий интерфейс.
* `impl Trait` — статический выбор типа, `dyn Trait` — динамический.
* Замыкания захватывают окружение: `Fn`, `FnMut`, `FnOnce`.
* Итераторы ленивы и не медленнее циклов.
* Времена жизни — про связь ссылок, а не про продление жизни.
* `Box`, `Rc`, `RefCell` решают частные задачи владения.

Дальше — модули, Cargo, тесты, потоки и асинхронность. Код начнёт превращаться в проект.
