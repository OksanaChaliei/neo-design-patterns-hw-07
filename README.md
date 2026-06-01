# neo-design-patterns-hw-07

## Домашнє завдання з Design Patterns

Цей проєкт реалізує систему генерації документів у різних форматах:

- Markdown
- HTML
- Plain Text

У проєкті використано два структурні патерни:

- Composite
- Bridge


## Структура проєкту

```txt
src/
├── interfaces/
│   ├── DocNode.ts
│   └── DocRenderer.ts
├── renderers/
│   ├── BaseRenderer.ts
│   ├── HTMLRenderer.ts
│   ├── MarkdownRenderer.ts
│   └── PlainTextRenderer.ts
├── nodes/
│   ├── List.ts
│   ├── Paragraph.ts
│   └── Section.ts
├── factories/
│   └── RendererFactory.ts
└── main.ts
```


## Де використано Composite

Патерн Composite реалізовано у класі `Section`.

`Section` є елементом документа, бо реалізує інтерфейс `DocNode`, але також може містити інші елементи:

- `Paragraph`
- `List`
- інші `Section`

Тобто документ будується як дерево.


## Де використано Bridge

Патерн Bridge реалізовано через інтерфейс `DocRenderer`.

Елементи документа не знають, у якому форматі вони будуть виведені. Форматування делегується рендерам:

- `MarkdownRenderer`
- `HTMLRenderer`
- `PlainTextRenderer`

Завдяки цьому одна й та сама структура документа може бути виведена у різних форматах.


## Встановлення

```bash
npm install
```


## Запуск

### Markdown

```bash
npx ts-node src/main.ts markdown output.md
```

### HTML

```bash
npx ts-node src/main.ts html output.html
```

### Plain Text

```bash
npx ts-node src/main.ts plain output.txt
```

Якщо шлях до файлу не передати, результат буде виведено в консоль:

```bash
npx ts-node src/main.ts markdown
```


## Приклад виводу Markdown

```md
# Структурні патерни

## Основні патерни

Розглянемо два важливих структурних патерни.

## Composite

Дозволяє створювати деревоподібні структури об'єктів.

- Спрощує структуру
- Гнучкий код
- Легка підтримка

## Bridge

Розділяє абстракцію та реалізацію.

- Незалежні зміни
- Краща масштабованість
```


## Технології

- TypeScript
- Node.js
- ts-node
- Composite Pattern
- Bridge Pattern