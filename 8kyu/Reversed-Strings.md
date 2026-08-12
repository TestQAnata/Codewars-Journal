# Reversed Strings

**Ссылка:** [Reversed Strings — Codewars](https://www.codewars.com/kata/5168bb5dfe9a00b126000018/train/java)  
**Уровень:** 8 kyu  
**Дата решения:** 13.08.2026  
**Язык:** Java

---

## 📝 Задача

Написать функцию, которая принимает строку и возвращает её в перевёрнутом виде.

**Примеры:**
- `solution("world")` → `"dlrow"`
- `solution("hello")` → `"olleh"`

---

## 💡 Моё решение

```java
public class Kata {
    public static String solution(String str) {
        // Преобразуем строку в массив символов
        char[] chars = str.toCharArray();
        
        // Переворачиваем массив
        String reversed = "";
        for (int i = chars.length - 1; i >= 0; i--) {
            reversed += chars[i];
        }
        
        return reversed;
    }
}
```

---

## 🔍 Что я узнала / закрепила
String.toCharArray() — удобный метод для работы с отдельными символами строки.

Проход по массиву с конца (обратный цикл for) — базовый, но важный паттерн.

String в Java неизменяем. Строки конкатенируются через +, но для больших объёмов лучше использовать StringBuilder (узнала из других решений).

---

## 💡 Альтернативное решение (более элегантное)
```java
public class Kata {
    public static String solution(String str) {
        return new StringBuilder(str).reverse().toString();
    }
}
```

Этот вариант короче и делает то же самое с помощью встроенного метода reverse() у StringBuilder.

---
## 📊 Проверка (Тесты)

solution("world")   → "dlrow"
solution("hello")   → "olleh"
solution("")        → ""
solution("a")       → "a"
solution("abcde")   → "edcba"

---

## 🏷️ Теги
'#codewars' '#8kyu' '#java' '#строки' '#массивы'
