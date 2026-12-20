# C++'da kullanıcıdan girdi alma

## Nerede karşılaştım?
Programlama dersinde ve dönem projemi yazarken kullanıcıdan veri almam gerektiği için karşılaştım.

## Ne öğrendim?
C++'da kullanıcıdan klavyeyle veri almak için cin kullanılıyor. cin >> değişken yazınca girilen değer o değişkene atanıyor.

## Örnek
```
#include <iostream>
using namespace std;

int main() {
    int yas;
    cout << "Yasinizi girin: ";
    cin >> yas;
    cout << "Girdiginiz yas: " << yas << endl;
    return 0;
}
```

## Kaynak
[cppreference - std::cin](https://en.cppreference.com/w/cpp/io/cin)
