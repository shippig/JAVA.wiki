## Object 클래스

* 모든 클래스의 최상위 클래스이다.
* 아무것도 상속받지 않으면 Object 클래스를 자동적으로 상속받는다.
* Object가 가지고 있는 메서드는 모든 클래스에서 사용 가능하다.

## Object 클래스에서 자주 사용하는 메서드
toString : 클래스에 모든 값을 문자열로 반환해준다. 

hashCode : hashCode 값을 반환해준다.

equals : 객체와 객체가 서로 같은지 true, false로 반환 해준다.


***
Car.java
```
package HelloWorld;

public class Car
{
	String name;
	int number;
	
	public Car(String name, int number)
	{
		this.name = name;
		this.number = number;
	}
	
	@Override
	public String toString()
	{
		return "Car [name=" + name + ", number=" + number + "]";
	}
}
```

CarExam.java
```
package HelloWorld;

public class CarExam
{
	public static void main(String[] args)
	{
		Car ex = new Car("Car", 1234);
		System.out.println(ex.toString());
	}
}
```