---
icon: list
---

# Часть 5. Коллекции и строки

Массив подходит, когда длина известна при компиляции. Если длина определяется во время работы, используй `Vec`. Для работы с текстом есть `String`, а для данных по ключу — хеш-таблицы. Здесь разберём, как эти типы взаимодействуют с владением, ссылками и изменением данных.

## Глава 23. `Vec`: динамический массив

### 23.1. Создание и доступ

```rust
fn main() {
    let mut numbers = Vec::new();   // пустой, тип выведется из push
    numbers.push(5);
    numbers.push(10);

    let mut items = vec![1, 2, 3];  // макрос: сразу со значениями
    items.push(4);

    println!("{:?}", numbers);
    println!("Длина: {}, пустой? {}", items.len(), items.is_empty());

    // Индекс — паника при выходе за границы
    println!("Третий: {}", items[2]);

    // get — Option, не паникует
    match items.get(10) {
        Some(x) => println!("Нашли: {x}"),
        None => println!("Индекса нет"),
    }
}
```

`Vec` хранит элементы в куче подряд. Когда места не хватает, он выделяет новый кусок больше и переносит туда данные. Поэтому `push` в среднем быстрый, но не бесплатный. Если знаешь примерный размер:

```rust
fn main() {
    let mut v: Vec<i32> = Vec::with_capacity(1000);
    v.reserve(100);
    println!("Ёмкость: {}", v.capacity());
}
```

Чтобы заполнить вектор значениями, которые зависят от индекса, используй итератор и `collect`:

```rust
fn main() {
    let squares: Vec<_> = (0..5).map(|i| i * i).collect();
    println!("{squares:?}"); // [0, 1, 4, 9, 16]
}
```

### 23.2. Перебор и изменение

```rust
fn main() {
    let mut items = vec![1, 2, 3];

    for x in &items {          // только чтение
        println!("{x}");
    }

    for x in &mut items {      // изменение через разыменование
        *x *= 2;
    }

    for x in items {           // перемещение: после цикла items нет
        println!("{x}");
    }
    // println!("{items:?}");  // ошибка: владение ушло
}
```

Запомни три формы: `&vec` — посмотреть, `&mut vec` — изменить, `vec` — забрать. Ошибка «value borrowed here after move» почти всегда означает, что ты случайно выбрал третью форму.

### 23.3. Удаление и сортировка

```rust
fn main() {
    let mut nums = vec![5, 2, 8, 2, 1];

    println!("{:?}", nums.pop());  // Some(1) — последний элемент
    nums.sort();                   // [1, 2, 2, 5, 8]
    nums.dedup();                  // [1, 2, 5, 8] — только соседние дубли!
    nums.sort_by(|a, b| b.cmp(a)); // по убыванию

    println!("{:?}", nums);
    println!("{:?}", nums.binary_search(&5)); // Ok(1) — вектор обязан быть отсортирован
}
```

`dedup` убирает только **соседние** повторы, поэтому сначала `sort`. `binary_search` работает только на отсортированном векторе и возвращает `Result<usize, usize>`: если не найдено, внутри `Err` — место, где элемент должен был бы стоять.

## Глава 24. `String` и `&str`

### 24.1. UTF-8 и длина

```rust
fn main() {
    let s = "Привет";

    println!("Байт: {}", s.len());              // 11
    println!("Символов: {}", s.chars().count()); // 6

    for c in s.chars() {
        println!("{c}");
    }
}
```

`len()` считает **байты**, не буквы. Русская буква занимает два байта, эмодзи — четыре. Это особенность UTF-8: число символов и байтов может различаться.

Индексирование строк запрещено:

```rust
fn main() {
    let s = "Привет";
    // println!("{}", &s[0]); // ошибка компиляции: строки нельзя индексировать
}
```

Срезы по байтам допустимы только на границах символов. Безопасный способ — `char_indices()`:

```rust
fn main() {
    let s = "Привет, мир";
    for (i, c) in s.char_indices() {
        if i > 6 { break; }
        println!("{i}: {c}");
    }
}
```

### 24.2. Создание и склейка

