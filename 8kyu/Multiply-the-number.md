# Multiply the number

**Ссылка:** [[Ссылка на задачу](https://www.codewars.com/kata/5708f682c69b48047b000e07/train/java)]  
**Уровень:** 8 kyu  
**Дата решения:** 12.08.2026  
**Язык:** Java

---

## 📝 Задача

[Каждое число нужно умножить на 5 в степени, равной количеству цифр в этом числе.]

---

## 💡 Моё решение

\```java
public class Kata {
  public static int multiply(int number) {
        // Шаг 1: Узнаем, сколько цифр в числе (без учета минуса)
        int digitCount = String.valueOf(Math.abs(number)).length();

        // Шаг 2: Считаем 5 в степени digitCount
        int multiplier = (int) Math.pow(5, digitCount);
              
        
        // Шаг 3: Умножаем
        return number * multiplier;
    }
}
\```

---

## 🏷️ Теги

`#codewars` `#8kyu` `#java`
