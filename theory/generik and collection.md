# Kotlin: Generics и коллекции — полное руководство с практикой

Эта статья — исчерпывающее руководство по обобщённому программированию (Generics) и работе с коллекциями в Kotlin. Каждый пример можно запустить в Kotlin Playground или в IDE. Теория сопровождается подробными комментариями, а в конце вас ждёт практическая часть для закрепления материала.

---

## Часть 1. Generics (Обобщённое программирование)

### 1.1. Зачем нужны Generics?

Generics позволяют создавать классы, интерфейсы и функции, которые работают с любыми типами данных, сохраняя при этом строгую типизацию. Вместо того чтобы писать отдельный класс для `Int`, отдельный для `String` и т.д., вы пишете один обобщённый класс с параметром типа `T`.

**Пример без Generics (плохо):**

```kotlin
// Приходится дублировать код для каждого типа
class IntBox(val value: Int)
class StringBox(val value: String)
// ... и так далее для каждого типа
```

**Пример с Generics (хорошо):**

```kotlin
// T — это параметр типа (type parameter).
// При создании экземпляра вместо T подставляется конкретный тип.
class Box<T>(val value: T)

fun main() {
    // Явное указание типа:
    val intBox = Box<Int>(42)          // Box<Int>
    val stringBox = Box<String>("Hi")  // Box<String>

    // Компилятор часто выводит тип сам:
    val autoBox = Box(3.14)            // Box<Double> — тип выведен автоматически

    println(intBox.value)    // 42
    println(stringBox.value) // Hi
    println(autoBox.value)   // 3.14
}
```

Обобщённые типы лежат в основе стандартной библиотеки Kotlin: `List<T>`, `Set<T>`, `Map<K, V>`, `Sequence<T>` и многие другие коллекции являются обобщёнными.

---

### 1.2. Обобщённые функции

Помимо классов и интерфейсов, обобщёнными могут быть и функции. Параметр типа указывается перед именем функции в угловых скобках.

```kotlin
// Обобщённая функция: принимает два значения типа T и возвращает T.
// T может быть любым типом: Int, String, пользовательским классом и т.д.
fun <T> identity(value: T): T {
    return value
}

// Функция, которая принимает список элементов типа T и возвращает первый элемент.
fun <T> firstOrNull(list: List<T>): T? {
    return if (list.isNotEmpty()) list[0] else null
}

fun main() {
    // Тип T выводится компилятором из аргументов
    println(identity(42))              // 42 (T = Int)
    println(identity("Hello"))         // Hello (T = String)
    println(identity(listOf(1, 2, 3))) // [1, 2, 3] (T = List<Int>)

    println(firstOrNull(listOf("a", "b"))) // a (T = String)
    println(firstOrNull(emptyList<Int>()))  // null (T = Int)
}
```

---

### 1.3. Ограничения параметров типа (Upper bounds)

Иногда нужно, чтобы параметр типа `T` был не любым типом, а только наследником определённого класса или реализовывал интерфейс. Для этого используется синтаксис `T : UpperBound`.

```kotlin
// T должен быть подтипом Comparable<T>.
// Это позволяет сравнивать элементы внутри функции.
fun <T : Comparable<T>> maxOf(a: T, b: T): T {
    return if (a > b) a else b
}

// T должен быть подтипом Number.
// Это даёт доступ к методам toDouble(), toInt() и т.д.
fun <T : Number> sum(numbers: List<T>): Double {
    var total = 0.0
    for (n in numbers) {
        total += n.toDouble()
    }
    return total
}

// Несколько ограничений через where
fun <T> copyWhenGreater(list: List<T>, threshold: T): List<String>
        where T : CharSequence,
              T : Comparable<T> {
    // T одновременно CharSequence (можно работать как со строкой)
    // и Comparable (можно сравнивать).
    return list.filter { it > threshold }.map { it.toString() }
}

fun main() {
    println(maxOf(10, 20))          // 20
    println(maxOf("apple", "banana")) // banana

    println(sum(listOf(1, 2, 3)))          // 6.0
    println(sum(listOf(1.5, 2.5, 3.0)))    // 7.0

    println(copyWhenGreater(listOf("apple", "banana", "cherry"), "b")) // [banana, cherry]
}
```

