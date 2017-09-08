CODING CONVENTION For C++

1. 함수 파라미터를 줄바꿈할시 ,는 무조건 파라미터 뒤에 붙인다. 단 생성자 초기화에선 : 와 짝을 맞추기 위해서 ,를 앞에다가 붙이고 줄바꿈을 한다. 그래면 딱 줄이 맞는다.

2. 변수는 사용하는 쪽과 무조건 가까운게 좋다.

3. 클래스의 정의는 public, protected, private 순으로 정의합니다. 
빈 섹션은 생략합니다. 각각의 섹션 안에서 일반적으로 선언들은 비슷한 종류로 그룹 짓는걸 선호합니다. 일반적으로 아래의 순서를 따릅니다. type (typedef, using, nested structs 와 classes), 상수들, factory 함수, 생성자, 할당 연산자, 소멸자, 모든 다른 함수들, data 멤버들

https://www.slideshare.net/Ruvendix1/google-coding-guide?qid=02c108d8-68f2-49c4-b607-74993a292885&v=&b=&from_search=7


	class TestOrder
	{
	public :
		typedef std::unordered_map<int, int*> testType;
		using self_practice;

		enum class enumClass
		{
			one = 1,
			two = 2,
		};

		static const int object;

		TestOrder() {}
		virtual ~TestOrder() {}

	protected:

		void testProtectedFunc() {}

	private:

		void testPrivateFunc() {}

	public:

		int publicTestVariable;

	protected:

		int protectedTestVariable;

	private:

		int privateTestVariable;

	};


원칙
작은 규칙집합
실수를 피하자
최신 IDE(통합개발환경)를 믿자
VisualStudio 2015 기본서식을 사용하자
서식
소스파일

인코딩 cp949
줄끝 CR-LF
들여쓰기

Allman style
탭 사용
탭 사이즈 4
네이밍

변수는 camelCase
그 외 PascalCase
매크로는 SCREAMING_SNAKE_CASE
접두어
멤버변수 m_
열거형 E
#include

표준 라이브러리는 〈〉 사용
나머지는 " " 사용
제어구문

되도록 긍정형 사용
불린값은 묵시적 비교
불린값 이외는 명시적 비교
요다표기법은 피한다
조건절의 함수는 우변에 둔다
부등호의 경우 작은 값을 좌변에, 큰 값을 우변에 둔다.
if 구문이 짧다면 if문과 같은 줄에 한줄로 쓸 수 있다.
if 구문이 if문과 다른 줄에 있다면, 한줄짜리 구문이라도 반드시 {} 블럭으로 묶어야한다.
헤더 레이아웃
#pragma once

#include "세나2 프로젝트.h"
#include "제삼자 라이브러리.h"
#include 〈C 표준 라이브러리.h〉
#include 〈C++ 표준 라이브러리〉

// 해당파일에서 사용할 매크로선언

// 전역 전방선언
// 외부네임스페이스 전방선언

namespace LM
{
    // 전방선언

    class C : public B
    {
        // using
        // inner-class

     private:
        // 멤버변수

    public:
        // 공개 메소드

    protected:
        // 보호 메소드

    private:
        // 비공개 메소드
    };

    // 클래스 외부선언함수 (예: 연산자오버로딩)

    // 외부에서 사용할 클래스 매크로선언
    // extern 선언
}

C++11
람다 사용하지 않는다
Store Procedure
테스트/임시 저장프로시저의 경우 본인 영문이름을 접두어로 붙입니다.
spFoo_sunghoon

함수 단에서 에러 처리와 ASSERT 어떻게 사용할 것인가?

클라 -> 서버로 보내오는 파라미터를 검사한다. 이때 해킹의 위험이나 데이터 깨짐이 발생 이때는 에러 처리하자. 충분히 가능하다.
0 ~ 8 까지의 타입이 들어와야하는데 그 이외의 값이 들어왔다. 이건 로직상의 문제가 분명하다. 들어올 수 없는 값이다. 그러면 ASSERT