# 참고자료
http://en.cppreference.com/w/cpp/language/template_specialization

# 정리

## 의미
template code를 특정 template argument set에 따라 다른 code를 사용하고 싶을 때 쓴다. 일부 template argument만 특정 type인 경우에 대한 처리를 하려면 [[Template 부분 특수화]]를 사용한다.

## Syntax

`template<> declaration`

다음과 같은 것들을 explicit specialization 할 수 있다.
1. function template
1. class template
1. *(since C++14)* variable template
1. member function of a class template
1. static data member of a class template
1. member class of a class template
1. member enumeration of a class template
1. member class template of a class or class template
1. member function template of a class or class template

예시

    #include <iostream>
    template<typename T>
    struct is_void : std::false_type {
    }; // primary template

    template<>
    struct is_void<void> : std::true_type {
    }; // full specialization

    int main() {
        std::cout << is_void<int>::value << std::endl;
        std::cout << is_void<void>::value << std::endl;
    }

## 상세 설명

explicit specialization은 primary template이 define될 수 있는 곳이면 declare할 수 있다. 당연한 얘기지만, non-specialized template declaration 뒤에 와야 한다.

    namespace N {
        template<class T> class X { /*...*/ }; // primary template
        template<> class X<int> { /*...*/ }; // explicit specialization in same namespace

        template<class T> class Y { /*...*/ }; // primary template
        template<> class Y<double>; // forward declare specialization for double
    }
    template<> class N::Y<double> { /*...*/ } // OK.

specialization declaration은 implicit instantiate을 포함해서 첫번째로 사용하기 전에 나와야 한다.

    class String() {};
    template<class T> Array() {};
    template<class T> void sort(Array<T>& v) {} // primary template

    void f(Array<String>& v) {
        sort(v); // instantiated "void sort(Array<String>&)" here !!
    }

    template<>
    void sort<String>(Array<String>& v); // !ERROR!

declare만 하고 define하지 않아도 다른 incomplete type처럼 사용할 수 있다.

    template<class T> class X {};
    template<> class X<int>;
    X<int>* px; // OK. ptr for incomplete type
    X<int> x; // !ERROR! instance of incomplete type

## Explicit specialization for function templates

    template<class T> Array() {};
    template<class T> void sort(Array<T>& v); // primary template
    template<> void sort(Array<int>&); // explicit specialization T=int
                    // No need to write "template void sort<int>(Array<int>&)" - WHY??

- 같은 이름과 같은 arg list를 가진 function specialization은 specialization이 아니다.
- inline으로 선언된 경우, primary의 inline여부와 상관없이 inline이다.
- function template, member function template, implicitly instantiated되는 class template의 member function의 specialization에는 [[Default function argument]]를 사용할 수 없다.
- friend는 못쓴다.
- primary template이 'noexcept(false)' exception specification을 가진 경우에는 specialization도 호환 가능한 exception specification을 가져야 한다.

## Members of specializations

- explicit specialization class template의 member를 class 선언부 밖에서 define할 때는 'template<>'를 쓰지 않는다. 단, explicitly specialized member class template인 경우는 써야 한다.

        template<typename T>
        struct A {
            struct B { }; // member class
            template<class U> struct C { }; // member class template
        };
        
        template<>
        struct A<int> { // explicit specialization
            void f(); // member functions of a specialization
        };
        
        void A<int>::f() { /*...*/ } // No 'template<>' to member of a specialization

        template<>
        struct A<char>::B { // explicit specialization of member class
            void f(); // member function of a specialization
        };

        void A<char>::B::f() {/*...*/} // No 'template<>'

        template<>
        template<typename U> A<char>::C { // member class template specialization
            void f();
        };

        template<>
        template<class U> void A<char>::C<U>::f() {/*...*/} // 'template<>' specialization of a member of
                                                            // specialized class template specialized as a class template

- template의 static member의 specialization은 initializer가 있으면 definition이고, 그 외는 declaration이다.

        template<> X Q<int>::x; // declaration
        template<> X Q<int>::x(); // !ERROR! : function declaration
        template<> X Q<int>::x {}; // definition

- class template의 member나 member template은 class template definition에 definition이 있다 하더라도 explicitly specialization 가능하다.

        template<typename T>
        struct A {
            void f(T); // member declaration
            void h(T) {} // member definition
            template<class X1> void g1(T, X1); // member template
            template<class X2> void g2(T, X2); // member template
        };

        template<> void A<int>::f(int); // specialization of a member
        template<> void A<int>::h(int) { } // OK even though there is a definition

        template<typename T>
        template<class X1> void A<T>::g1(T, X1) { } // Out of class member template definition

        template<>
        template<class X1> void A<int>::g1(int, X1); // member template specialization

        template<>
        template<> void A<int>::g2<char>(int, char); // member template specialization

        template<>
        template<> void A<int>::g1(int, char); // member template specialization using deduction X1=char

- member 나 member template은 제한없이 nest될 수 있고, specialize 할 때 enclosing template개수 만큼 'template<>'를 써야 한다.

        template<class T1> class A {
            template<class T2> class B {
                void mf(); // member
            };
        };

        template<> template<> class A<int>::B<double>;
        template<> template<> void A<char>::B<int>::mf1();

- nest된 경우, specialized된 template의 member나 member template이 specialized되지 않았으면 'template<argument_list>' 를 붙인다. 단, enclosing template이 specialized되지 않은 경우 member만 specialized할 수 없다.

        template<class T1> class A {
            template<class T2> class B {
                template<class T3> void mf1(T3);
                void mf2();
            };
        };

        template<> // specialized A
        template<class X> // unspecialized B
        class A<int>::B {
            template<class T> void mf1(T);
        };

        template<> // specialized A
        template<> // specialized B
        template<class T> // unspecialized mf1
        void A<int>::B<char>::mf1(T t) { }

        template<class Y>
        template<>
        void A<Y>::B<double>::mf2() { } // !ERROR! Enclosing A should be specialized because B is specialized.