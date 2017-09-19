#pragma once

#include <iostream>
#include <vector>

using namespace std;

class testClass
{
public :
	testClass() {}
	~testClass() {}

	int testFunction(int value1, int value2);
	int testFunction2(int value1, int value2);
	int testFunction3(int value1, int value2);
};

int main()
{
	int (testClass::*fn)(int, int) = &testClass::testFunction;
	int (testClass::*fn2)(int, int) = &testClass::testFunction2;
	int (testClass::*fn3)(int, int) = &testClass::testFunction3;

	using usingFunctionType = int (testClass::*)(int, int);

	testClass* testObj = new testClass();
	testObj->testFunction(1, 1);
	testObj->testFunction2(1, 2);
	testObj->testFunction3(1, 3);

	(testObj->*fn)(1, 1);
	(testObj->*fn2)(1, 2);
	(testObj->*fn3)(1, 3);

	std::vector<usingFunctionType> functionVec = {
		&testClass::testFunction,
		&testClass::testFunction2,
		&testClass::testFunction3,
	};

	for (int i = 0; i < functionVec.size(); i++)
	{
		(testObj->*functionVec[i])(i, i + 1);
	}
	return 0;
}