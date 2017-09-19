이 위키 문서는 영어 논문 작성 시 꿀팁에 대하여 기술합니다.

논문 작성 시의 Convention은 주로 아는 형 또는 아는 형의 아는 형 또는 아는 형의 아는 형의 아는 동생을 통해 구비전승 됩니다.

이 문서에서는 그렇게 전승되어 온, 검색하기는 또 애매한 영문 논문 작성시의 꿀팁에 대하여 파트 별로 이야기합니다.

# 꿀팁 Pt1; tex 편집에 관하여

논문을 쓸 때 tex('텍스'라고 읽지 않고 '텍'이라고 읽는다고 함...) 문법을 사용하여 작성하는 경우가 많음.

tex는 C-code 처럼 생각하면 되는데,

* 프로그램 작성 시 : **'C-code 작성 -> 컴파일 -> 바이너리'** 과정을 거치는 것 처럼
* 논문(pdf 파일) 작성 시 : **'tex 파일 작성 -> tex 컴파일' -> 'pdf 파일'** 과정을 거치면 됨. 

따라서, tex 파일 컴파일을 위해서 tex 컴파일러도 필요하고, 여러 유용한 기능들을 사용하기 위한(C로 치면 라이브러리) 패키지들도 필요함.

이런걸 모두 다운로드 받는 건 매우 매우 귀찮고 오래 걸리는 일(진짜로 2시간 정도 소비됨)이므로 웹 기반 tex 편집 도구인 [ShareLaTeX](https://ko.sharelatex.com/)를 쓰는 것을 추천.

ShareLaTeX은 tex 컴파일러, 패키지 등을 설치할 필요 없이 바로바로 논문 작성이 가능함.

**NOTE.** 2017년 09월 기준 우리 연구실에서 ShareLaTeX이 설치된 서버를 가지고 있으므로 새로 논문 작성이 필요한 경우 관리자에게 계정을 만들어 달라고 요청하면 됨.

# 꿀팁 Pt2; Title 및 Authors에 관하여

보통 논문을 제출할 학회에서는 Template tex 파일을 제공함.

제목과 저자에 대한 표기 형식이 구체적으로 주어져 있다면 주어진 형식을 따르는 것을 기본으로 해야함.

그 외 제목과 저자 파트에 일반적으로 적용해 볼 수 있는 팁들은 아래와 같음.

### 꿀팁 Pt2.1. Title 표기

보통 제목에 특수문자는 넣지 않고, 몇몇 접속사/전치사 같은 단어를 제외하고는 모두 첫 글자를 대문자로 적는 경우가 많음.

> 어색한 제목 : Functionally And Temporally Correct Simulation Of Cyber-Systems For Automotive Systems

> 자연스러운 제목 : Functionally and Temporally Correct Simulation of Cyber-Systems for Automotive Systems

첫 글자를 대문자로 표기하지 않는 단어들의 예)

> as a, an, and, as, at, but, by, for, in, nor, of, on, or, the, to, up

### 꿀팁 Pt2.2. Author 표기

대부분의 경우 논문의 저자에 교수님이 저자로 들어가게 되는데 교수님 이름은 대체로 마지막에 ', and 이름' 형식으로 표기함.

예를 들어, Tiger 교수님 연구실의 Dog, Cat, Turtle 학생이 논문을 작성하여 제출하는 경우,

> 어색한 표기 : Dog, Cat, Turtle, Tiger

> 자연스러운 표기 : Dog, Cat, Turtle, and Tiger

# 꿀팁 Pt3; Abstract 및 Introduction에 관하여

### 꿀팁 Pt3.1. 약어 표기

abstract나 introduction에서 논문 전체에서 자주 사용될 길이가 긴 용어에 대해 약어를 표기하고, 이후 기술에서는 약어로 대체하는 경우가 많음.

예를 들어, 'What You See Is What You Get'을 WYSIWYG으로 줄여서 표기하는 경우 등.

약어 표기는 보통 '풀네임 (약어)'형식으로 표기함. 이 때, 풀네임과 약어 사이에 공백이 있어야하며, 풀네임의 알파벳 중 약어에서 드러날 알파벳은 대문자로 표기되어야 함.

> 어색한 표기들 : ECU(Electronic Control Unit), Electronic Control Unit(ECU); 전자는 풀네임/약어 순서 틀림. 후자는 공백 없음.

> 자연스러운 표기 : Electronic Control Unit (ECU)

# 꿀팁 Pt4; 본문에 관하여

# 꿀팁 Pt5; Conclusion에 대하여

# 꿀팁 Pt6; Reference에 대하여

### 꿀팁 Pt6.1. Accept은 되었는데 아직 권/호수를 모르는 논문 참고한 경우

간혹 자기가 소속된 연구실 논문 중 아직 권/호수가 정해지지 않은 accept 논문을 참고하게 되는 경우에는 'to appear in' 이라는 표현을 사용함.

사용 예) 표기 형식 자체는 제출 학회에서 명시한 형식을 따라야 함.

> Dog, Cat, Turtle and Tiger, Jungle Management System. to appear in IEEE Real-Time Systems Symposium(RTSS), Dec. 2020.

# 꿀팁 Pt7; 기타 잡스러운 꿀팁

### 꿀팁 Pt7.1. Page limit을 넘어갈 때, 시도해 볼 수 있는 일들

a. Title과 Author 사이, Author과 Column 사이를 vpsace{음수cm}를 사용해서 줄여본다. 운 좋으면 5-6줄 정도 벌 수 있음.

b. itemize 블록의 좌측 여백을 줄여본다. 운 좋으면 1줄 벌 수 있음. 아래는 예제 코드.

`
        \begin{itemize}
            \item \textbf{Functionally and temporally correct simulation:} Tasks simulated on our tool preserve the same behaviors as if they were executed in the real ECUs. This means that all the tasks simulated on our tool send/receive the same data to/from the physical system at the same time guaranteeing identical performance as if they were executed on the real ECUs. For more details, readers are referred to \cite{RTSS:KS}.
            
            \item \textbf{Static and dynamic memory analysis:} Our tool provides static/dynamic memory usage of tasks. Using this feature, developers are able to adjust memory resources in advance to make tasks fit into the target ECU and ensure memory overflow will not occur when tasks are running on that target ECU.
            
            \item \textbf{Real-time hybrid simulation:} In the development process, some ECUs are implemented before others. Our tool is applicable to such hybrid environments by simulating only unimplemented ECUs interacting with the already implemented ECUs in real-time.
            
            \item \textbf{Automatic generation of ECU executable:} After verifying the design, our tool can automatically generate the ELF files for each ECU by merging the microkernel and task codes. The task codes may be hand-written C codes or MATLAB auto-generated codes.
        \end{itemize}
`