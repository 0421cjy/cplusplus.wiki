Welcome to the cplusplus wiki!


1. 함수 파라미터를 줄바꿈할시 ,는 무조건 파라미터 뒤에 붙인다. 단 생성자 초기화에선 : 와 짝을 맞추기 위해서 ,를 앞에다가 붙이고 줄바꿈을 한다. 그래면 딱 줄이 맞는다.

2. 변수는 사용하는 쪽과 무조건 가까운게 좋다.

3. 클래스의 정의는 public, protected, private 순으로 정의합니다. 
빈 섹션은 생략합니다. 각각의 섹션 안에서 일반적으로 선언들은 비슷한 종류로 그룹 짓는걸 선호합니다. 일반적으로 아래의 순서를 따릅니다. type (typedef, using, nested structs 와 classes), 상수들, factory 함수, 생성자, 할당 연산자, 소멸자, 모든 다른 함수들, data 멤버들

https://www.slideshare.net/Ruvendix1/google-coding-guide?qid=02c108d8-68f2-49c4-b607-74993a292885&v=&b=&from_search=7
***

namespace self_practice
{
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

}	// namespace

