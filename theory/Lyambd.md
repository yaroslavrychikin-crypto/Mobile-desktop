Kotlin: Лямбда-выражения — полное руководство с практикой

Лямбда-выражения — одна из ключевых возможностей Kotlin. Они лежат в основе функционального стиля, стандартных функций расширения (map, filter, apply, let и др.) и делают код компактным и выразительным. В этой статье — теория с максимально подробными запускаемыми примерами и практическая часть для закрепления.

---

Часть 1. Основы лямбда-выражений

1.1. Что такое лямбда?

Лямбда-выражение — это анонимная функция: блок кода, который можно передавать как значение, присваивать переменной и вызывать. В Kotlin лямбда записывается в фигурных скобках.

```kotlin
fun main() {
    // Лямбда, которая принимает два Int и возвращает их сумму.
    // Слева от стрелки -> параметры, справа — тело (последнее выражение — результат).
    val sum: (Int, Int) -> Int = { a: Int, b: Int -> a + b }

    // Вызов лямбды как обычной функции: переменная(...)
    println(sum(2, 3)) // 5
}
```

Здесь (Int, Int) -> Int — тип функции: «функция, принимающая два Int и возвращающая Int». Лямбда — это значение этого типа.

1.2. Формы записи лямбд

```kotlin
fun main() {
    // 1. Полная форма: явные типы параметров и тело-выражение
    val full: (Int, Int) -> Int = { x: Int, y: Int -> x + y }
    println(full(1, 2)) // 3

    // 2. Типы параметров выводятся из ожидаемого типа
    val inferred: (Int, Int) -> Int = { x, y -> x + y }
    println(inferred(1, 2)) // 3

    // 3. Лямбда без параметров
    val noArgs: () -> Unit = { println("Hello!") }
    noArgs() // Hello!

    // 4. Единственный параметр — доступен через неявное имя it
    val double: (Int) -> Int = { it * 2 }
    println(double(21)) // 42

    // 5. Многострочное тело: последнее выражение — результат
    val describe: (Int) -> String = { n ->
        if (n > 0) "positive"
        else if (n < 0) "negative"
        else "zero"
    }
    println(describe(5))  // positive
    println(describe(-3)) // negative
    println(describe(0))  // zero

    // 6. Явный return внутри лямбды запрещён без метки (см. раздел 3.3)
    // val bad: (Int) -> Int = { return it } // Ошибка компиляции
}
```

1.3. Лямбда как значение: переменные и коллекции

Лямбды — это полноценные значения первого класса: их можно хранить в переменных, списках, возвращать из функций.

```kotlin
fun main() {
    // Список лямбд типа (Int) -> Int
    val operations: List<(Int) -> Int> = listOf(
        { it + 1 },   // прибавить 1
        { it * 2 },   // умножить на 2
        { it * it }   // возвести в квадрат
    )

    val value = 5
    // Применяем каждую лямбду к значению
    for (op in operations) {
        println(op(value)) // 6, 10, 25
    }

    // Лямбда как значение Map: имя операции -> функция
    val ops: Map<String, (Int) -> Int> = mapOf(
        "inc" to { x: Int -> x + 1 },
        "double" to { x: Int -> x * 2 }
    )
    println(ops["inc"]!!(10))    // 11
    println(ops["double"]!!(10)) // 20
}
```

---

Часть 2. Функции высшего порядка (Higher-Order Functions)

Функция высшего порядка — функция, которая принимает другую функцию как параметр и/или возвращает функцию как результат.

2.1. Приём лямбды как параметра

```kotlin
// Функция высшего порядка: принимает лямбду action: () -> Unit
// и вызывает её указанное количество раз.
fun repeat(times: Int, action: () -> Unit) {
    for (i in 1..times) {
        action()
    }
}

// Принимает лямбду transform и применяет её к каждому элементу
fun <T, R> List<T>.myMap(transform: (T) -> R): List<R> {
    val result = mutableListOf<R>()
    for (item in this) {
        result.add(transform(item)) // вызываем переданную лямбду
    }
    return result
}

fun main() {
    // Лямбда передаётся последним аргументом — работает trailing lambda синтаксис
    repeat(3) {
        println("Привет") // печатается 3 раза
    }

    val nums = listOf(1, 2, 3, 4)
    val squares = nums.myMap { it * it }
    println(squares) // [1, 4, 9, 16]
}
```

