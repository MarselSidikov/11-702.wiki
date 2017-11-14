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

