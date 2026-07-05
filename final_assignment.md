1. HELLO WORLD
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!";
    return 0;
}

OUTPUT..
Hello, World!

2. INPUT AND OUTPUT USING CIN & COUT
#include <iostream>
using namespace std;

int main() {
    int num;
    cout << "Enter a number: ";
    cin >> num;

    cout << "You entered: " << num;
    return 0;
}

OUTPUT..
Enter a number: 25
You entered: 25

3. SWAP TWO NUMBERS(USING TEMPORARY VARIABLE)
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 20, temp;

    temp = a;
    a = b;
    b = temp;

    cout << "a = " << a << endl;
    cout << "b = " << b;
    return 0;
}

OUTPUT..
a = 20
b = 10

4. SWAP TWO NUMBEWRS (WITHOUT TEMPORARY VARIABLE)
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 20;

    a = a + b;
    b = a - b;
    a = a - b;

    cout << "a = " << a << endl;
    cout << "b = " << b;
    return 0;
}

OUTPUT..
a = 20
b = 10

5. PRIME NUMBER CHECK
#include <iostream>
using namespace std;

int main() {
    int n, i;
    bool prime = true;

    cout << "Enter a number: ";
    cin >> n;

    if (n <= 1)
        prime = false;
    else {
        for (i = 2; i <= n / 2; i++) {
            if (n % i == 0) {
                prime = false;
                break;
            }
        }
    }

    if (prime)
        cout << "Prime Number";
    else
        cout << "Not a Prime Number";

    return 0;
}

OUTPUT..
Enter a number: 17
Prime Number

6. FACTORIAL USING LOOP
#include <iostream>
using namespace std;

int main() {
    int n, i;
    long long fact = 1;

    cout << "Enter a number: ";
    cin >> n;

    for (i = 1; i <= n; i++)
        fact *= i;

    cout << "Factorial = " << fact;
    return 0;
}

OUTPUT..
Enter a number: 5
Factorial = 120

7. EVEN OR ODD
#include <iostream>
using namespace std;

int main() {
    int n;

    cout << "Enter a number: ";
    cin >> n;

    if (n % 2 == 0)
        cout << "Even";
    else
        cout << "Odd";

    return 0;
}

OUTPUT..
Enter a number: 18
Even

8. LEAP YEAR CHECK
#include <iostream>
using namespace std;

int main() {
    int year;

    cout << "Enter year: ";
    cin >> year;

    if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))
        cout << "Leap Year";
    else
        cout << "Not a Leap Year";

    return 0;
}

OUTPUT..
Enter year: 2024
Leap Year

9. SIMPLE CALCULATOR
#include <iostream>
using namespace std;

int main() {
    int a, b;
    char op;

    cout << "Enter expression (e.g. 5 + 3): ";
    cin >> a >> op >> b;

    switch (op) {
        case '+': cout << a + b; break;
        case '-': cout << a - b; break;
        case '*': cout << a * b; break;
        case '/': cout << a / b; break;
        default: cout << "Invalid Operator";
    }

    return 0;
}

OUTPUT..
Enter expression (e.g. 5 + 3): 10 * 5
50

10. REVERSE A NUMBER
#include <iostream>
using namespace std;

int main() {
    int n, rev = 0;

    cout << "Enter a number: ";
    cin >> n;

    while (n != 0) {
        rev = rev * 10 + n % 10;
        n /= 10;
    }

    cout << "Reversed Number = " << rev;

    return 0;
}

OUTPUT..
Enter a number: 12345
Reversed Number = 54321

11. PALINDROME NUMBER
#include <iostream>
using namespace std;

int main() {
    int n, temp, rev = 0, rem;

    cout << "Enter a number: ";
    cin >> n;

    temp = n;

    while (n != 0) {
        rem = n % 10;
        rev = rev * 10 + rem;
        n /= 10;
    }

    if (temp == rev)
        cout << "Palindrome Number";
    else
        cout << "Not a Palindrome Number";

    return 0;
}

OUTPUT..
Enter a number: 121
Palindrome Number

12. FACTORIAL
#include <iostream>
using namespace std;

int factorial(int n) {
    if (n == 0 || n == 1)
        return 1;
    return n * factorial(n - 1);
}

int main() {
    int n;
    cout << "Enter number: ";
    cin >> n;

    cout << "Factorial = " << factorial(n);

    return 0;
}

OUTPUT..
Enter number: 5
Factorial = 120

13. FIBONACCI SERIES 
#include <iostream>
using namespace std;

int main() {
    int n, a = 0, b = 1, c;

    cout << "Enter number of terms: ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        cout << a << " ";
        c = a + b;
        a = b;
        b = c;
    }

    return 0;
}

OUTPUT..
Enter number of terms: 8
0 1 1 2 3 5 8 13

14. GCD/LCM
#include <iostream>
using namespace std;

