Welcome to the cplusplus wiki!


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


함수 단에서 에러 처리와 ASSERT 어떻게 사용할 것인가?

클라 -> 서버로 보내오는 파라미터를 검사한다. 이때 해킹의 위험이나 데이터 깨짐이 발생 이때는 에러 처리하자. 충분히 가능하다.
0 ~ 8 까지의 타입이 들어와야하는데 그 이외의 값이 들어왔다. 이건 로직상의 문제가 분명하다. 들어올 수 없는 값이다. 그러면 ASSERT