# C++ Pointer (İşaretçi)

## Nerede karşılaştım?
Bilgisayar mühendisliği 1. sınıf C++ programlama dersinde ve bellek yönetimi konularını çalışırken karşılaştım.

## Ne öğrendim?
Pointer (işaretçi), bir değerin kendisini değil, o değerin bellekteki adresini tutan özel bir değişkendir. Bir değişkenin adresini almak için `&`, o adresteki değere ulaşmak için `*` operatörü kullanılır.

## Örnek
int sayi = 10;
int* ptr = &sayi; // sayi değişkeninin bellek adresini tutar
cout << "Sayinin degeri: " << sayi << endl;
cout << "Sayinin adresi: " << ptr << endl;
cout << "Pointer uzerinden deger: " << *ptr << endl;

## Kaynak
[W3Schools - C++ Pointers](https://www.w3schools.com/cpp/cpp_pointers.asp)
