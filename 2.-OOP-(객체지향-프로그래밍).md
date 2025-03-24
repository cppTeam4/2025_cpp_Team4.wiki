# 1. 객체지향 요약

**1. 객체지향 프로그래밍(OOP)과 C++**
- 현대 소프트웨어 개발에서는 점점 더 객체지향적 접근이 중요해지고 있다.
- C++은 객체지향을 지원하는 프로그래밍 언어지만, 단순히 C++을 사용한다고 해서 객체지향 프로그래밍을 하는 것은 아니다.

**2. 객체지향과 비객체지향 비교**
- C언어는 비객체지향 언어이고, C++은 객체지향을 지원하는 언어이다.
- 하지만 C++로도 절차적 프로그래밍을 할 수 있으며, 단순히 C++을 사용한다고 객체지향적인 코드가 되는 것은 아니다.
- 객체지향 프로그래밍을 제대로 활용하려면 객체지향 개념을 이해하고 적용해야 한다.

**3. 프로그래밍 접근 방식**
- 객체지향 프로그래밍은 유지보수성과 확장성이 뛰어나며, 적절한 설계를 통해 효율적인 소프트웨어 개발이 가능하다.
- 목적에 맞는 프로그래밍 방식을 선택하고, 객체지향 개념을 올바르게 적용하는 것이 중요하다.
<br>

---

# 2. 객체지향 프로그래밍(OOP) 개념  

### 1️⃣ **클래스(Class)와 객체(Object)**  
- **클래스**: 객체를 만들기 위한 **설계도**  
- **객체**: 클래스를 기반으로 생성된 **실제 데이터 저장소**  

### 2️⃣ **캡슐화(Encapsulation)**  
- 데이터(멤버 변수)와 기능(메서드)을 하나의 단위로 묶고, 외부에서 직접 접근을 제한  
- **접근 지정자** 사용: `private`, `protected`, `public`  

### 3️⃣ **상속(Inheritance)**  
- 기존 클래스(부모 클래스)의 기능을 물려받아 새로운 클래스(자식 클래스)를 생성  
- **코드 재사용성**을 높이고 유지보수를 용이하게 함  

### 4️⃣ **다형성(Polymorphism)**  
- 같은 이름의 함수를 **여러 방식으로 동작**하도록 만드는 기법  
- **오버로딩(Overloading)**: 같은 이름의 함수가 **매개변수 개수나 타입**에 따라 다르게 동작  
- **오버라이딩(Overriding)**: 부모 클래스의 함수를 자식 클래스에서 **다르게 구현**  

### 5️⃣ **추상화(Abstraction)**  
- **불필요한 세부 사항을 숨기고(캡슐화와 연관)**, 필요한 기능만 제공하는 것  
- **추상 클래스(abstract class)** 또는 **인터페이스(interface, C++에서는 순수 가상 함수)** 사용  
<br>

---

# 3. C++ 객체지향 예제  
### 1️⃣ **클래스와 객체**
```cpp
#include <iostream>
using namespace std;

// 클래스 정의
class Car {
private:
    string brand;
    string color;

public:
    // 생성자 (Constructor)
    Car(string b, string c) {
        brand = b;
        color = c;
    }

    // 멤버 함수
    void drive() {
        cout << color << " " << brand << "가 달립니다." << endl;
    }
};

int main() {
    Car car1("Hyundai", "Red");  // 객체 생성
    Car car2("Tesla", "Blue");

    car1.drive();  // Red Hyundai가 달립니다.
    car2.drive();  // Blue Tesla가 달립니다.

    return 0;
}
```
<br>

