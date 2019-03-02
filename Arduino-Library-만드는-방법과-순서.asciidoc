# 제작 순서
`입/출력 핀(Pin) 및 변수 정의(head_file)` ->` 헤드파일에 입/출력 변수에 의한 함수 코딩(cpp_file)` -> `실행 파일(ino_file)`
1. 입력(Input)과 출력(Output) 그리고 전달함수 즉 함수(Function)을 정의한다.   Input -> Function -> Output
2. 입력없이 단순 실행만 한하면  `void Function()`, 출력없이 입력만 있다면 `Function(변수 a, 변수 b..)` 그리고 둘 다 있다면 
   `반환(return) 변수 Function (변수 a, 변수 b..)` 등의 형태로 cpp파일로 만든다고 염두에 두고
3. 입/출력 핀(Pin) 및 변수 정의하는 head_file은 아래와 같은 의 표준 포맷을 기준으로 Coding한다.
***
    #define abc_H
    #include "Arduino.h"
    class abc {
       public:          //functions  for main excute
           abc() { };
           ~abc() { };
           functions(); // + vars for main excute
       private:
           type _var, functions() within library
    };
    #endif
***
