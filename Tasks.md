## Task 15

```
Реализовать класс MyScanner с методами

class MyScanner {
	private FileInputStream input;

	public MyScanner(String name) {
		try {
				input = new FileInputStream(name);
			} catch (Exception e) {
				e.printStackTrace();
			}
	}
		
	public String nextLine() {

	}	

	public int nextInt() {

	}
}
```

# Task 16

```
Описать класс IntegersList - список чисел
В нем сделать два метода:
IntegerList map(Function function);
IntegerList filter(Predicate predicate)

Function - интерфейс, который преобразует одно число в другое
Predicate - отвечает да или нет для какого-либо числа.

Задача: Реализовать список чисел, наполнить его числами. Преобразовать все числа в сумму их цифр
Отфильтровать все нечетные числа из списка и вывести на экран
```

## Task 17

```
owners.txt
ID ИМЯ_ФАМИЛИЯ_ОТЧЕСТВО ВОЗРАСТ ГОРОД

orders.txt
ID ID_OWNER НАЗВАНИЕ_ЗАКАЗА ВЕС

Задача:
Реализовать класс ShopService, который позволяет:
1) Вывести на экран все заказы определенного веса
2) Вывести на экран всех людей из определенного города
3) Вывести на экран человека с максимальным количеством заказов
```