### 2️⃣ **캡슐화(Encapsulation)**
```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;  // private 멤버 변수

public:
    // Setter 함수 (값 설정)
    void setName(string n) {
        name = n;
    }

    // Getter 함수 (값 가져오기)
    string getName() {
        return name;
    }
};

int main() {
    Person p;
    p.setName("Alice");  // private 멤버 변수에 접근 불가 → setter 사용
    cout << "이름: " << p.getName() << endl;  // 이름: Alice

    return 0;
}
```
> ✔ **`private` 멤버 변수는 직접 접근할 수 없고, `public` 메서드를 통해서만 조작 가능!**  
<br>

### 3️⃣ **상속(Inheritance)**
```cpp
#include <iostream>
using namespace std;

// 부모 클래스
class Animal {
public:
    void makeSound() {
        cout << "동물이 소리를 냅니다!" << endl;
    }
};

// 자식 클래스
class Dog : public Animal {
public:
    void bark() {
        cout << "멍멍!" << endl;
    }
};

int main() {
    Dog myDog;
    myDog.makeSound();  // 부모 클래스 함수 사용
    myDog.bark();       // 자식 클래스 함수 사용

    return 0;
}
```
> ✔ **자식 클래스 `Dog`가 부모 클래스 `Animal`의 함수를 사용할 수 있음!**  
<br>

### 4️⃣ **다형성(Polymorphism)**
(1) **오버로딩(Overloading)** → 같은 이름의 함수지만 매개변수가 다름  
```cpp
#include <iostream>
using namespace std;

class Math {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Math m;
    cout << "정수 덧셈: " << m.add(3, 4) << endl;      // 7
    cout << "실수 덧셈: " << m.add(2.5, 3.5) << endl;  // 6.0

    return 0;
}
```
> ✔ **함수 이름은 같지만 매개변수가 다르면 다르게 동작!**  
<br>

(2) **오버라이딩(Overriding)** → 부모 클래스의 메서드를 자식 클래스에서 변경  
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() {  // virtual 키워드로 오버라이딩 가능
        cout << "동물이 소리를 냅니다!" << endl;
    }
};

class Dog : public Animal {
public:
    void makeSound() override {  // 부모의 함수를 재정의
        cout << "멍멍!" << endl;
    }
};

int main() {
    Animal* myAnimal = new Dog();  // 부모 타입 포인터로 자식 객체 참조
    myAnimal->makeSound();  // "멍멍!" (자식 클래스의 함수가 호출됨)

    delete myAnimal;
    return 0;
}
```
> ✔ **다형성을 통해 부모 클래스 포인터가 자식 객체를 참조할 수 있음!**  
<br>

### 5️⃣ **추상화(Abstraction) - 순수 가상 함수**
```cpp
#include <iostream>
using namespace std;

// 추상 클래스 (순수 가상 함수 포함)
class Shape {
public:
    virtual void draw() = 0;  // 순수 가상 함수
};

// 자식 클래스 (구현 필수)
class Circle : public Shape {
public:
    void draw() override {
        cout << "원을 그립니다." << endl;
    }
};

int main() {
    Shape* shape = new Circle();  // 부모 타입 포인터
    shape->draw();  // "원을 그립니다."

    delete shape;
    return 0;
}
```
> ✔ **추상 클래스(`Shape`)는 객체를 생성할 수 없고, 자식 클래스에서 구현해야 함!**  
<br>

---

# 4. 객체지향 프로그래밍의 장점  
✔ **코드 재사용성 증가** (상속 활용)  
✔ **유지보수 용이** (캡슐화로 데이터 보호)  
✔ **확장성 증가** (다형성을 이용한 유연한 설계)  
✔ **실제 사물과 비슷한 모델링 가능**  
<br>

---
# 📍정리
객체지향 프로그래밍은 프로그램을 객체라는 단위로 나누어 복잡한 문제를 체계적이고 유지보수하기 쉽게 만드는 방식이며,  상속, 다형성, 캡슐화, 추상화와 같은 중요한 개념들을 통해 객체들은 자신만의 특성과 동작을 가지며, 프로그램을 더욱 유연하고 효율적으로 구성할 수 있게 돕는다.