2.2. Возврат лямбды из функции

```kotlin
// Функция возвращает функцию типа (Int) -> Int.
// В зависимости от флага возвращается одна из двух лямбд.
fun getOperation(isAdd: Boolean): (Int) -> Int {
    return if (isAdd) {
        { x -> x + 1 }   // лямбда-значение
    } else {
        { x -> x - 1 }
    }
}

// Фабрика лямбд: возвращает лямбду, умножающую на заданный множитель.
// factor "захватывается" лямбдой (closure, см. раздел 3.2).
fun multiplier(factor: Int): (Int) -> Int = { x -> x * factor }

fun main() {
    val add = getOperation(true)
    val sub = getOperation(false)
    println(add(10)) // 11
    println(sub(10)) // 9

    val triple = multiplier(3)
    println(triple(7)) // 21 — использует захваченный factor = 3
}
```

2.3. Trailing lambda (лямбда в конце вызова)

Если последний параметр функции — функция, лямбду можно вынести за скобки. Это стандартный идиоматичный синтаксис Kotlin.

```kotlin
// Обычная функция с двумя параметрами: первым — число, вторым — лямбда.
fun process(value: Int, action: (Int) -> Unit) {
    action(value)
}

fun main() {
    // Полный синтаксис:
    process(10, { x -> println(x) })

    // Trailing lambda: лямбда за скобками
    process(10) { x -> println(x) }

    // Если лямбда — единственный параметр, скобки можно опустить
    run { println("Блок кода как лямбда") }
}
```

2.4. Ссылки на функции (Function references)

Вместо лямбды можно передать ссылку на существующую функцию через ::.

```kotlin
// Обычная функция
fun isEven(n: Int): Boolean = n % 2 == 0

class Greeter {
    fun greet(name: String): String = "Hello, $name"
}

fun main() {
    val nums = listOf(1, 2, 3, 4, 5, 6)

    // Лямбда:
    println(nums.filter { isEven(it) }) // [2, 4, 6]
    // Ссылка на функцию (top-level):
    println(nums.filter(::isEven))      // [2, 4, 6]

    // Ссылка на метод экземпляра: instance::method
    val greeter = Greeter()
    val greetFunc: (String) -> String = greeter::greet
    println(greetFunc("Kotlin")) // Hello, Kotlin

    // Ссылка на метод класса: ClassName::method (для членов, принимающих receiver)
    val ref: (Greeter, String) -> String = Greeter::greet
    println(ref(greeter, "World")) // Hello, World

    // Ссылка на конструктор: ::ClassName
    val boxFactory: (Int) -> Box = ::Box
    println(boxFactory(42).value) // 42
}

class Box(val value: Int)
```

---

Часть 3. Продвинутые возможности

3.1. Неявный параметр it

Если у лямбды ровно один параметр и его тип выводится, можно не объявлять его явно — он доступен как it.

```kotlin
fun main() {
    val nums = listOf(1, 2, 3, 4, 5)

    // Явный параметр:
    println(nums.filter { x -> x > 2 }) // [3, 4, 5]
    // Неявный it:
    println(nums.filter { it > 2 })     // [3, 4, 5]

    // ВНИМАНИЕ: если параметров два и более, it не используется — нужны имена
    val pairs = listOf(1 to "a", 2 to "b")
    // println(pairs.map { it.second }) // Ок: it — это пара целиком (один параметр!)
    println(pairs.map { (num, str) -> "$num:$str" }) // [1:a, 2:b] — деструктуризация

    // Вложенные лямбды с it: внутренний it перекрывает внешний — избегайте путаницы
    val matrix = listOf(listOf(1, 2), listOf(3, 4))
    // Плохо: it неоднозначен
    // matrix.forEach { row -> row.forEach { println(it) } } // лучше явно row
    matrix.forEach { row -> row.forEach { cell -> println(cell) } }
}
```

3.2. Замыкания (Closures)

Лямбда может захватывать переменные из внешней области видимости и даже изменять их. Такая лямбда вместе с захваченным окружением называется замыканием.