> **Важно:** по умолчанию верхняя граница — `Any?` (nullable). Если нужен non-null тип, указывайте `T : Any`.

---

### 1.4. Вариантность (Variance): `out` и `in`

Это одна из самых сложных тем в Generics. Разберём её максимально подробно.

**Инвариантность по умолчанию.** В Kotlin обобщённые типы инвариантны: `Box<Int>` не является подтипом `Box<Number>`, даже если `Int` — подтип `Number`. Это гарантирует безопасность типов, но иногда создаёт неудобства.

**Ковариантность (`out`).** Если параметр типа используется только для возврата значений (только «выход»), его можно пометить `out`. Тогда `Producer<Int>` является подтипом `Producer<Number>`.

```kotlin
// out T означает: T используется только в "выходных" позициях (возврат).
// Класс становится ковариантным по T.
class Producer<out T>(private val value: T) {
    fun get(): T = value
    // fun set(newValue: T) — НЕЛЬЗЯ, компилятор запретит:
    // T используется в "входной" позиции, что нарушает out.
}

fun main() {
    val intProducer: Producer<Int> = Producer(42)
    // Благодаря out: Producer<Int> можно присвоить Producer<Number>
    val numberProducer: Producer<Number> = intProducer
    println(numberProducer.get()) // 42
}
```

Именно поэтому `List<out T>` в Kotlin ковариантен: `List<Int>` является подтипом `List<Number>`. Но `MutableList<T>` инвариантен, потому что поддерживает и чтение, и запись.

**Контравариантность (`in`).** Если параметр типа используется только для приёма значений (только «вход»), его можно пометить `in`. Тогда `Consumer<Number>` является подтипом `Consumer<Int>`.

```kotlin
// in T означает: T используется только в "входных" позициях (параметры).
// Класс становится контравариантным по T.
class Consumer<in T> {
    fun consume(value: T) {
        println("Consumed: $value")
    }
}

fun main() {
    val numberConsumer: Consumer<Number> = Consumer()
    // Благодаря in: Consumer<Number> можно присвоить Consumer<Int>
    val intConsumer: Consumer<Int> = numberConsumer
    intConsumer.consume(42) // Consumed: 42
}
```

**Проекции типов (Type projections).** Если класс инвариантен (например, `MutableList<T>`), но в конкретной функции вы используете его только для чтения или только для записи, можно применить проекцию на месте использования.

```kotlin
// Функция читает элементы из списка, поэтому List<out T> безопасно.
// List уже ковариантен, но запись MutableList<out T> явно указывает намерение.
fun sumAll(numbers: List<out Number>): Double {
    return numbers.sumOf { it.toDouble() }
}

// Функция только добавляет элементы, поэтому MutableList<in T> безопасно.
fun <T> addAll(target: MutableList<in T>, items: List<T>) {
    target.addAll(items)
}

fun main() {
    val ints = listOf(1, 2, 3)
    println(sumAll(ints)) // 6.0

    val numbers: MutableList<Number> = mutableListOf(1, 2.5)
    addAll(numbers, listOf(3, 4))
    println(numbers) // [1, 2.5, 3, 4]
}
```

> **Правило запоминания:** `out` — только возвращаем (производим), `in` — только принимаем (потребляем). Если тип используется и там, и там — он инвариантен.

---

### 1.5. Reified type parameters (Материализованные параметры типа)

Обычные параметры типа стираются во время выполнения (type erasure), как в Java. Это значит, что внутри функции нельзя проверить `is T` или создать `T()`. Kotlin решает эту проблему с помощью `inline` + `reified`.

```kotlin
// inline функция встраивается в место вызова,
// а reified позволяет использовать T как обычный класс во время выполнения.
inline fun <reified T> isInstance(value: Any?): Boolean {
    return value is T
}

// Можно создавать экземпляры T (если есть конструктор без аргументов)
inline fun <reified T : Any> createInstance(): T {
    return T::class.java.getDeclaredConstructor().newInstance()
}

// Пример: безопасное приведение типа с информативным сообщением
inline fun <reified T> castOrNull(value: Any?): T? {
    return value as? T
}

fun main() {
    println(isInstance<String>("hello"))  // true
    println(isInstance<Int>("hello"))     // false
    println(isInstance<List<Int>>(listOf(1, 2, 3))) // true

    val str: String? = castOrNull<String>(123)
    println(str) // null
    val num: Int? = castOrNull<Int>(123)
    println(num) // 123
}
```

