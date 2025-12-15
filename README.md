# Static-page 
# 🚀 Hello, World! Multiverse

![Hello World Banner](https://avatars.mds.yandex.net/i?id=c881d2de9e0e0869c7ca325eb3c8f8740a679f1f-16110459-images-thumbs&n=13)

Выполнил : ИПо9581 Лехман Михаил

## 🌟 Навигация по проекту

- [📋 Описание проекта](#-описание-проекта)
- [💻 Примеры кода](#-примеры-кода)
- [📈 Диаграмма проекта](#-диаграмма-проекта)
---

## 📋 Описание проекта

**Hello, World! Multiverse** — это интерактивный образовательный проект, который демонстрирует классическую программу **"Hello, World!"** на различных языках программирования.

> 💡 **"Программа 'Hello, World!' — это первый шаг в изучении любого языка программирования, своеобразный ритуал инициации для разработчиков."** — *Брайан Керниган*

**Основные цели проекта:**
- 🎯 *Демонстрация* синтаксических различий между языками программирования
- 📚 Предоставление **наглядного примера** для начинающих програмчиков
- 🔍 Создание **справочного материала** для быстрого сравнения языков
- 🌍 Поддержка *переводов* на разные языки мира

**Особенности:**
- ⚡ Простота и понятность
- 🔄 Регулярные обновления
- 🎨 Привлекательный интерфейс


---

## 💻 Примеры кода

### Python 🐍
```python
def greet_world():
    """
    Функция приветствия на Python
    Возвращает классическое 'Hello, World!'
    """
    message = "Hello, World!"
    print(message)
    return message

if __name__ == "__main__":
    greet_world()
```
---
### Java script 📜
```// Приветствие в консоли браузера и Node.js
function helloWorld() {
    const greeting = "Hello, World!";
    console.log(greeting);
    return greeting;
}


const sayHello = () => {
    console.log("Hello, World!");
};

// Вызов функции
helloWorld();
```
---
### C++⚙️
```#include <iostream>
#include <string>

int main() {
    // Создание строки с приветствием
    std::string greeting = "Hello, World!";
    
    // Вывод в стандартный поток
    std::cout << greeting << std::endl;
    
    return 0; // Успешное завершение
}
```
---
# 📁 Исходные коды

В этой директории содержатся реализации программы "Hello, World!" на различных языках программирования.

## Доступные языки

- [Python](python/hello.py)
- [JavaScript](javascript/hello.js)
- [C++](cpp/hello.cpp)
- [Java](java/HelloWorld.java)
- [Go](go/hello.go)
- [Rust](rust/hello.rs)
- [Ruby](ruby/hello.rb)

## Как добавить новый язык

1. Создайте поддиректорию с названием языка
2. Добавьте файл с реализацией
3. Обновите этот файл со списком
4. Создайте pull request
---
# 🌍 Переводы

В этой директории содержатся переводы фразы "Hello, World!" на разные языки мира.

## Доступные переводы

- Английский: `Hello, World!`
- Русский: `Привет, Мир!`
- Испанский: `¡Hola, Mundo!`
- Китайский: `你好，世界！`
- Французский: `Bonjour, le Monde!`
- Немецкий: `Hallo, Welt!`

## Формат файлов

Каждый перевод находится в отдельном файле в формате JSON:

```json
{
  "language": "Russian",
  "native_name": "Русский",
  "translation": "Привет, Мир!",
  "code": "ru"
}
```
---
```mermaid 
graph TD
    A[Hello World Multiverse] --> B[Исходные коды]
    A --> C[Переводы]
    A --> D[Ресурсы]
    
    B --> B1[Python 🐍]
    B --> B2[JavaScript 📜]
    B --> B3[C++ ⚙️]
    B --> B4[Java ☕]
    B --> B5[Go 🐹]
    B --> B6[Rust 🦀]
    B --> B7[Ruby 💎]
    
    C --> C1[Английский 🇬🇧]
    C --> C2[Русский 🇷🇺]
    C --> C3[Испанский 🇪🇸]
    C --> C4[Китайский 🇨🇳]
    C --> C5[Французский 🇫🇷]
    C --> C6[Немецкий 🇩🇪]
    
    D --> D1[Диаграммы 📊]
    D --> D2[Иконки 🎨]
    D --> D3[Скриншоты 📸]
    D --> D4[Логотипы 🏷️]
    
    style A fill:#4285f4,color:#fff,stroke-width:3px
    style B fill:#34a853,color:#fff
    style C fill:#fbbc05,color:#fff
    style D fill:#ea4335,color:#fff```