int main() {
    int a, b, x, y, gcd, lcm;

    cout << "Enter two numbers: ";
    cin >> a >> b;

    x = a;
    y = b;

    while (y != 0) {
        int temp = y;
        y = x % y;
        x = temp;
    }

    gcd = x;
    lcm = (a * b) / gcd;

    cout << "GCD = " << gcd << endl;
    cout << "LCM = " << lcm;

    return 0;
}

OUTPUT..
Enter two numbers: 12 18
GCD = 6
LCM = 36

15. CLASS AND OBJECT
#include <iostream>
using namespace std;

class Student {
public:
    string name;

    void display() {
        cout << "Name = " << name;
    }
};

int main() {
    Student s;
    s.name = "Shubham";

    s.display();

    return 0;
}

OUTPUT..
Name = Shubham

16. CONSTRUCTOR AND DESTRUCTOR
#include <iostream>
using namespace std;

class Demo {
public:
    Demo() {
        cout << "Constructor Called" << endl;
    }

    ~Demo() {
        cout << "Destructor Called";
    }
};

int main() {
    Demo obj;
    return 0;
}

OUTPUT..
Constructor Called
Destructor Called

17. ACCESS MODIFIERS
#include <iostream>
using namespace std;

class Student {
private:
    int age;

public:
    void setAge(int a) {
        age = a;
    }

    void display() {
        cout << "Age = " << age;
    }
};

int main() {
    Student s;
    s.setAge(20);
    s.display();

    return 0;
}

OUTPUT..
Age = 20

18. ENCAPSULATION EXAMPLE
#include <iostream>
using namespace std;

class Employee {
private:
    int salary;

public:
    void setSalary(int s) {
        salary = s;
    }

    int getSalary() {
        return salary;
    }
};

int main() {
    Employee e;

    e.setSalary(50000);

    cout << "Salary = " << e.getSalary();

    return 0;
}

OUTPUT..
Salary = 50000

19. DATA ABSTRACTION
#include <iostream>
using namespace std;

class Car {
public:
    void start() {
        cout << "Car Started";
    }
};

int main() {
    Car c;
    c.start();

    return 0;
}

OUTPUT..
Car Started

20. INLINE FUNCTION IN CLASS
#include <iostream>
using namespace std;

class Demo {
public:
    inline int square(int x) {
        return x * x;
    }
};

int main() {
    Demo d;

    cout << "Square = " << d.square(6);

    return 0;
}

OUTPUT..
Square = 36

21. STATIC DATA MEMBERS AND FUNCTION
#include <iostream>
using namespace std;

class Demo {
public:
    static int count;

    Demo() {
        count++;
    }

    static void display() {
        cout << "Objects = " << count;
    }
};

int Demo::count = 0;

int main() {
    Demo a, b, c;

    Demo::display();

    return 0;
}

OUTPUT..
Objects = 3

22. FRIEND FUNCTION
#include <iostream>
using namespace std;

class Demo {
private:
    int num;

public:
    Demo() {
        num = 100;
    }

    friend void show(Demo);
};

void show(Demo d) {
    cout << d.num;
}

int main() {
    Demo obj;

    show(obj);

    return 0;
}

OUTPUT..
100

23. THIS POINTER
#include <iostream>
using namespace std;

class Student {
private:
    int age;

public:
    void setAge(int age) {
        this->age = age;
    }

    void display() {
        cout << "Age = " << age;
    }
};

int main() {
    Student s;

    s.setAge(21);

    s.display();

    return 0;
}

OUTPUT.. 
age=21

24. CONST MEMBER FUNCTION
#include <iostream>
using namespace std;

class Demo {
private:
    int x;

public:
    Demo() {
        x = 50;
    }

    void display() const {
        cout << x;
    }
};

int main() {
    Demo d;

    d.display();

    return 0;
}

OUTPUT..
50

25. SINGLE INHERITANCE
#include <iostream>
using namespace std;

class Animal {
public:
    void sound() {
        cout << "Animal Sound" << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Dog Barks";
    }
};

int main() {
    Dog d;

    d.sound();
    d.bark();

    return 0;
}

OUTPUT..
Animal Sound
Dog Barks

26. MULTIPLE INHERITANCE
#include <iostream>
using namespace std;

class A {
public:
    void displayA() {
        cout << "Class A" << endl;
    }
};

class B {
public:
    void displayB() {
        cout << "Class B" << endl;
    }
};

class C : public A, public B {
public:
    void displayC() {
        cout << "Class C";
    }
};

int main() {
    C obj;

    obj.displayA();
    obj.displayB();
    obj.displayC();

    return 0;
}

OUTPUT..
Class A
Class B
Class C

27. MULTILEVEL INHERITANCE
#include <iostream>
using namespace std;

class A {
public:
    void showA() {
        cout << "Class A" << endl;
    }
};

class B : public A {
public:
    void showB() {
        cout << "Class B" << endl;
    }
};