`reified` работает только в `inline`-функциях, потому что компилятор подставляет конкретный тип прямо в место вызова, и рефлексия не требуется.

---

## Часть 2. Коллекции в Kotlin

Kotlin предоставляет богатый набор коллекций. Все они делятся на **read-only** (только чтение) и **mutable** (изменяемые) версии.

### 2.1. List (Список)

Упорядоченная коллекция, допускающая дубликаты. Доступ по индексу.

```kotlin
fun main() {
    // Read-only список
    val readOnly: List<String> = listOf("apple", "banana", "cherry")
    println(readOnly)           // [apple, banana, cherry]
    println(readOnly[0])        // apple — доступ по индексу
    println(readOnly.first())   // apple
    println(readOnly.last())    // cherry
    // readOnly.add("date")    // Ошибка: List не имеет метода add

    // Mutable список
    val mutable: MutableList<String> = mutableListOf("apple", "banana")
    mutable.add("cherry")       // добавление
    mutable.removeAt(1)         // удаление по индексу
    mutable[0] = "apricot"      // замена элемента
    println(mutable)            // [apricot, cherry]

    // Полезные операции
    val numbers = listOf(5, 2, 8, 1, 9)
    println(numbers.sorted())          // [1, 2, 5, 8, 9]
    println(numbers.filter { it > 4 }) // [5, 8, 9]
    println(numbers.map { it * 2 })    // [10, 4, 16, 2, 18]
}
```

### 2.2. Set (Множество)

Коллекция уникальных элементов. Порядок обычно не важен (но `LinkedHashSet` сохраняет порядок вставки).

```kotlin
fun main() {
    val readOnlySet: Set<Int> = setOf(1, 2, 3, 2, 1)
    println(readOnlySet) // [1, 2, 3] — дубликаты отброшены

    val mutableSet: MutableSet<String> = mutableSetOf("a", "b", "c")
    mutableSet.add("a")    // не добавится, уже есть
    mutableSet.add("d")    // добавится
    println(mutableSet)    // [a, b, c, d]

    // Проверка вхождения — O(1) для HashSet
    println(readOnlySet.contains(2)) // true
    println(readOnlySet.contains(5)) // false

    // Операции над множествами
    val setA = setOf(1, 2, 3)
    val setB = setOf(3, 4, 5)
    println(setA union setB)        // [1, 2, 3, 4, 5] — объединение
    println(setA intersect setB)    // [3] — пересечение
    println(setA subtract setB)     // [1, 2] — разность
}
```

### 2.3. Map (Словарь)

Набор пар «ключ — значение». Ключи уникальны.

```kotlin
fun main() {
    val readOnlyMap: Map<String, Int> = mapOf(
        "apple" to 10,
        "banana" to 20,
        "cherry" to 30
    )
    println(readOnlyMap["apple"])      // 10
    println(readOnlyMap["unknown"])    // null
    println(readOnlyMap.getOrDefault("unknown", 0)) // 0

    val mutableMap: MutableMap<String, Int> = mutableMapOf("a" to 1)
    mutableMap["b"] = 2                // добавление / обновление
    mutableMap.remove("a")             // удаление
    println(mutableMap)                // {b=2}

    // Перебор
    for ((key, value) in readOnlyMap) {
        println("$key -> $value")
    }
    // apple -> 10
    // banana -> 20
    // cherry -> 30

    // Полезные операции
    println(readOnlyMap.keys)          // [apple, banana, cherry]
    println(readOnlyMap.values)        // [10, 20, 30]
    println(readOnlyMap.filterKeys { it.startsWith("b") }) // {banana=20}
    println(readOnlyMap.mapValues { it.value * 2 })        // {apple=20, banana=40, cherry=60}
}
```

### 2.4. Sequence (Последовательности) — ленивые вычисления

