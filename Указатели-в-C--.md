# Указатели 

```C
#include <iostream>
using namespace std;
// * - операция разыменования, то есть
// взятие значения по указателю
// & - операция взятия адреса
// передача аргумента в функцию через ссылку, то есть
// в a и в b будут лежать настоящие переменные
struct User {
    int age;
    double height;
};

int swap1(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}
int swap2(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
int main() {
    // объявление переменной
    double x = 5.5;
    // pointerX - указатель, переменная
    // которая содержит адрес другой переменной
    double *pointerX = &x;
    cout << "Variable " <<  x << endl;
    cout << "Address " << pointerX << endl;
    cout << "Size " << sizeof(x) << endl;
    cout << "Size of Address " << sizeof(pointerX) << endl;
    cout << "Value by pointer " << *pointerX << endl;
    cout << "Address of pointer " << &pointerX << endl;
    cout << "___________________" << endl;

    int m = 10;
    int n = 5;
    // swap1(m, n);
    swap2(&m, &n);
    cout << m << " " << n << endl;
    cout << "___________________" << endl;

    /*
     * Объявление указателя
     * int *p = &x;
     * p - указатель
     * *p - значение по указателю
     */
    User user;
    user.age = 24;
    user.height = 185;
    cout << "Size of user " << sizeof(user) << endl;
    
    // java
    User *pointerUser = new User;
    pointerUser->age = 27;
    pointerUser->height = 170;
    
    return 0;
}
```