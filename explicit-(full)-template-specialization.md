# 참고자료
http://en.cppreference.com/w/cpp/language/template_specialization

# 정리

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

같은 이름과 같은 arg list를 가진 function specialization은 specialization이 아니다.
inline으로 선언된 경우, primary의 inline여부와 상관없이 inline이다.
function template, member function template, implicitly instantiated되는 class template의 member function의 specialization에는 [[Default function argument]]를 사용할 수 없다.
friend는 못쓴다.
primary template이 'noexcept(false)' exception specification을 가진 경우에는 specialization도 호환 가능한 exception specification을 가져야 한다.

## Members of specializations


