### StringBuilder 
```cpp
    StringBuilder sb;

    // Добавим строки и числа
    sb.append("Привет, ")
      .append("мир!")
      .append(" Число: ")
      .append(42);

    std::cout << "После append: " << sb.toString() << std::endl;

    // Вставим строку
    sb.insert(7, "прекрасный ");

    std::cout << "После insert: " << std::string(sb) << std::endl;

    // Получим длину
    std::cout << "Длина строки: " << sb.length() << std::endl;

    // Проверим пустоту
    std::cout << "Пуста ли строка? " << (sb.empty() ? "да" : "нет") << std::endl;

    // Очистим строку
    sb.clear();

    std::cout << "После clear: '" << sb.toString() << "'" << std::endl;
    std::cout << "Пуста ли строка? " << (sb.empty() ? "да" : "нет") << std::endl;

```