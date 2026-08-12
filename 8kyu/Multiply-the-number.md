# Multiply the number

**Ссылка:** [Multiply the number — Codewars](https://www.codewars.com/kata/5708f682c69b48047b000e07/train/java)  
**Уровень:** 8 kyu  
**Дата решения:** 12.08.2026  
**Язык:** Java

---

## 📝 Задача

Дано число. Нужно умножить его на 5 в степени, равной количеству цифр в этом числе.

**Примеры:**
- `multiply(5)` → 5 × 5¹ = 25
- `multiply(10)` → 10 × 5² = 250
- `multiply(-3)` → -3 × 5¹ = -15

---

## 💡 Моё решение

```java
public class Kata {
    public static int multiply(int number) {
        // Шаг 1: Узнаем, сколько цифр в числе (без учёта знака минус)
        int digitCount = String.valueOf(Math.abs(number)).length();

        // Шаг 2: Считаем 5 в степени digitCount
        int multiplier = (int) Math.pow(5, digitCount);

        // Шаг 3: Умножаем исходное число на множитель
        return number * multiplier;
    }
}

---

## 🔍 Что я узнала / закрепила

ath.abs() — возвращает модуль числа (убирает минус). Это удобно, чтобы считать количество цифр в отрицательном числе.

Math.pow(a, b) — возводит a в степень b. Здесь важно: возвращает double, поэтому нужно явное приведение к int.

String.valueOf().length() — простой способ посчитать количество цифр в числе.

---

## 📊 Проверка (Тесты)

\```
multiply(5)     → 25   // 5 × 5¹ = 25
multiply(10)    → 250  // 10 × 5² = 250
multiply(-3)    → -15  // -3 × 5¹ = -15
multiply(100)   → 2500 // 100 × 5³ = 100 × 125 = 12500
\```

---

## 🏷️ Теги

`#codewars` `#8kyu` `#java` `#математика` `#строки`
