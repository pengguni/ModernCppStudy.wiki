# 참고자료
http://en.cppreference.com/w/cpp/language/partial_specialization
https://en.wikipedia.org/wiki/Partial_template_specialization

# 정리
## 의미
Template에서 일부 parameter를 특정한 type으로 가진 경우에 대한 template을 생성한다.

## Syntax
`template<parameter_list> class-key class-head-name <arg_list> declaration`

예시

    // primary template
    template<class T1, class T2, int I>
    class A {};
    
    // 2번째 arg가 1번째 arg의 ptr
    template<class T, int I>
    class A<T, T*, I>{};
    
    // 1번째 arg가 ptr
    template<class T, class T2, int I>
    class A<T*, T2, I> {};

    // 3번째 arg가 int 7인 경우
    template<class W, class T>
    class A<W, T, 7> {};

## Arg list
### 제약
1. non-specialized arg list와 동일하면 안됨. More specialized인 경우만 허용

        template<class T1, class T2, int I> class B {}; // primary template
        template<class X, class Y, int N> class B<X,Y,N> {}; // error

1. default args는 쓸 수 없다.
1. pack expansion은 맨 마지막에만 온다.
1. Non-type argument expression cannot use the name of the template parameter except when it is exactly the name of the template parameter (먼소린지 모르겠다...;;)

        template <int I, int J> struct A {};
        template <int I> struct A<I+5, I*2> {}; // error, I is not deducible
        
        template <int I, int J, int K> struct B {};
        template <int I> struct B<I, I*2, 2> {};  // OK: first parameter is deducible

1. Non-type template argument cannot specialize a template parameter whose type depends on a parameter of the specialization

        template <class T, T t> struct C {}; // primary template
        template <class T> struct C<T, 1>; // error: type of the argument 1 is T,
                                           // which depends on the parameter T
 
        template< int X, int (*array_ptr)[X] > class B {}; // primary template
        int array[5];
        template< int X > class B<X,&array> { }; // error: type of the argument &array
                                                 // is int(*)[X], which depends on the parameter X


## Name lookup
Primary template를 찾은 후에 partial specialized template를 고려한다.

## Partial ordering
Template instantiation 할 때 Matching되는 specialization이 여러 개인 경우, 다음과 같이 찾는다.
1. 딱 맞는 specialization이 있으면 그것을 사용
1. 여러 개 있으면 제일 specialized된 것을 사용. 1개 이상이면 compile time error
1. matched specialization 없으면 primary template을 사용

> A is more specialized than B: A accepts a subset of types that B accepts

## Members of partial specializations
Partial specialized member의 template parameter list와 argument parameter list는 partial specialized에 있는 것과 일치 해야 한다.

    template<class T, int I>  // primary template
    struct A {
        void f(); // member declaration
    };
    
    template<class T, int I>
    void A<T,I>::f() { } // primary template member definition
 
    // partial specialization
    template<class T>
    struct A<T,2> {
        void f();
        void g();
        void h();
    };
     
    // member of partial specialization
    template<class T>
    void A<T,2>::g() { }
     
    // explicit (full) specialization
    // of a member of partial specialization
    template<>
    void A<char,2>::h() {}

    int main() {
        A<char, 0> a1;
        A<char, 2> a2;

        a1.f(); // OK, primary template
        a1.g(); // Not OK, No g() in primary template
        a1.h(); // Not OK, No h() in primary template

        a2.f(); // OK, partial specialization
        a2.g(); // Not OK, partial specialization A<T, 2>
        a2.h();
    }

partial specialization을 가진 class template이 다른 class template의 member인 경우, specialization은 enclosing class template에 속한다. 따라서 enclosing class template이 instantiate할 때 partial specialization도 instantiate한다.
primary member template에 대한 full specialization이 있는 경우, 관련된 모든 partial specialization은 무시한다.
partial specialization member에 대한 full specialization이 있는 경우, primary template과 full specialization되지 않은 모든 partial specialization은 instantiate시에 고려 대상이 된다.

    template<class T> struct A { // enclosing class template
        template<class T2>
        struct B {}; // primary member template
        template<class T2>
        struct B<T2*> {}; // partial specialization of member template
    };
     
    template<>
    template<class T2>
    struct A<short>::B {}; // full specialization of primary member template
                           // (will ignore the partial)
    
    template<>
    template<>
    struct A<char>::B<char*> {} // full specialization of the partial specialization member template (Is this right??)

    A<char>::B<int*> abcip; // uses partial specialization T2=int
    A<short>::B<int*> absip; // uses full specialization of the primary (ignores partial)
    A<char>::B<int> abci; // uses primary
    A<char>::B<char*> abccp; // uses full specialization of the partial specialization member template