```kotlin
fun makeCounter(): () -> Int {
    var count = 0            // локальная переменная внешней функции
    return {
        count++              // лямбда захватывает и изменяет count
        count
    }
}

fun main() {
    val counter1 = makeCounter()
    println(counter1()) // 1
    println(counter1()) // 2
    println(counter1()) // 3

    // Каждый вызов makeCounter создаёт независимую переменную count
    val counter2 = makeCounter()
    println(counter2()) // 1
    println(counter1()) // 4 — у первого счётчика своё состояние
}
```

3.3. Возврат из лямбды: локальный и нелокальный

В Kotlin return без метки внутри лямбды возвращает из внешней функции (нелокальный возврат). Это разрешено только для inline-функций (например, forEach, run, let). Для локального выхода из лямбды используется метка return@label.

```kotlin
fun main() {
    val nums = listOf(1, 2, 3, 4, 5)

    // Локальный возврат из лямбды с меткой:
    // return@forEach выходит только из текущей итерации (как continue)
    nums.forEach { n ->
        if (n == 3) return@forEach
        print("$n ") // 1 2 4 5
    }
    println()

    // Метка может быть явной: label@ { ... return@label ... }
    nums.forEach loop@{ n ->
        if (n == 3) return@loop
        print("$n ") // 1 2 4 5
    }
    println()

    // Нелокальный возврат: return без метки выходит из функции main
    // (работает, потому что forEach — inline-функция)
    fun findFirstEven(): Int {
        nums.forEach { n ->
            if (n % 2 == 0) return n   // возврат из findFirstEven!
        }
        return -1
    }
    println(findFirstEven()) // 2
}
```

Важно: нелокальный return в лямбде, переданной в не-inline функцию, запрещён компилятором. Для обычных (не-inline) функций используйте return@label или возврат значения.

3.4. Лямбды с получателем (Lambda with receiver)

Тип T.() -> R — функция, у которой есть receiver (получатель) типа T. Внутри лямбды члены T доступны без квалификатора this, как в теле метода. Это основа apply, run, with.

```kotlin
// Функция высшего порядка: принимает лямбду с receiver типа StringBuilder.
fun buildString(builderAction: StringBuilder.() -> Unit): String {
    val sb = StringBuilder()
    sb.builderAction() // вызываем лямбду, где this = sb
    return sb.toString()
}

class Person {
    var name: String = ""
    var age: Int = 0
}

// Лямбда с receiver Person.() -> Unit
fun person(block: Person.() -> Unit): Person {
    val p = Person()
    p.block() // this внутри block — это p
    return p
}

fun main() {
    // Внутри лямбды append доступен без "sb."
    val s = buildString {
        append("Hello")
        append(", ")
        append("Kotlin!")
    }
    println(s) // Hello, Kotlin!

    // Внутри лямбды name и age доступны без "p."
    val p = person {
        name = "Alice"
        age = 30
    }
    println("${p.name}, ${p.age}") // Alice, 30
}
```

Отличие T.() -> R от (T) -> R:

```kotlin
fun main() {
    // (String) -> Int: параметр передаётся явно
    val len1: (String) -> Int = { s -> s.length }
    println(len1("abc")) // 3

    // String.() -> Int: строка — receiver, доступна как this
    val len2: String.() -> Int = { length }
    println("abc".len2()) // 3 — вызов через receiver
}
```

---

Часть 4. Стандартные функции с лямбдами: let, run, with, apply, also

Это функции из стандартной библиотеки, принимающие лямбды (часто с receiver). Они часто взаимозаменяемы, но имеют разное назначение.

