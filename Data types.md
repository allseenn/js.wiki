# Data types

Типы данных:

1. string
2. number (включая Infinity и NaN)
3. bigint
4. boolean
5. Symbol
6. undefined
7. null
8. Объектные типы данных
    - объекты
    - массивы
    - функций
        - Конструкторы
        - Коллбэки

Примитивы не являются объектами, но при вызове методов (например, `"text".toUpperCase()`) движок временно оборачивает примитив в объект‑обёртку.

## string

Строки могут быть в одинарных, двойных или обратных кавычках:

```js
let name = "Ivan";
let lastName = 'Petrov';
let fullName = `Ivan Petrov`;
```

Template literals (шаблонные литералы) в обратных кавычках поддерживают интерполяцию `${}`.

## number

Числовой тип покрывает целые и дробные числа, а также специальные значения:

```js
let int = 42;
let float = 3.14;
let bin = 0b1010;
let oct = 0o12;
let hex = 0xA;
let exp = 1.5e2;
```

Специальные значения: `Infinity`, `-Infinity`, `NaN`.

Пример с NaN:

```js
5 - '5'   // 0  (строка приводится к числу)
5 - 'a'   // NaN
Number.isNaN(5 - 'a') // true
isNaN('a') // true (старое поведение: сначала пытается привести к Number)
```

Методы числа:

- toFixed, toExponential, toLocaleString, toPrecision, toString, valueOf

### bigint

Для очень больших целых чисел используется `bigint` (суффикс `n`):

```js
let big = 9007199254740991n;
console.log(typeof big); // 'bigint'
```

BigInt не смешивается с Number в арифметике — выражение `1n + 1` вызовет TypeError; нужно явно приводить типы.

### boolean

Логический тип: `true` или `false`.

### Symbol

Уникальные идентификаторы:

```js
let id1 = Symbol('test');
let id2 = Symbol('test');
console.log(id1 === id2); // false
```

### undefined и null

`undefined` — значение по умолчанию при объявлении переменной без инициализации.

`null` — намеренно заданное «пустое» значение. Исторически `typeof null` возвращает `'object'` — это известная особенность языка.

### object

Объекты — наборы пар ключ:значение. Доступ к свойствам через `.` или `[]`:

```js
let person = { name: 'Ivan', age: 10 };
console.log(person.name); // Ivan
console.log(person['name']); // Ivan
```

#### array

Массивы — упорядоченные коллекции значений:

```js
let arr = [1, 2, 3];
console.log(arr[0]); // 1
```

#### function

Функция — callable object, может храниться в переменной или передаваться как аргумент:

```js
const add = function(a, b) {
  return a + b;
};
console.log(add.toString());
```

