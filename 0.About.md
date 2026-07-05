# About

**HTML** — язык разметки для веб‑страниц.

**CSS** — язык оформления (стилей) HTML.

**JS** — язык программирования.

JavaScript как язык состоит из двух логических частей:

1. ECMAScript — спецификация языка (синтаксис, типы, поведение), реализуется движками JavaScript.
2. Web/API — набор API, которые предоставляет среда выполнения (например, браузер или Node.js).

## 1.Стандарты

ECMA International — организация, поддерживающая стандарт ECMAScript (спецификация JavaScript).

Некоторые известные стандарты ECMA:

- ECMA-262 — ECMAScript (JavaScript)
- ECMA-376 — Office Open XML (OOXML)
- ECMA-119 — ISO9660

ECMAScript развивается серией релизов: ES1, ES2, ES3, ES4 (abandoned), ES5, ES6 (ES2015), ES2016, ES2017, ES2018, ES2019, ES2020, ES2021, ES2022, ES2023, ES2024 и т.д. Под «ES6+» обычно понимают современные версии языка, то есть ES2015 и новее.

### Движки JavaScript

Список популярных движков:

- V8 (Chrome, Node.js)
- SpiderMonkey (Firefox)
- JavaScriptCore (Safari)
- Chakra (старые версии Edge)
- Rhino (на JVM)

Движки, как правило, написаны на C/C++ и реализуют парсинг, интерпретацию/JIT и сборку мусора.

## 2.Среды выполнения

- Браузеры (включают HTML/CSS/JS парсеры, Rendering Engine, Network Stack и т.д.).
- Node.js, Electron, Deno, React Native.
- Встраиваемые системы (приборы, роботы и т.п.).

В браузере работают несколько подсистем:

- HTML Parser → DOM tree
- CSS Parser → CSSOM
- Rendering Engine → отрисовка
- Network Stack → HTTP/WS запросы
- JavaScript Engine (например, V8)

Среда выполнения взаимодействует с API операционной системы и предоставляет Web APIs (DOM, Fetch, WebSocket, Crypto и т.п.).

## Ссылки

[01.Lecture](https://github.com/allseenn/js/tree/main/01.Lecture)