`Sequence<T>` — это ленивая альтернатива коллекциям. В отличие от `List`, последовательность не хранит элементы, а производит их по мере необходимости при итерации.

**Ключевое различие:**

- **Коллекции (`List`)** — **энергичные (eager)**: каждая промежуточная операция (`map`, `filter`) создаёт новую коллекцию.
- **Последовательности (`Sequence`)** — **ленивые (lazy)**: промежуточные операции не выполняются, пока не будет запрошен результат (терминальная операция).

```kotlin
fun main() {
    val numbers = (1..1_000_000).toList()

    // Энергичный подход: создаётся несколько промежуточных списков
    val eagerResult = numbers
        .filter { it % 2 == 0 }   // создаётся список из 500_000 элементов
        .map { it * it }           // создаётся ещё один список
        .take(5)                   // берём только 5
    println(eagerResult) // [4, 16, 36, 64, 100]

    // Ленивый подход через Sequence: промежуточные списки не создаются
    val lazyResult = numbers.asSequence()
        .filter { it % 2 == 0 }   // ленивая операция — ничего не выполняется
        .map { it * it }           // ленивая операция — ничего не выполняется
        .take(5)                   // терминальная операция — запускает вычисления
        .toList()
    println(lazyResult) // [4, 16, 36, 64, 100]
}
```

**Когда использовать Sequence?**

- Большие коллекции с цепочками из нескольких промежуточных операций.
- Бесконечные последовательности (например, `generateSequence`).
- Когда важна производительность и не нужно создавать промежуточные коллекции.

**Создание последовательностей:**

```kotlin
fun main() {
    // 1. Из элементов
    val seq1 = sequenceOf("a", "b", "c")
    println(seq1.toList()) // [a, b, c]

    // 2. Из коллекции
    val seq2 = listOf(1, 2, 3).asSequence()
    println(seq2.toList()) // [1, 2, 3]

    // 3. Бесконечная последовательность через generateSequence
    val oddNumbers = generateSequence(1) { it + 2 } // 1, 3, 5, 7, ...
    println(oddNumbers.take(5).toList()) // [1, 3, 5, 7, 9]

    // 4. Через функцию-генератор с yield
    fun fibonacci(): Sequence<Int> = sequence {
        var a = 0
        var b = 1
        while (true) {
            yield(a)       // выдаёт следующее значение
            val next = a + b
            a = b
            b = next
        }
    }
    println(fibonacci().take(10).toList()) // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
}
```

> **Совет:** для небольших коллекций и простых операций `List` обычно быстрее, потому что `Sequence` добавляет накладные расходы на ленивость. Sequence раскрывает потенциал на больших данных и длинных цепочках преобразований.

---

### 2.5. Сводная таблица коллекций

| Тип | Упорядоченность | Дубликаты | Доступ | Read-only / Mutable |
|---|---|---|---|---|
| `List` | Да | Да | По индексу | `listOf` / `mutableListOf` |
| `Set` | Обычно нет | Нет | По значению | `setOf` / `mutableSetOf` |
| `Map` | Нет (ключи уникальны) | Значения — да | По ключу | `mapOf` / `mutableMapOf` |
| `Sequence` | Да | Да | Итерация (лениво) | `sequenceOf` / `asSequence` |

---

## Часть 3. Практическая часть

Выполните эти задания самостоятельно. Решения можно проверить в Kotlin Playground.

### Задание 1. Обобщённый класс `Pair`

Создайте обобщённый класс `Pair<A, B>`, который хранит два значения разных типов. Добавьте метод `swap()`, возвращающий новый `Pair` с поменянными местами значениями.

```kotlin
// Ваша реализация:
class Pair<A, B>(val first: A, val second: B) {
    // TODO: реализуйте swap()
}

fun main() {
    val p = Pair("hello", 42)
    println(p.first)  // hello
    println(p.second) // 42
    // val swapped = p.swap()
    // println(swapped.first)  // 42
    // println(swapped.second) // hello
}
```

### Задание 2. Ограничение типа и сортировка

Напишите обобщённую функцию `sortedDescending(list: List<T>)`, которая возвращает новый список, отсортированный по убыванию. Параметр `T` должен быть сравним (`Comparable`).