```rust
fn main() {
    let mut s = String::new();
    s.push_str("привет, ");
    s.push('м');
    s.push_str("ир");

    let a = String::from("Привет");
    let joined = a + ", мир!"; // a перемещается в результат

    let b = String::from("Привет");
    let formatted = format!("{}, мир!", b); // b остаётся у нас

    println!("{s}\n{joined}\n{formatted}\n{b}");
}
```

`+` забирает левую строку. `format!` — нет. Для накопления текста в цикле обычно используй изменяемый `String` и `push_str`. `format!` каждый раз создаёт новую строку.

### 24.3. Полезные методы

```rust
fn main() {
    let raw = "  Привет, мир!  ";
    let trimmed = raw.trim();
    println!("[{trimmed}]");

    let line = "Аня:30;Борис:45";
    for part in line.split(';') {
        let mut kv = part.split(':');
        let name = kv.next().unwrap_or("");
        let age: u32 = kv.next().unwrap_or("0").parse().unwrap_or(0);
        println!("{name} — {age}");
    }

    let text = "Rust rust RUST";
    println!("{}", text.to_lowercase());
    println!("{}", text.replace("Rust", "Go"));

    assert_eq!("  hello  ".trim_prefix(' '), " hello  ");
    assert_eq!("  hello  ".trim_suffix(' '), "  hello ");
}
```

`trim_prefix` и `trim_suffix` стабилизированы в Rust 1.100 — раньше приходилось писать `strip_prefix(...).unwrap_or(s)`. Теперь код читается нормально.

Правило для функций, помним из Части 3: принимай `&str`, возвращай `String`. Тогда функция работает и с литералами, и с владеющими строками.

## Глава 25. `HashMap`, `BTreeMap`, `HashSet`

### 25.1. `HashMap`

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Аня", 10);
    scores.insert("Борис", 20);

    println!("{:?}", scores.get("Аня")); // Some(10)

    // entry: «если ключа нет — создай с нулём»
    *scores.entry("Вика").or_insert(0) += 5;

    for (name, score) in &scores {
        println!("{name}: {score}");
    }

    scores.remove("Борис");
    println!("{}", scores.contains_key("Борис")); // false
}
```

Порядок перебора `HashMap` **не определён**. Если тебе важен порядок — бери `BTreeMap`.

`entry` находит значение по ключу или вставляет значение по умолчанию за один поиск. Он заменяет связку «проверил → вставил → обновил».

### 25.2. `BTreeMap` и `HashSet`

```rust
use std::collections::{BTreeMap, HashSet};

fn main() {
    let mut sorted: BTreeMap<&str, u32> = BTreeMap::new();
    sorted.insert("в", 3);
    sorted.insert("а", 1);
    for (k, v) in &sorted {
        print!("{k}:{v} "); // а:1 в:3 — по ключу
    }
    println!();

    let mut seen = HashSet::new();
    println!("{}", seen.insert("яблоко")); // true — добавили
    println!("{}", seen.insert("яблоко")); // false — уже было
    println!("{:?}", seen);
}
```

`insert` у `HashSet` возвращает `bool` — «был ли элемент новым». Это удобно для проверки дублей.

| Нужно                                                | Бери       |
| ---------------------------------------------------- | ---------- |
| Быстрый доступ по ключу, порядок не важен            | `HashMap`  |
| Ключи отсортированы, нужен range-поиск               | `BTreeMap` |
| Только уникальные значения, быстрая проверка «есть?» | `HashSet`  |
| Просто набор с известной длиной                      | массив     |
| Список меняющейся длины                              | `Vec`      |

## Глава 26. Итераторы — основа обработки данных

Итератор — «конвейер», по которому проходят элементы. Ты не пишешь цикл руками, а описываешь, что сделать с каждым элементом:

```rust
fn main() {
    let nums = vec![1, 2, 3, 4, 5];

    let doubled: Vec<i32> = nums.iter().map(|x| x * 2).collect();
    let evens: Vec<i32> = nums.iter().filter(|&&x| x % 2 == 0).copied().collect();
    let sum: i32 = nums.iter().sum();
    let product: i32 = nums.iter().product();

    let result: i32 = (1..=100)
        .filter(|x| x % 3 == 0)
        .map(|x| x * x)
        .sum();

    println!("{doubled:?} {evens:?} {sum} {product} {result}");
}
```

Методы, которые пригодятся сразу:

| Метод                        | Делает                         |
| ---------------------------- | ------------------------------ |
| `map(f)`                     | преобразовать каждый элемент   |
| `filter(f)`                  | оставить прошедших проверку    |
| `collect()`                  | собрать в коллекцию            |
| `sum()`, `product()`         | свести к числу                 |
| `min()`, `max()`, `count()`  | минимум, максимум, количество  |
| `any(f)`, `all(f)`           | есть хоть один / все подходят  |
| `find(f)`, `position(f)`     | первый подходящий / его индекс |
| `take(n)`, `skip(n)`         | первые n / пропустить n        |
| `enumerate()`, `zip(другой)` | с индексом / попарно           |
| `chain(другой)`              | прицепить второй итератор      |

Важное: `filter` передаёт **ссылку на элемент**. Поэтому для `&i32` пишется `|&&x| ...` — двойное разыменование. Для строк обычно пишут `|s| s.starts_with(...)` — там ссылка нужна сама по себе.

После оптимизации цепочка итераторов обычно компилируется в код, сопоставимый с ручным циклом. Проверяй производительность в реальном сценарии, если она важна.

## Глава 27. Практика

### 27.1. Частотный анализ слов

```rust
use std::collections::HashMap;

