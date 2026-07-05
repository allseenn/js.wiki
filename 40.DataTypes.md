# Data types

8 основных типов данных:

1. string
2. number (включая Infinity и NaN)
3. bigint
4. boolean
5. symbol
6. undefined
7. null
8. Объектные типы данных
   - объекты
   - массивы
   - функции
     - Конструкторы
     - Коллбэки

Примитивы не являются объектами, но при вызове методов (например, `"text".toUpperCase()`) движок временно оборачивает примитив в объект-обёртку.

## 1.string

Строки могут быть заключены в одинарные, двойные или обратные кавычки:

```js
let name = "Ivan";
typeof name; // string
let lastName = 'Petrov';
typeof lastName; // string
let fullName = `Ivan Petrov`;
typeof fullName; // string
```

Template literals (шаблонные литералы) в обратных кавычках поддерживают интерполяцию \``${}`\`:

```js
let name = "Ivan";
console.log(`Hi, my name is ${name}`) // Hi, my name is Ivan
```

## 2.number

Числовой тип охватывает целые и дробные числа, а также специальные значения:

```js
let int = 42;
typeof int; // number
let float = 3.14;
typeof float; // number
let bin = 0b1010;
typeof bin; // number
let oct = 0o12;
typeof oct; // number
let hex = 0xA;
typeof hex; // number
let exp = 1.5e2;
typeof exp; // number
```

Специальные значения: `Infinity`, `-Infinity`, `NaN`:

```js
let inf = Infinity;
typeof inf; // number
let negInf = -Infinity;
typeof negInf; // number
let nan = NaN;
typeof nan; // number
```

Пример с NaN:

```js
5 - '5'   // 0  (строка приводится к числу)
5 - 'a'   // NaN
Number.isNaN(5 - 'a') // true
isNaN('a') // true (старое поведение: сначала пытается привести к Number)
```

### Методы number

- toFixed, toExponential, toLocaleString, toPrecision, toString, valueOf

## 3.bigint

Для очень больших целых чисел используется `bigint` (суффикс `n`):

```js
let big = 9007199254740991n;
typeof big; // 'bigint'
```

BigInt не смешивается с Number в арифметике — выражение `1n + 1` вызовет TypeError; необходимо явно приводить типы.

## 4.boolean

Логический тип: `true` или `false`.

```js
let bool = true;
typeof bool; // boolean
```

## 5.symbol

Уникальные идентификаторы:

```js
let id1 = Symbol('test');
let id2 = Symbol('test');
console.log(id1 === id2); // false
```

## 6.undefined

`undefined` — значение по умолчанию при объявлении переменной без инициализации.

```js
let name;
typeof name; // undefined
```

## 7.null

`null` — намеренно заданное «пустое» значение. Исторически `typeof null` возвращает `'object'` — это известная особенность языка.

```js
let name = null;
typeof name; // object
```

## 8.object

Объекты — наборы пар ключ:значение. Доступ к свойствам осуществляется через `.` или `[]`:

```js
let person = { name: 'Ivan', age: 10 };
typeof person; // object
console.log(person.name); // Ivan
console.log(person['name']); // Ivan
```

### array

Массивы — упорядоченные коллекции значений:

```js
let arr = [1, 2, 3];
typeof arr; // object
console.log(arr[0]); // 1
```

### function

Функция — вызываемый объект, который может храниться в переменной или передаваться как аргумент:

```js
const add = function(a, b) {
  return a + b;
};

typeof add; // function
console.log(add.toString());
```