```kotlin
// Ваша реализация:
fun <T : Comparable<T>> sortedDescending(list: List<T>): List<T> {
    // TODO
    return emptyList()
}

fun main() {
    println(sortedDescending(listOf(3, 1, 4, 1, 5))) // [5, 4, 3, 1, 1]
    println(sortedDescending(listOf("b", "a", "c"))) // [c, b, a]
}
```

### Задание 3. Ковариантность и `out`

Создайте класс `Repository<out T>` с методом `getAll(): List<T>`. Проверьте, что `Repository<String>` можно присвоить переменной типа `Repository<Any>`.

```kotlin
// Ваша реализация:
class Repository<out T>(private val items: List<T>) {
    fun getAll(): List<T> = items
}

fun main() {
    val stringRepo = Repository(listOf("a", "b"))
    // val anyRepo: Repository<Any> = stringRepo  // Должно компилироваться
    // println(anyRepo.getAll()) // [a, b]
}
```

### Задание 4. Reified: фильтрация по типу

Напишите `inline`-функцию с `reified` параметром `filterByType(list: List<Any>,): List<T>`, которая возвращает только элементы типа `T`.

```kotlin
// Ваша реализация:
inline fun <reified T> filterByType(list: List<Any>): List<T> {
    // TODO
    return emptyList()
}

fun main() {
    val mixed = listOf(1, "hello", 2.5, "world", 3)
    val strings = filterByType<String>(mixed)
    println(strings) // [hello, world]
    val ints = filterByType<Int>(mixed)
    println(ints) // [1, 3]
}
```

### Задание 5. Работа с Map: группировка

Дан список слов. Сгруппируйте их по первой букве, используя `groupBy`. Затем для каждой группы отсортируйте слова по алфавиту.

```kotlin
fun main() {
    val words = listOf("apple", "banana", "avocado", "blueberry", "cherry", "apricot")

    // Ожидаемый результат:
    // {a=[apple, apricot, avocado], b=[banana, blueberry], c=[cherry]}
    val grouped = words
        .groupBy { it.first() }
        .mapValues { (_, list) -> list.sorted() }

    println(grouped)
}
```

### Задание 6. Sequence: бесконечная последовательность

Создайте бесконечную последовательность чисел Фибоначчи через `sequence { yield(...) }` и выведите первые 15 чисел.

```kotlin
// Ваша реализация:
fun fibonacci(): Sequence<Int> = sequence {
    // TODO
    // Подсказка: используйте yield() для выдачи каждого следующего числа
}

fun main() {
    println(fibonacci().take(15).toList())
    // Ожидается: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377]
}
```

### Задание 7. Комбинированное: Generics + коллекции

Реализуйте обобщённый класс `Cache<K, V>`, который хранит пары «ключ — значение» в `MutableMap`. Добавьте методы `put(key, value)` и `get(key): V?`. Затем создайте `Cache<String, List<Int>>` и продемонстрируйте работу.

```kotlin
class Cache<K, V> {
    private val map: MutableMap<K, V> = mutableMapOf()

    fun put(key: K, value: V) {
        map[key] = value
    }

    fun get(key: K): V? = map[key]
}

fun main() {
    val cache = Cache<String, List<Int>>()
    cache.put("even", listOf(2, 4, 6))
    cache.put("odd", listOf(1, 3, 5))
    println(cache.get("even")) // [2, 4, 6]
    println(cache.get("unknown")) // null
}
```

---

## Итоги

- **Generics** позволяют писать переиспользуемый и типобезопасный код. Ключевые концепции: параметры типа `T`, ограничения `T : UpperBound`, вариантность `out`/`in`, `reified` для доступа к типу во время выполнения.
- **Коллекции** делятся на read-only и mutable. `List` — упорядоченный с дубликатами, `Set` — уникальные элементы, `Map` — пары «ключ-значение».
- **Sequence** — ленивая альтернатива коллекциям, эффективная для больших данных и цепочек преобразований.
- Практика показывает, что понимание Generics и коллекций приходит через решение реальных задач: создание обобщённых контейнеров, фильтрация по типу, группировка данных и работа с бесконечными последовательностями.
