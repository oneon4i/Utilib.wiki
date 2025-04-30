## Как использовать?
#### Шаг номер 1
```cpp
#include "Utilib/Utilib.h"
```
Подключаем заголовочный файл
#### Шаг номер 2
```cpp
#include "Utilib/Utilib.h"

using namespace ascii;
```
Подключаем пространство имён ascii для art
#### Шаг номер 3
```cpp
#include "Utilib/Utilib.h"

using namespace ascii;

int main()
{

}
```
Объявляем main функцию 
#### Шаг номер 4
```cpp
#include "Utilib/Utilib.h"

using namespace ascii;

int main()
{
    Ascii font = Ascii(boomer);
    font.print("Hello word");
}
```
```
4.1 Создаётся объект font класса Ascii 
4.1.1 Ascii(boomer); передаём названия стиля(больше стилей можно посмотреть по ссылке)
4.2 У объекта font вызывается метод print
4.3 Метод принимает строку "Hello world" 
4.4 Выводит эту строку ASCII-арт шрифтом
```
Результат:
```cpp
 _   _            _    _                                            _        _                      
| | | |          | |  | |                                          | |      | |                     
| |_| |    ___   | |  | |    ___       __      __    ___     _ _   | |    __| |                     
|  _  |   / _ \  | |  | |   / _ \      \ \ /\ / /   / _ \   | '_|  | |   / _` |                     
| | | |  |  __/  | |  | |  | (_) |      \ V  V /   | (_) |  | |    | |  | (_| |                     
\_| |_/   \___|  |_|  |_|   \___/        \_/\_/     \___/   |_|    |_|   \__,_|                                                                                                                         
```
