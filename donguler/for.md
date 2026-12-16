# For döngüsü

## Nerede karşılaştım?
Bilgisayar mühendisliği 1. sınıfta programlamaya giriş dersinde karşılaştım. Kodlama örneklerinde oldukça karşıma çıktı.

## Ne öğrendim?
For döngüsü bir işlemin tekrarlanması için kullanılır. Başlangıç değeri, devam koşulu ve her turdan sonra yapılacak artış şeklinde üç kısım parantezin içinde yer alır.

## Örnek
```
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 5; i++) {
        cout << i << endl;
    }
    return 0;
}
```
Bu kod 1'den 5'e kadar sayıları alt alta yazdırır.

## Kaynak
[cppreference: for döngüsü](https://en.cppreference.com/w/cpp/language/for)