```kotlin
class User(var name: String, var age: Int) {
    fun greet() = "Hi, $name!"
    override fun toString() = "User(name=$name, age=$age)"
}

fun main() {
    val user = User("Alice", 30)

    // let: T.let { it -> R } — it = объект, возвращает результат лямбды.
    // Удобно для null-безопасных цепочек и преобразований.
    val nameLen: Int? = user.let { it.name.length }
    println(nameLen) // 5

    val nullable: String? = "hello"
    nullable?.let { println("Длина: ${it.length}") } // Длина: 5

    // run: T.run { this -> R } — this = объект, возвращает результат лямбды.
    val greeting = user.run { greet() }
    println(greeting) // Hi, Alice!

    // with: with(T) { this -> R } — не расширение, а обычная функция.
    val info = with(user) {
        "$name is $age years old"
    }
    println(info) // Alice is 30 years old

    // apply: T.apply { this -> T } — настраивает объект, возвращает сам объект.
    val configured = User("Bob", 0).apply {
        age = 25
    }
    println(configured) // User(name=Bob, age=25)

    // also: T.also { it -> T } — побочное действие, возвращает сам объект.
    val checked = user.also { println("Before: $it") }
    println(checked) // Before: User(name=Alice, age=30) → User(name=Alice, age=30)
}
```

Шпаргалка по выбору функции:

Функция Ссылка на объект Возвращает Типичное применение
let it результат лямбды ?.let для nullable, преобразования
run this результат лямбды вычисление результата в контексте
with this результат лямбды работа с объектом без цепочки
apply this сам объект конфигурация объекта
also it сам объект побочные действия (логирование)

---

Часть 5. Лямбды и коллекции

Лямбды — язык функциональных операций над коллекциями. Вот наиболее востребованные функции.

```kotlin
fun main() {
    val nums = listOf(1, 2, 3, 4, 5, 6)

    // map: преобразовать каждый элемент
    println(nums.map { it * it })               // [1, 4, 9, 16, 25, 36]

    // filter: оставить элементы по условию
    println(nums.filter { it % 2 == 0 })        // [2, 4, 6]

    // flatMap: преобразовать каждый элемент в список и «сгладить»
    println(listOf(listOf(1, 2), listOf(3, 4)).flatMap { it }) // [1, 2, 3, 4]

    // forEach: выполнить действие для каждого элемента
    nums.forEach { print("$it ") }              // 1 2 3 4 5 6
    println()

    // any / all / none: проверки предикатом
    println(nums.any { it > 5 })                // true
    println(nums.all { it > 0 })                // true
    println(nums.none { it > 10 })              // true

    // find / firstOrNull: первый подходящий элемент
    println(nums.find { it % 2 == 0 })          // 2
    println(nums.firstOrNull { it > 100 })      // null

    // count: количество элементов по условию
    println(nums.count { it % 2 == 0 })         // 3

    // reduce: накопить значение без начального аккумулятора
    println(nums.reduce { acc, n -> acc + n })  // 21

    // fold: накопить значение с начальным аккумулятором
    println(nums.fold(100) { acc, n -> acc + n }) // 121

    // groupBy: сгруппировать по ключу
    println(nums.groupBy { it % 2 })            // {1=[1, 3, 5], 0=[2, 4, 6]}

    // sortedBy: отсортировать по вычисляемому ключу
    println(listOf("apple", "kiwi", "banana").sortedBy { it.length }) // [kiwi, apple, banana]

    // associate: собрать Map из элементов
    println(nums.associate { it to it * it })   // {1=1, 2=4, 3=9, 4=16, 5=25, 6=36}

    // takeWhile / dropWhile: взять/отбросить, пока выполняется условие
    println(nums.takeWhile { it < 4 })          // [1, 2, 3]
    println(nums.dropWhile { it < 4 })          // [4, 5, 6]
}
```

---

Часть 6. Практическая часть

Выполните задания самостоятельно. Все примеры запускаются в Kotlin Playground.

Задание 1. Базовая лямбда

Напишите лямбду isPositive: (Int) -> Boolean, возвращающую true, если число больше нуля. Проверьте её на нескольких значениях.

```kotlin
// Ваша реализация:
val isPositive: (Int) -> Boolean = { /* TODO */ false }

fun main() {
    // println(isPositive(5))   // true
    // println(isPositive(0))   // false
    // println(isPositive(-3))  // false
}
```

Задание 2. Своя функция высшего порядка

Реализуйте функцию applyTwice(x: Int, f: (Int) -> Int): Int, которая применяет функцию f к x дважды: f(f(x)).