fn word_counts(text: &str) -> HashMap<String, usize> {
    let mut counts = HashMap::new();
    for word in text.split_whitespace() {
        let key = word
            .trim_matches(|c: char| !c.is_alphanumeric())
            .to_lowercase();
        if !key.is_empty() {
            *counts.entry(key).or_insert(0) += 1;
        }
    }
    counts
}

fn main() {
    let text = "Rust rust и Rust, ещё rust!";
    let counts = word_counts(text);
    let mut pairs: Vec<_> = counts.iter().collect();
    pairs.sort_by_key(|&(_, &n)| std::cmp::Reverse(n));

    for (word, n) in pairs {
        println!("{word}: {n}");
    }
}
```

### 27.2. Корзина покупок

```rust
fn main() {
    let items = vec![("хлеб", 2, 45u32), ("молоко", 1, 90), ("сыр", 1, 250)];

    let total: u32 = items.iter().map(|(_, qty, price)| qty * price).sum();
    let expensive: Vec<_> = items.iter().filter(|(_, _, p)| *p > 100).collect();

    println!("Итого: {total}");
    for (name, _, price) in expensive {
        println!("Дорогое: {name} ({price})");
    }
}
```

### 27.3. Задачки

1. Найти дубликаты в `vec![1, 2, 2, 3, 3, 3]` через `HashSet`.
2. Посчитать количество гласных в строке через `chars().filter(...).count()`.
3. Собрать `String` из чисел 1…5 через `to_string()` и `collect::<Vec<_>>().join(", ")`.

<details>

<summary>Подсказки</summary>

```rust
use std::collections::HashSet;

fn main() {
    let nums = [1, 2, 2, 3, 3, 3];
    let mut seen = HashSet::new();
    let mut dups = HashSet::new();
    for n in nums {
        if !seen.insert(n) { dups.insert(n); }
    }
    println!("{dups:?}");

    let text = "привет мир";
    let vowels = text.chars().filter(|c| "аеёиоуыэюя".contains(*c)).count();
    println!("Гласных: {vowels}");

    let joined = (1..=5).map(|n| n.to_string()).collect::<Vec<_>>().join(", ");
    println!("{joined}");
}
```

</details>

## Итог

* `Vec` — основной контейнер; `get` вместо индекса, если не хочешь паники.
* `String` считает длину в байтах, индексировать нельзя.
* `HashMap` — по ключу, `BTreeMap` — по порядку, `HashSet` — уникальность.
* `iter / map / filter / collect` — ежедневный инструмент.

Дальше — дженерики, трейты, замыкания и времена жизни. Там мы научимся писать код один раз и использовать его для многих типов.
