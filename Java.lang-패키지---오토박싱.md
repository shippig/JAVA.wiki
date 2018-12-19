### Java.lang 패키지

* Java.lang 패키지는 import 시키지 않아도 사용 가능하다.
* Primitive type 자료형을 Reference type으로 변환 시키는 Wrapper 클래스를 제공한다.
* String, StringBuilder, Object, StringBuffer, System, Math, Thread도 모두 Java.lang 패키지이다.

```
int i = 5;
Integer i2 = new Integer(5);
Integer i3 = 5;

int i4 = i3.intValue();
```

Primitive type(기본 타입)을 Reference type(참조 타입)으로 사용하려면

소스의 두번째 줄 처럼 사용한다. (객체로 한 번 감싸주어야 한다.)

세번째 줄은 두번째 줄과 같이 사실은 Integer i3 = new Integer(5); 처럼 되어있지만

사용자가 편하게 쓰기 위해 Integer i3 = 5; 만 해도 내부에서 자동으로 new Integer(5)처럼 바꾸어서 동작한다.

자동으로 감싸준다고 해서 "오토박싱"이라고 기억하면 된다.

마지막줄 처럼 Primitive type(i4)에 Reference type(i3)을 대입하고 싶다면 Reference type의 intValue();와 같은

메서드를 사용해야 객체로 감싸져 있는것을 벗겨내고 Primitive type으로 사용할 수 있게된다.

```
Integer i3 = 5;
int i5 = i3;
```

Java version 5 이후부터는 int i5 = i3; 와 같이 i5 = i3.intValue();와 같은 메서드를

따로 사용하지 않아도 사용할 수 있다. "오토언박싱"이라고 한다.

* 오토박싱

    기본 타입 데이터를 객체 타입 데이터로 자동 형변환
* 오토언박싱

    오토박싱의 반대개념으로 객체 타입 데이터를 기본 타입 데이터로 자동 형변환

 