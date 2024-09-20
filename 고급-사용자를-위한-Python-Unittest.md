> 참고문서
- [Python Unittest 튜토리얼 | unittest 프레임워크를 사용한 Python에서의 단위 테스트](https://www.geeksforgeeks.org/unit-testing-python-unittest/)
<!-- -->
***
## 목차
- [Python에서 unittest를 사용하여 테스트를 실행하기 위한 일반적인 디렉토리 구조](#python에서-unittest를-사용하여-테스트를-실행하기-위한-일반적인-디렉토리-구조)
- [파이썬 단위 테스트 함수](#파이썬-단위-테스트-함수)
    + [assertLessEqual() 함수](#assertlessequal-함수)
    + [assertNotIn() 함수](#assertnotin-함수)
    + [assertNotEqual() 함수](#assertnotequal-함수)
    + [assertTrue() 함수](#asserttrue-함수)
    + [assertFalse() 함수](#assertfalse-함수)
    + [assertIsNot() 함수](#assertisnot-함수)
    + [assertIs() 함수](#assertis-함수)
    + [assertIsNone() 함수](#assertisnone-함수)
    + [assertIsNone() 함수](#assertisnone-함수)
    + [assertIsNotNone() 함수](#assertisnotnone-함수)
    + [assertEqual() 함수](#assertequal-함수)
    + [assertIn() 함수](#assertin-함수)
    + [assertNotIsInstance() 함수](#assertnotisinstance-함수)
    + [assertIsInstance() 함수](#assertisinstance-함수)
    + [assertNotAlmostEqual() 함수](#assertnotalmostequal-함수)
    + [assertGreater() 함수](#assertgreater-함수)
    + [assertGreaterEqual() 함수](#assertgreaterequal-함수)
    + [assertLess() 함수](#assertless-함수)
    + [assertAlmostEqual() 함수](#assertalmostequal-함수)
- [파이썬 | 단위 테스트에서의 예외적 조건 테스트](#파이썬--단위-테스트에서의-예외적-조건-테스트)
- [파이썬에서 단위 테스트 시작하기](#파이썬에서-단위-테스트-시작하기)
- [단위 테스트를 위해 Pytest를 사용하는 방법](#단위-테스트를-위해-pytest를-사용하는-방법)
- [파이썬 단위 테스트를 이용한 웹 크롤러 함수를 멋지게 모의하는 방법은?](#파이썬-단위-테스트를-이용한-웹-크롤러-함수를-멋지게-모의하는-방법은)
***
## Python에서 unittest를 사용하여 테스트를 실행하기 위한 일반적인 디렉토리 구조

unittest를 사용하여 테스트를 실행하기 위한 일반적인 디렉토리 구조를 살펴보겠습니다 .

### 파이썬의 unittest 모듈은 무엇인가요?
unittest [모듈](https://www.geeksforgeeks.org/unit-testing-python-unittest/) 은 소스 코드의 개별 단위의 기능을 테스트하는 데 사용되는 내장 Python 라이브러리입니다. 개발자가 반복 가능한 테스트를 작성하고 실행할 수 있는 강력한 도구로, 코드가 의도한 대로 작동하고 시간이 지나도 안정적으로 유지되는지 확인하는 데 도움이 될 수 있습니다.

unittest 모듈은 다음을 포함한 여러 가지 주요 기능을 제공합니다.

- 관련 테스트를 그룹화하는 데 사용할 수 있는 테스트 케이스 및 테스트 모음을 정의하는 기능
- 코드가 예상대로 동작하는지 확인하는 데 사용할 수 있는 어설션 메서드 세트
- 테스트 프로세스를 가속화하는 데 도움이 되는 병렬 테스트 실행 지원

디렉토리 구조의 세부 사항을 살펴보기 전에 unittest와 관련된 몇 가지 핵심 개념을 이해하는 것이 중요합니다.

- 테스트 케이스: 테스트 케이스는 개별 테스트 단위입니다. 일련의 입력과 해당 입력에 대한 예상 출력 또는 동작으로 구성됩니다. 테스트 케이스는 unittest 모듈을 사용하여 작성되며 일반적으로 주 코드베이스와 별도의 파일에 저장됩니다.
- 테스트 모음: 테스트 모음은 함께 실행되는 테스트 사례 모음입니다. 테스트 모음을 사용하면 관련 테스트 사례를 그룹화하여 단일 단위로 실행할 수 있습니다.
- 테스트 러너: 테스트 러너는 테스트 모음을 실행하고 결과를 표시하는 도구입니다. Python에는 내장된 unittest 러너와 pytest와 같은 타사 도구를 포함하여 여러 테스트 러너가 있습니다.

### 테스트를 실행하기 위한 일반적인 디렉토리 구조

다음은 Python 프로젝트에서 unittest를 사용하여 테스트를 구성하기 위한 일반적인 디렉토리 구조입니다.
~~~
프로젝트/
├── 패키지/
│ ├── __init__.py
│ ├── 모듈.py
├── 테스트/
│ ├── __init__.py
│ ├── 테스트 모듈.py
├── setup.py
~~~

- project/는 Python 프로젝트의 루트 디렉토리입니다. 여기에는 프로젝트와 관련된 모든 파일과 하위 디렉토리가 들어 있습니다.
- package/는 Python 패키지의 코드가 들어 있는 하위 디렉토리입니다. 패키지는 다른 Python 프로그램에서 가져와 사용할 수 있는 모듈의 모음입니다. __init__.py 파일은 Python에 이 디렉토리를 패키지로 처리해야 한다고 알려주는 특수 파일입니다. module.py 파일은 프로젝트의 다른 부분에서 사용할 수 있는 코드가 들어 있는 Python 모듈입니다.
- tests/는 프로젝트의 테스트 코드가 들어있는 하위 디렉토리입니다.
- setup.py 는 프로젝트를 설치하는 데 사용되는 Python 스크립트입니다. 이름, 버전, 종속성과 같은 프로젝트에 대한 메타데이터를 지정하고 프로젝트의 진입점을 정의합니다.

### Python에서 unittest를 사용하여 테스트 실행 구현:
다음은 Python에서 unittest 모듈을 테스트하는 데 사용할 수 있는 완전한 작동 코드의 예입니다.

우리는 서로 다른 수학 함수를 포함하는 math_functions.py 와 math_functions.py와 관련된 테스트를 포함하는 test_math_functions.py라는 두 개의 다른 파일을 만들 것입니다 . 우리는 Python에서 unittest를 사용하여 테스트를 실행하는 간단한 예를 취하고 있기 때문에 일반적인 구조를 만들지 않습니다.

#### math_functions.py: 이 코드에서는 몇 가지 수학 함수를 정의하고 있습니다.
~~~python
# math_functions.py
def addition(a, b):
    return a + b
 
def subtraction(a, b):
    return a - b
 
def multiplication(a, b):
    return a * b
 
def division(a, b):
    return a / b
~~~
- test_math_functions.py: 이 코드에서는 math_functions.py에 있는 함수를 테스트하기 위한 메인 프로그램을 작성했습니다.

~~~python
# test_math_functions.py
 
import unittest
from math_functions import *
 
# Define class to test the program
class TestMathFunctions(unittest.TestCase):
    # Function to test addition function
    def test_addition(self):
        result = addition(2, 2)
        self.assertEqual(result, 4)
         
    # Function to test addition function
    def test_subtraction(self):
        result = subtraction(4, 2)
        self.assertEqual(result, 2)
         
   # Function to test addition function
    def test_multiplication(self):
        result = multiplication(2, 3)
        self.assertEqual(result, 6)
         
    # Function to test addition function
    def test_division(self):
        result = division(4, 2)
        self.assertEqual(result, 2)
 
if __name__ == '__main__':
    unittest.main()
~~~

- 설명:

1. 먼저 unittest 모듈을 가져옵니다.<br>
2. math_functions 모듈 이 가져왔습니다. 이 모듈은 테스트 중인 함수를 포함해야 합니다.<br>
3. TestMathFunctions 라는 새로운 클래스가 정의되었습니다. 이는 테스트를 위한 여러 가지 assert 메서드를 제공하는 클래스입니다.<br>
4. TestMathFunctions 클래스에는 test_addition , test_subtraction , test_multiplication , test_division 의 네 가지 테스트 메서드가 정의되어 있습니다. 이러한 메서드는 math_functions 모듈 에서 해당 함수를 테스트합니다.<br>
5. 각 테스트 메서드에서 테스트 중인 함수는 특정 입력 인수로 호출됩니다. 그런 다음 함수의 결과는 assertEqual 메서드를 사용하여 확인되며, 이 메서드는 결과가 예상 출력과 같은지 확인합니다. 결과가 예상 출력과 같지 않으면 'assertEqual' 메서드가 오류를 발생시켜 테스트가 실패합니다.<br>
6.스크립트가 실행될 때 하단의 if __name__ == '__main__': 블록은 테스트 모음을 실행합니다. unittest.main ( ) 함수가 호출되고, TestMathFunctions 클래스 의 테스트를 실행합니다 .

- 이 코드를 실행하려면 먼저 “math_functions.py” 파일과 “test_math_functions.py” 파일을 같은 디렉토리에 저장합니다. 그런 다음 터미널 창을 열고 이 파일이 있는 디렉토리로 이동합니다. 마지막으로 다음 명령을 실행합니다.
~~~python
$ Python -m unittest
~~~

- 출력:

출력은 일반적으로 일련의 점 또는 기타 기호로 구성되며, 각 기호는 단일 테스트 사례의 실행을 나타냅니다. 점(.)은 테스트 사례가 통과했음을 나타내고, "F"는 테스트 사례가 실패했음을 나타냅니다. 모든 테스트 사례가 통과하면 모든 테스트가 실행되었고 실행된 총 테스트 수가 표시되어야 합니다.

~~~
....
------------------------------------- -------
Ran 4 tests in 0.000s
~~~

테스트 케이스 중 하나라도 실패하면 출력에는 무엇이 잘못되었는지를 나타내는 자세한 오류 메시지가 포함됩니다. 테스트 케이스가 실패한 예를 들어보겠습니다. 이를 위해 math_functions.py 파일을 수정하여 정수 값이 예상되므로 오류를 발생시키는 문자열을 [반환](https://www.geeksforgeeks.org/python-string/) 하도록 했습니다 .

~~~python
# Program with error in one function
def addition(a, b):
    return "error_causing_format"
 
def subtraction(a, b):
    return a - b
 
def multiplication(a, b):
    return a * b
 
def division(a, b):
    return a / b
~~~

이제 이전과 동일하게 “test_math_functions.py” 파일을 실행하면 다음과 같은 오류 메시지가 표시됩니다.

~~~
F...
================================================= =====================
FAIL: test_addition (test_math_functions.TestMathFunctions.test_addition)
Traceback (most recent call last):
   File "C:\Users\siddh\OneDrive\Desktop\GFG\test_math_functions.py", line 7, in test_addition
   self.assertEqual(result, 4)
AssertionError: 'error' != 4
------------------------------------- -------
Ran 4 tests in 0.000s

FAILED (failures=1)
~~~

위의 경우, 첫 번째 테스트 케이스가 실패했으므로 출력은 FAILED 상태를 표시합니다.

- unittest를 사용하여 테스트를 구성할 때 고려해야 할 몇 가지 추가 사항은 다음과 같습니다.
    + 일반적으로 테스트 파일을 메인 코드 파일과 분리하는 것이 좋습니다. 이렇게 하면 코드베이스를 깔끔하고 체계적으로 유지하는 데 도움이 되며 메인 코드와의 충돌을 걱정하지 않고도 테스트를 실행하기가 더 쉬워집니다.
    + unittest.TestCase 클래스의 "setUp()" 및 "tearDown()" 메서드를 사용하여 각 테스트 케이스가 실행되기 전 또는 후에 필요한 설정 또는 정리 작업을 수행할 수 있습니다. 이는 테스트 데이터를 만들거나 테스트 후 정리하는 데 도움이 될 수 있습니다.
    + unittest.TestCase 클래스의 "skipTest()" 메서드를 사용하면 관련성이 없거나 필요한 종속성을 사용할 수 없는 경우 특정 테스트 케이스를 건너뛸 수 있습니다.
    + 테스트를 실행할 때 "-v" 플래그를 사용하여 자세한 출력을 활성화할 수 있으며, 이는 각 테스트 케이스의 이름을 실행할 때 표시합니다. 이는 디버깅이나 테스트 모음에 대한 더 나은 이해를 얻는 데 도움이 될 수 있습니다.
    + 테스트를 실행할 때 "-s" 플래그를 사용하여 테스트 파일이 포함된 디렉토리를 지정할 수 있습니다. 이는 테스트 파일이 기본 위치(예: "tests")에 없는 경우 유용할 수 있습니다.
    + 테스트를 실행할 때 "-p" 플래그를 사용하여 실행할 테스트 파일을 선택하기 위한 패턴을 지정할 수 있습니다. 테스트 모음의 하위 집합만 실행하려는 경우 이 기능이 유용할 수 있습니다.

[처음으로](#목차)
***
## 파이썬 단위 테스트 함수
### assertLessEqual() 함수

파이썬의 assertLessEqual() 은 단위 테스트에서 첫 번째 주어진 값이 두 번째 값보다 작거나 같은지 여부를 확인하는 데 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다.

이 함수는 첫 번째 주어진 값이 두 번째 값보다 작거나 같은지 확인하고, 그렇다면 true를 반환하고, 그렇지 않으면 첫 번째 값이 두 번째 값보다 작거나 같지 않으면 false를 반환합니다.

- 구문 : assertLessEqual(첫 번째, 두 번째, 메시지=없음)

- 매개변수 : assertLessEqual()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + first : 첫 번째 입력 값(정수)
    + second : 두 번째 입력 값(정수)
    + message : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 예가 나와 있습니다.

#### 예시 1:
~~~python
# test suite 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    
    # negative test function to test if values1 is less or equal than value2 
    def test_negativeForLessEqual(self): 
        first = 6
        second = 5
          
        # error message in case if test case got failed 
        message = "first value is not less than or equal to second value."
          
        # assert function() to check if values1 is less or equal than value2 
        self.assertLessEqual(first, second, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~
- 출력
~~~
F ====================================================================== 
FAIL: test_negativeForLessEqual (__main__.TestStringMethods) 
———————————————————————
- Traceback (most recent call last):
    File “p1.py”, line 13, in test_negativeForLessEqual
    self.assertLessEqual(first, second, message) AssertionError: 6 not less than or equal to 5 : 6은 5보다 작거나 같지 않음: 첫 번째 값이 두 번째 값보다 작거나 같지 않음.
———————————————————————
- Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예시 2:
~~~python
# test suite 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    
    # positive test function to test if value1 is less or equal than value2 
    def test_positiveForLessEqual(self): 
        first = 4
        second = 4
          
        # error message in case if  test case got failed 
        message = "first value is not less than or equal to second value."
          
        # assert function() to check if values1 is less or equal than value2 
        self.assertLessEqual(first, second, message) 
  
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
. 
———————————————————————
- Ran 1 test in 0.000s

OK
~~~

[처음으로](#목차)
***
### assertLessEqual() 함수
파이썬의 assertNotIn ()은 문자열이 other에 포함되어 있지 않은지 확인하기 위해 단위 테스트에서 사용되는 [단위 테스트 라이브러리](https://www.geeksforgeeks.org/unit-testing-python-unittest/) 함수입니다. 이 함수는 세 개의 문자열 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 키가 컨테이너 문자열에 포함되어 있지 않으면 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertNotIn(키, 컨테이너, 메시지)

- 매개변수 : assertNotIn ()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 키 : 주어진 컨테이너에서 존재 여부가 확인되는 문자열
    + 컨테이너 : 키 문자열이 검색되는 문자열
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스
~~~python
# test suite 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_negative(self): 
        key = "geeks"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is present in container."
        # assertNotIn() to check if key is in container 
        self.assertNotIn(key, container, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative (__main__.TestStringMethods)
Traceback (most recent call last):
   File "/home/e99e85838dde0c8ef29ab17fef478979.py", line 12, in test_negative
   self.assertNotIn(key, container, message)
AssertionError: 'geeks'가 예기치 않게 'geeksforgeeks'에서 발견되었습니다: 키가 컨테이너에 있습니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례
~~~python
# test suite 
import unittest 
  
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_positive(self): 
        key = "gfgs"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is present in container."
        # assertNotIn() to check if key is in container 
        self.assertNotIn(key, container, message) 
  
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~
참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertNotIn() 함수
파이썬의 assertNotIn ()은 문자열이 other에 포함되어 있지 않은지 확인하기 위해 단위 테스트에서 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 문자열 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 키가 컨테이너 문자열에 포함되어 있지 않으면 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertNotIn(키, 컨테이너, 메시지)

- 매개변수 : assertNotIn ()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 키 : 주어진 컨테이너에서 존재 여부가 확인되는 문자열
    + 컨테이너 : 키 문자열이 검색되는 문자열
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스
~~~python
 test suite 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_negative(self): 
        key = "geeks"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is present in container."
        # assertNotIn() to check if key is in container 
        self.assertNotIn(key, container, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "/home/e99e85838dde0c8ef29ab17fef478979.py", line 12, in test_negative
   self.assertNotIn(key, container, message)
AssertionError: 'geeks'가 예기치 않게 'geeksforgeeks'에서 발견되었습니다: 키가 컨테이너에 있습니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# test suite 
import unittest 
  
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_positive(self): 
        key = "gfgs"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is present in container."
        # assertNotIn() to check if key is in container 
        self.assertNotIn(key, container, message) 
  
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertNotEqual() 함수

파이썬의 assertNotEqual()은 두 값의 부등성을 확인하기 위해 단위 테스트에서 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 두 입력 값이 모두 같지 않으면 assertNotEqual()은 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertNotEqual(첫 번째 값, 두 번째 값, 메시지)

- 매개변수: assertNotEqual()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + firstValue: 함수에 의한 비교에 사용되는 모든 유형의 변수
    + secondValue: 함수에 의한 비교에 사용되는 모든 유형의 변수
    + 메시지: 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test equality of two value 
    def test_negative(self): 
        firstValue = "geeks"
        secondValue = "geeksg"
        # error message in case if test case got failed 
        message = "First value and second value are not unequal !"
        # assertNotEqual() to check unequality of first & second value 
        self.assertNotEqual(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", line 12, in test_negative
   self.assertNotEqual(첫 번째 값, 두 번째 값, 메시지)
AssertionError: 'geeks' == 'geeks' : 첫 번째 값과 두 번째 값이 같지 않습니다!
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test equality of two value 
    def test_positive(self): 
        firstValue = "geeks"
        secondValue = "geeks"
        # error message in case if test case got failed 
        message = "First value and second value are not unequal !"
        # assertNotEqual() to check equality of first & second value 
        self.assertNotEqual(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertTrue() 함수

파이썬의 assertTrue()는 단위 테스트에서 테스트 값을 true와 비교하는 데 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 두 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 테스트 값이 true이면 assertTrue()는 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertTrue(testValue, message)
 
- 매개변수 : assertTrue()는 아래에 설명과 함께 나열된 두 개의 매개변수를 허용합니다.

    + testValue : 함수의 비교에 사용되는 boolean 유형의 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case
import unittest
 
class TestStringMethods(unittest.TestCase):
    # test function 
    def test_negative(self):
        testValue = False
        # error message in case if test case got failed
        message = "Test value is not true."
        # assertTrue() to check true of test value
        self.assertTrue( testValue, message)
 
if __name__ == '__main__':
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 11번째 줄, test_negative
   self.assertNotIn(테스트값, 메시지)
AssertionError: False는 참이 아닙니다: 테스트 값이 참이 아닙니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case
import unittest
 
class TestStringMethods(unittest.TestCase):
    # test function 
    def test_positive(self):
        testValue = True
        # error message in case if test case got failed
        message = "Test value is not true."
        # assertTrue() to check true of test value
        self.assertTrue( testValue, message)
 
if __name__ == '__main__':
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertFalse() 함수

파이썬의 assertFalse ()는 단위 테스트에서 테스트 값을 false와 비교하는 데 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 두 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 테스트 값이 false이면 assertFalse ()는 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertFalse(testValue, message)

- 매개변수 : assertFalse ()는 아래에 설명과 함께 나열된 두 개의 매개변수를 허용합니다.

    + testValue : 함수에 의한 비교에 사용되는 부울 유형의 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function  
    def test_negative(self): 
        testValue = True
        # error message in case if test case got failed 
        message = "Test value is not false."
        # assetFalse() to check test value as false 
        self.assertFalse( testValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 11번째 줄, test_negative
   self.assertNotIn(테스트값, 메시지)
AssertionError: True is not false : Test value is not false.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function  
    def test_positive(self): 
        testValue = False
        # error message in case if test case got failed 
        message = "Test value is not false."
        # assertFalse() to check test value as false 
        self.assertFalse( testValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertIsNot() 함수

파이썬의 assertIsNot()은 단위 테스트에서 첫 번째와 두 번째 입력 값이 같은 객체로 평가되지 않는지 테스트하는 데 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 사용하고 assert 조건에 따라 부울 값을 반환합니다. 두 입력이 모두 같은 객체로 평가되지 않으면 assertIsNot()은 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIsNot(firstValue, secondValue, message)

- 매개변수 : assertIsNot()는 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 함수에 의한 비교에 사용되는 모든 유형의 firstValue 변수
    + secondValue : 함수에 의한 비교에 사용되는 모든 유형의 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class DummyClass: 
  x = 5
  
class TestMethods(unittest.TestCase): 
    # test function  
    def test_negative(self): 
        firstValue = DummyClass() 
        secondValue = firstValue 
        # error message in case if test case got failed 
        message = "First value & second value evaluates to same object !"
        # assertIs() to check that if first & second don't evaluated to same object 
        self.assertIsNot(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 15번째 줄, test_negative
   self.assertNotIn(첫 번째 값, 두 번째 값, 메시지)
AssertionError: 예상치 못하게 동일함: <__main__.DummyClass 객체가 0x7f75c2e33b70에 있음>
   : 첫 번째 값과 두 번째 값은 같은 객체로 평가됩니다!
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class DummyClass: 
  x = 5
  
class TestMethods(unittest.TestCase): 
    # test function to test object equality of two value 
    def test_positive(self): 
        firstValue = DummyClass() 
        secondValue = DummyClass() 
        # error message in case if test case got failed 
        message = "First value and second value evaluated to same object !"
        # assertIs() to check that if first & second don't evaluates to same object 
        self.assertIsNot(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertIs() 함수

파이썬의 assertIs()는 단위 테스트에서 첫 번째와 두 번째 입력 값이 같은 객체로 평가되는지 여부를 테스트하는 데 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 사용하고 assert 조건에 따라 부울 값을 반환합니다. 두 입력이 모두 같은 객체로 평가되면 assertIs()는 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIs(firstValue, secondValue, message)

- 매개변수 : assertIs()는 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 함수에 의한 비교에 사용되는 모든 유형의 firstValue 변수
    + secondValue : 함수에 의한 비교에 사용되는 모든 유형의 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class DummyClass: 
  x = 5
  
class TestMethods(unittest.TestCase): 
    # test function to test object equality of two value 
    def test_negative(self): 
        firstValue = DummyClass() 
        secondValue = DummyClass() 
        # error message in case if test case got failed 
        message = "First value & second value are not evaluated to same object !"
        # assertIs() to check that if first & second evaluated to same object 
        self.assertIs(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 15번째 줄, test_negative
   self.assertNotIn(첫 번째 값, 두 번째 값, 메시지)
AssertionError: <__main__.DummyClass 객체가 0x7f1d20251b70에 있습니다>
<__main__.DummyClass 객체가 0x7f1d20251ba8에 없습니다> :
 첫 번째 값과 두 번째 값은 같은 객체로 평가되지 않습니다!
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class DummyClass: 
  x = 5
  
class TestMethods(unittest.TestCase): 
    # test function to test object equality of two value 
    def test_positive(self): 
        firstValue = DummyClass() 
        secondValue = firstValue 
        # error message in case if test case got failed 
        message = "First value and second value are not evaluated to same object !"
        # assertIs() to check that if first & second evaluated to same object 
        self.assertIs(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertIsNone() 함수

파이썬의 assertIsNone ()은 단위 테스트에서 입력 값이 None 인지 아닌지 확인하는 데 사용되는 단위 테스트 라이브러리 함수입니다 . 이 함수는 두 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 입력 값이 None이면 assertIsNone ()은 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIsNone(testValue, message)

- 매개변수: assertIsNone ()은 아래에 설명과 함께 나열된 두 개의 매개변수를 허용합니다.

    + testValue : None과 같은지 확인하기 위한 입력 값으로 테스트 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class TestMethods(unittest.TestCase): 
    # test function  
    def test_negative(self): 
        firstValue = "geeks"
        # error message in case if test case got failed 
        message = "Test value is not none."
        # assertIsNone() to check that if input value is none 
        self.assertIsNone(firstValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 14번째 줄, test_negative
   self.assertNotIn(첫 번째 값, 메시지)
AssertionError: 'geeks'는 None이 아닙니다: 테스트 값이 none이 아닙니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
  
class TestMethods(unittest.TestCase): 
    # test function  
    def test_positive(self): 
        firstValue = None
        # error message in case if test case got failed 
        message = "Test value is not none."
        # assertIsNone() to check that if input value is none 
        self.assertIsNone(firstValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertIsNotNone() 함수

파이썬의 assertIsNotNone ()은 단위 테스트에서 입력 값이 None이 아닌지 확인하는 데 사용되는 단위 테스트 라이브러리 함수입니다 . 이 함수는 두 개의 매개변수를 입력으로 사용하고 assert 조건에 따라 부울 값을 반환합니다. 입력 값이 None과 같지 않으면 assertIsNotNone ()은 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIsNotNone(testValue, message)

- 매개변수: assertIsNotNone ()은 아래에 설명과 함께 나열된 두 개의 매개변수를 허용합니다.

    + testValue : None과 같은지 확인하기 위한 입력 값으로 테스트 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class TestMethods(unittest.TestCase): 
    # test function  
    def test_negative(self): 
        firstValue = None
        # error message in case if test case got failed 
        message = "Test value is none."
        # assertIsNotNone() to check that if input value is not none 
        self.assertIsNotNone(firstValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 11번째 줄, test_negative
   self.assertNotIn(첫 번째 값, 메시지)
AssertionError: 예기치 않게 None: 테스트 값이 none입니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class TestMethods(unittest.TestCase): 
    # test function  
    def test_positive(self): 
        firstValue = "geeks"
        # error message in case if test case got failed 
        message = "Test value is  none."
        # assertIsNotNone() to check that if input value is not none 
        self.assertIsNotNone(firstValue, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertEqual() 함수

파이썬의 assertEqual()은 두 값의 동일성을 확인하기 위해 단위 테스트에서 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 두 입력 값이 같으면 assertEqual()은 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertEqual(firstValue, secondValue, message)

- 매개변수: assertEqual()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 함수에 의한 비교에 사용되는 모든 유형의 firstValue 변수
    + secondValue : 함수에 의한 비교에 사용되는 모든 유형의 변수
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test equality of two value 
    def test_negative(self): 
        firstValue = "geeks"
        secondValue = "gfg"
        # error message in case if test case got failed 
        message = "First value and second value are not equal !"
        # assertEqual() to check equality of first & second value 
        self.assertEqual(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "p1.py", 12번째 줄, test_negative
   self.assertNotIn(첫 번째 값, 두 번째 값, 메시지)
AssertionError: 'geeks' != 'gfg'
  - geeks
  + gfg
  : 첫 번째 값과 두 번째 값이 같지 않습니다!
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# unit test case 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test equality of two value 
    def test_positive(self): 
        firstValue = "geeks"
        secondValue = "geeks"
        # error message in case if test case got failed 
        message = "First value and second value are not equal !"
        # assertEqual() to check equality of first & second value 
        self.assertEqual(firstValue, secondValue, message) 
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## assertIn() 함수

파이썬의 assertIn()은 문자열이 other에 포함되어 있는지 여부를 확인하기 위해 단위 테스트에서 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 문자열 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 키가 컨테이너 문자열에 포함되어 있으면 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIn(키, 컨테이너, 메시지)

- 매개변수 : assertIn()은 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + 키 : 주어진 컨테이너에서 존재 여부가 확인되는 문자열
    + 컨테이너 : 키 문자열이 검색되는 문자열
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# test suite 
import unittest 
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_negative(self): 
        key = "gfg"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is not in container."
        # assertIn() to check if key is in container 
        self.assertIn(key, container, message) 
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "/home/e99e85838dde0c8ef29ab17fef478979.py", line 12, in test_negative
   self.assertNotIn(key, container, message)
AssertionError: 'geeksforgeeks'에서 'gfg'를 찾을 수 없습니다: 키가 컨테이너에 없습니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# test suite 
import unittest 
  
  
class TestStringMethods(unittest.TestCase): 
    # test function to test whether key is present in container 
    def test_positive(self): 
        key = "geeks"
        container = "geeksforgeeks"
        # error message in case if test case got failed 
        message = "key is not in container."
        # assertIn() to check if key is in container 
        self.assertIn(key, container, message) 
  
  
if __name__ == '__main__': 
    unittest.main() 
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertNotIsInstance() 함수

파이썬의 assertNotIsInstance ()는 객체가 주어진 클래스의 인스턴스가 아닌지 확인하기 위해 단위 테스트에서 사용되는 단위 테스트 라이브러리 함수입니다. 이 함수는 세 개의 매개변수를 입력으로 받고 assert 조건에 따라 부울 값을 반환합니다. 객체가 주어진 클래스의 인스턴스가 아니면 true를 반환하고 그렇지 않으면 false를 반환합니다.

- 구문: assertIsInstance(객체, 클래스 이름, 메시지)

- 매개변수 : assertNotIsInstance ()는 아래에 설명과 함께 나열된 세 개의 매개변수를 허용합니다.

    + object : 주어진 클래스의 인스턴스로 확인되는 객체
    + className : 객체 인스턴스와 비교할 클래스 이름
    + 메시지 : 테스트 케이스가 실패했을 때 표시되는 메시지인 문자열 문장입니다.

아래에는 주어진 assert 함수에 대한 긍정적 및 부정적 테스트 사례를 설명하는 두 가지 다른 예가 나와 있습니다.

#### 예제 1: 부정 테스트 케이스

~~~python
# test suite 
import unittest 
  
# test class 
class Myclass: 
    x = 5
  
class TestClass(unittest.TestCase): 
    # test function to test whether obj is instance of class 
    def test_negative(self): 
        objectName = Myclass() 
        # error message in case if test case got failed 
        message = "given object is  instance of Myclass."
        # assertIsInstance() to check if obj is instance of class 
        self.assertNotIsInstance(objectName, Myclass, message) 
  
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
F
================================================= =====================
FAIL: test_negative(__main__.TestStringMethods)
Traceback (most recent call last):
   File "/home/e99e85838dde0c8ef29ab17fef478979.py", line 17, in test_negative
   self.assertNotIn(key, container, message)
AssertionError: <__main__.Myclass 객체 at 0x7fab0d3affd0>는 <class '__main__.Myclass'>의 인스턴스입니다. 주어진 객체는 Myclass의 인스턴스입니다.
------------------------------------- -------
Ran 1 test in 0.000s

FAILED (failures=1)
~~~

#### 예제 2: 긍정적 테스트 사례

~~~python
# test suite 
import unittest 
  
# test class 
class Myclass: 
    x = 5
  
class Myclass2: 
    x = 5
      
class TestClass(unittest.TestCase): 
    # test function to test whether obj is instance of class 
    def test_negative(self): 
        objectName = Myclass() 
        # error message in case if test case got failed 
        message = "given object is instance of Myclass."
        # assert function() to check if obj is instance of class 
        self.assertNotIsInstance(objectName, Myclass2, message) 
  
  
if __name__ == '__main__': 
    unittest.main()
~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html

[처음으로](#목차)
***
## assertIsInstance() 함수

#### 예제 1: 부정 테스트 케이스

~~~python

~~~

- 출력
~~~

~~~

#### 예제 2: 긍정적 테스트 사례

~~~python

~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## assertNotAlmostEqual() 함수
~~~python

~~~

- 출력
~~~

~~~

~~~python

~~~

- 출력
~~~

~~~



[처음으로](#목차)
***
## assertGreater() 함수

#### 예제 1: 부정 테스트 케이스

~~~python

~~~

- 출력
~~~

~~~

#### 예제 2: 긍정적 테스트 사례

~~~python

~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## assertGreaterEqual() 함수

#### 예제 1: 부정 테스트 케이스

~~~python

~~~

- 출력
~~~

~~~

#### 예제 2: 긍정적 테스트 사례

~~~python

~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## assertLess() 함수

#### 예제 1: 부정 테스트 케이스

~~~python

~~~

- 출력
~~~

~~~

#### 예제 2: 긍정적 테스트 사례

~~~python

~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## assertAlmostEqual() 함수

#### 예제 1: 부정 테스트 케이스

~~~python

~~~

- 출력
~~~

~~~

#### 예제 2: 긍정적 테스트 사례

~~~python

~~~

- 출력
~~~
.
------------------------------------- -------
Ran 1 test in 0.000s

OK
~~~

참고 : https://docs.python.org/3/library/unittest.html


[처음으로](#목차)
***
## 파이썬 | 단위 테스트에서의 예외적 조건 테스트

[처음으로](#목차)
***
## 파이썬에서 단위 테스트 시작하기

[처음으로](#목차)
***
## 단위 테스트를 위해 Pytest를 사용하는 방법

[처음으로](#목차)
***
## 파이썬 단위 테스트를 이용한 웹 크롤러 함수를 멋지게 모의하는 방법은?

[처음으로](#목차)
***






























































































































