```kotlin
// Ваша реализация:
fun applyTwice(x: Int, f: (Int) -> Int): Int {
    // TODO
    return x
}

fun main() {
    // println(applyTwice(3) { it * 2 })   // 12  (3*2=6, 6*2=12)
    // println(applyTwice(5) { it + 1 })   // 7   (5+1=6, 6+1=7)
}
```

Задание 3. Замыкание-счётчик

Напишите функцию makeAccumulator(start: Int): (Int) -> Int, возвращающую лямбду, которая прибавляет переданное значение к накопленной сумме и возвращает её.

```kotlin
// Ваша реализация:
fun makeAccumulator(start: Int): (Int) -> Int {
    // TODO
    return { it }
}

fun main() {
    // val acc = makeAccumulator(10)
    // println(acc(5))   // 15
    // println(acc(3))   // 18
    // println(acc(10))  // 28
}
```

Задание 4. Лямбда с получателем

Реализуйте функцию configurePerson(block: Person.() -> Unit): Person, которая создаёт Person, применяет к нему block и возвращает его.

```kotlin
class Person {
    var name: String = ""
    var age: Int = 0
    override fun toString() = "Person(name=$name, age=$age)"
}

// Ваша реализация:
fun configurePerson(block: Person.() -> Unit): Person {
    // TODO
    return Person()
}

fun main() {
    // val p = configurePerson {
    //     name = "Ivan"
    //     age = 25
    // }
    // println(p) // Person(name=Ivan, age=25)
}
```

Задание 5. Цепочка операций над коллекцией

Дан список чисел. С помощью лямбд и функций коллекций:

1. оставьте только чётные,
2. возведите каждое в квадрат,
3. отсортируйте по убыванию,
4. возьмите первые 3,
5. выведите результат.

```kotlin
fun main() {
    val nums = listOf(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5)

    // Ожидаемый результат: [64, 36, 16]
    val result = nums
        // TODO: допишите цепочку

    // println(result)
}
```

Задание 6. Нелокальный возврат

Напишите функцию firstMultipleOf(list: List<Int>, divisor: Int): Int?, которая возвращает первый элемент, кратный divisor, используя нелокальный return внутри forEach. Если такого нет — вернуть null.

```kotlin
// Ваша реализация:
fun firstMultipleOf(list: List<Int>, divisor: Int): Int? {
    // TODO: используйте forEach и return
    return null
}

fun main() {
    // println(firstMultipleOf(listOf(5, 7, 12, 15), 3)) // 12
    // println(firstMultipleOf(listOf(5, 7), 3))         // null
}
```

Задание 7. Комбинированное: фильтрация и преобразование

Дан список слов. С помощью лямбд:

1. оставьте слова длиннее 3 символов,
2. переведите их в верхний регистр,
3. сгруппируйте по первой букве,
4. выведите результат.

```kotlin
fun main() {
    val words = listOf("kotlin", "is", "fun", "and", "powerful", "language")

    // Ожидаемый результат:
    // {K=[KOTLIN], F=[FUN], P=[POWERFUL], L=[LANGUAGE]}
    val result = words
        // TODO: допишите цепочку

    // println(result)
}
```

Задание 8. Своя функция myAlso

Реализуйте обобщённую функцию расширения T.myAlso(block: (T) -> Unit): T, которая выполняет block над объектом и возвращает сам объект. Продемонстрируйте работу.

```kotlin
// Ваша реализация:
fun <T> T.myAlso(block: (T) -> Unit): T {
    // TODO
    return this
}

fun main() {
    // val result = "hello".myAlso { println("Длина: ${it.length}") }
    // println(result) // Длина: 5 → hello
}
```

---

Итоги

· Лямбда — анонимная функция-значение. Синтаксис: { параметры -> тело }, последнее выражение — результат.
· Функции высшего порядка принимают и/или возвращают лямбды; trailing lambda позволяет вынести лямбду за скобки.
· it — неявное имя единственного параметра; замыкания захватывают внешние переменные.
· return@label — локальный выход из лямбды; нелокальный return возможен только в inline-функциях.
· Лямбды с receiver (T.() -> R) лежат в основе apply, run, with.
· Стандартные функции let, run, with, apply, also различаются ссылкой (it/this) и возвращаемым значением.
· Коллекции используют лямбды в map, filter, fold, groupBy и десятках других операций.
