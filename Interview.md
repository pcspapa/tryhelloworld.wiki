1. 뮤텍스와 세마포어

    프로세스 혹은 쓰레드 간의 통신 시에 shared memory 등을 쓰는 경우 하나의 자원에 두 개 이상의 프로세스 혹은 쓰레드가 접근하는 경우에 문제가 발생. 이를 제어하기 위해 쓰레드에서는 뮤텍스를 사용하며, 프로세스에서는 세마포어를 사용 함

    * 뮤텍스
        * 상호배제라고도 하며, Critical Section을 가진 스레드의 Running time이 서로 겹치지 않도록 각각 단독으로 실행하게 하는 기술

          synchronized 또는 lock을 통해 해결

    * 세마포어
        * 리소스 상태를 나타내는 간단한 카운터공유

          synchronized  a리소스에 접근할 수 있는 프로세스의 최대 허용치만큼 동시에 사용자가 접근하여 사용할 수 있음.

2. synchronized에 대해 설명 하시오.

    쓰레드가 하나의 자원을 공유함에 따라 데이터 일관성의 문제가 생기는데, synchronized 처리를 해줌으로써, 하나의 쓰레드만 접근할 수 있도록 함

3. Interface

    * 표준규격
    * 확장성
    * 형변환 & 다형성

4. Call by Reference, Call by Value

5. Static

6. 해쉬맵은 자바에서 어떻게 사용되는가?

Java HashMap에서는 해시 충돌(hash collision)을 방지하기 위하여 Separate Chaining과 보조 해시 함수(Additional Hash Function)를 사용한다는 것, Java 8에서는 Separate Chaining에서 링크드 리스트 대신 트리를 사용하기도 한다는 것, 그리고 String 클래스의 hashCode() 메서드에서 31을 승수로 사용하는 이유는 성능 향상 도모를 위한 것이라고 정리할 수 있다.

7. PriorityQueue는 무엇인가

이전에 배워온 큐는 선형 자료구조이지만, 우선순위 큐(Priority Queue)는 비 선형 자료 구조이다.
우선순위 큐(Priority Queue)는 들어가는 순서에 관계없이 큐에서 dequque 될 때, 우선순위에 맞게 나간다.
이때 우선순위 큐의 우선순위는 프로그래머가 결정한다.

8. 언제 finalize() 을 이용해야 하는가?

최상위 클래스인 Object클래스는 finalize라는 이름의 protected 메쏘드를 가지고 있다. 이것은 이 클래스의 객체가 가비지 콜렉션 과정에서 가지고 있던 리소스가 반환될 때 해야 할 일에 대한 정의를 가지고 있

9. 세션과 쿠키의 차이점은 무엇인가?

PC & Server

10. OOP란?

Object Oriented Programming 객체지향프로그래밍이고, 객체 기반의 프로그램을 의미한다. 객체지향의 특성은 캡슐화(encapsulation), 상속성(inheritance), 다형성(polymorphism), 은닉성(informatino hiding) 특징이 있다.
    * 상속성 : 상위 클래스에서 정의한 속성을 재사용, 확장하여 개발속도를 개선시키려고 만든 개념.
    * 다형성 : 같은 이름의 함수 호출에 대하여 각 객체에 따라 다른 동작을 할 수 있도록 구성하는 방법.
    * 은닉성 : 데이터의 훼손 방지 및 보안을 위해서 외부 클래스의 접근을 제한하는 특성
    * 캡슐화 : 클래스의 내부 정의에 대해 외부에서 볼 수 없도록 하기 위한 특징.

11. DI와 AOP에 대해 설명하시오.
    * DI  : Dependency injection = 의존성 주입
      
       Spring을 적용하여 applicationContext.xml에서 설정만 해주면 외부 설정파일(xml)에서 연관관계에 있는 객체를 주입해주기 때문에 의존객체를 찾기 위한 코드가 필요하지 않게 됨. 즉, 외부설정에서 객체를 찾아서 쓰기 때문에 코드 내에 의존관계를 맺는 코드 생성이 불필요.
  
    * AOP : Aspect oriented programming = 약자 관심지향 프로그래밍

      프로그래밍 할 때 특정한 관심사를 가진 코드 부분을 별도의 모듈로 분리함으로써 기존 객체지향의 강력한 기능(상속, 위임)만으로는 처치가 곤란했던 중복을 할 수 있게 됨.

12. 객체의 직렬화(Serialization)란?

JVM 힙 영역에 존재하는 객체를 한 줄로 늘어선 바이트의 형태로 만드는 것을 객체의 직렬화라고 하고, 객체의 형태로 복원하는 작업을 역직렬화라고 한다.

13. Java 8
    * Function
        * apply : T -> R
        * identity :  T -> T
    * Consumer
        * accept : T ->
    * Predicate 
        * test : T -> boolean
    * Supplier : Lazy evaluation
        * get : -> T