class C : public B {
public:
    void showC() {
        cout << "Class C";
    }
};

int main() {
    C obj;
    obj.showA();
    obj.showB();
    obj.showC();

    return 0;
}

OUTPUT..
Class A
Class B
Class C

28. HIERARCHICAL INHERITANCE
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "Eating..." << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Dog Barks" << endl;
    }
};

class Cat : public Animal {
public:
    void meow() {
        cout << "Cat Meows";
    }
};

int main() {
    Dog d;
    Cat c;

    d.eat();
    d.bark();

    c.eat();
    c.meow();

    return 0;
}

OUTPUT..
Eating...
Dog Barks
Eating...
Cat Meows

29. HYBRID INHERITANCE
#include <iostream>
using namespace std;

class A {
public:
    void displayA() {
        cout << "Class A" << endl;
    }
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};

int main() {
    D obj;
    obj.B::displayA();

    return 0;
}

OUTPUT..
Class A

30. FUNCTION OVERLOADING
#include <iostream>
using namespace std;

class Demo {
public:
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Demo d;

    cout << d.add(5, 10) << endl;
    cout << d.add(5, 10, 15);

    return 0;
}

OUTPUT..
15
30

31. OPERATOR OVERLOADING
#include <iostream>
using namespace std;

class Number {
public:
    int value;

    Number(int v) {
        value = v;
    }

    Number operator+(Number obj) {
        return Number(value + obj.value);
    }
};

int main() {
    Number n1(10), n2(20);

    Number n3 = n1 + n2;

    cout << "Sum = " << n3.value;

    return 0;
}

OUTPUT..
Sum = 30

32. FUNCTION OVERRIDING
#include <iostream>
using namespace std;

class Base {
public:
    void show() {
        cout << "Base Class";
    }
};

class Derived : public Base {
public:
    void show() {
        cout << "Derived Class";
    }
};

int main() {
    Derived obj;

    obj.show();

    return 0;
}

OUTPUT..
Derived Class

33. VIRTUAL FUNCTION
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {
        cout << "Base Class";
    }
};

class Derived : public Base {
public:
    void display() override {
        cout << "Derived Class";
    }
};

int main() {
    Base *ptr;
    Derived d;

    ptr = &d;

    ptr->display();

    return 0;
}

OUTPUT..
Derived Class

34. CLASS TEMPLATE
#include <iostream>
using namespace std;

template <class T>
class Demo {
public:
    T num;

    Demo(T n) {
        num = n;
    }

    void display() {
        cout << num;
    }
};

int main() {
    Demo<int> d(100);

    d.display();

    return 0;
}

OUTPUT..
100

35. TEMPLATES WITH MULTIPLE TYPES
#include <iostream>
using namespace std;

template <class T1, class T2>
class Demo {
public:
    T1 a;
    T2 b;

    Demo(T1 x, T2 y) {
        a = x;
        b = y;
    }

    void display() {
        cout << a << " " << b;
    }
};

int main() {
    Demo<int, float> obj(10, 20.5);

    obj.display();

    return 0;
}

OUTPUT..
10 20.5

36. WRITE AND READ FROM FILE
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream out("data.txt");
    out << "Hello File";
    out.close();

    ifstream in("data.txt");

    string text;
    getline(in, text);

    cout << text;

    in.close();

    return 0;
}

OUTPUT..
Hello File

37. STATIC DATA MEMBER
#include <iostream>
using namespace std;

class Student {
public:
    static int count;

    Student() {
        count++;
    }
};

int Student::count = 0;

int main() {
    Student s1, s2, s3;

    cout << "Total Objects = " << Student::count;

    return 0;
}

OUTPUT..
Total Objects = 3

38. OVERLOADING BINARY OPERATOR +
#include <iostream>
using namespace std;

class Number {
public:
    int num;

    Number(int n = 0) {
        num = n;
    }

    Number operator+(Number obj) {
        return Number(num + obj.num);
    }
};

int main() {
    Number n1(10), n2(20);

    Number n3 = n1 + n2;

    cout << "Sum = " << n3.num;

    return 0;
}

OUTPUT..
Sum = 30

39. OVERLOADING UNARY OPERATOR -
#include <iostream>
using namespace std;

class Number {
public:
    int num;

    Number(int n) {
        num = n;
    }

    void operator-() {
        num = -num;
    }
};

int main() {
    Number n(25);

    -n;

    cout << n.num;

    return 0;
}

OUTPUT..
-25

40. OVERLOADING == OPERATOR
#include <iostream>
using namespace std;

class Number {
public:
    int num;

    Number(int n) {
        num = n;
    }

    bool operator==(Number obj) {
        return num == obj.num;
    }
};

int main() {
    Number n1(10), n2(10);

    if (n1 == n2)
        cout << "Equal";
    else
        cout << "Not Equal";

    return 0;
}

OUTPUT..
Equal