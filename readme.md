SVG to Next.js 컴포넌트 변환기

SVG 파일을 Next.js 애플리케이션에서 사용 가능한 React 컴포넌트로 손쉽게 변환하고 다운로드할 수 있는 웹 기반 도구입니다. 복수 파일 일괄 처리, 파일명 자동 변환, 그리고 path 태그에 클래스 추가 기능까지 제공하여 개발 워크플로우를 간소화합니다.



✨ 주요 기능

직관적인 인터페이스: SVG 파일을 드래그 앤 드롭하거나 클릭하여 쉽게 업로드할 수 있습니다.



일괄 변환 및 다운로드: 여러 개의 SVG 파일을 한 번에 변환하고 .zip 아카이브로 일괄 다운로드할 수 있습니다.



스마트 파일명 변환:



search.svg 

rightarrow Search.tsx (첫 글자 대문자)



kebab-case.svg 

rightarrow KebobCase.tsx (PascalCase 변환)



원본 SVG 속성 유지: 변환된 컴포넌트는 원본 SVG의 width, height, fill, viewBox 속성 값을 그대로 유지합니다.




개별 파일 다운로드: 변환된 각 컴포넌트 옆의 버튼을 클릭하여 개별적으로 다운로드할 수 있습니다.



리스트 초기화: 변환된 파일 목록을 한 번에 비울 수 있는 초기화 버튼을 제공합니다.



개별 파일 삭제: 목록에서 특정 SVG 파일을 개별적으로 제거할 수 있습니다.



🚀 사용 방법

웹사이트 열기: 변환기 웹사이트를 브라우저에서 엽니다.



SVG 파일 업로드:



"SVG 파일을 끌어다 놓거나 클릭하여 선택" 영역에 변환하고자 하는 SVG 파일을 끌어다 놓습니다.



또는 해당 영역을 클릭하여 파일 선택 대화 상자에서 SVG 파일을 선택합니다. (복수 선택 가능)



변환 확인: 업로드된 파일은 자동으로 변환되어 목록에 추가됩니다. 원본 파일명과 변환된 컴포넌트 파일명이 함께 표시됩니다.



파일 다운로드:



개별 다운로드: 각 변환된 컴포넌트 옆의 다운로드 버튼을 클릭합니다.



일괄 다운로드: 모든 컴포넌트 다운로드 (.zip) 버튼을 클릭하여 모든 변환된 파일을 하나의 zip 파일로 받습니다.



리스트 관리:



리스트 초기화 버튼을 클릭하여 현재 변환된 파일 목록을 모두 지울 수 있습니다.



각 파일 옆의 삭제 버튼을 클릭하여 개별 파일을 목록에서 제거할 수 있습니다.



💻 Next.js 컴포넌트 구조

변환된 .tsx 파일은 다음과 같은 기본 React 컴포넌트 구조를 가집니다:



interface Props {

&nbsp;   className?: string; // className 속성을 선택적으로 만듭니다.

}



const YourComponentName = (props: Props) => (

&nbsp;   <svg

&nbsp;       className={props.className}

&nbsp;       xmlns="http://www.w3.org/2000/svg"

&nbsp;       width="\[원본 SVG Width]"

&nbsp;       height="\[원본 SVG Height]"

&nbsp;       fill="\[원본 SVG Fill]"

&nbsp;       viewBox="\[원본 SVG ViewBox]"

&nbsp;   >

&nbsp;       {/\* 여기에 변환된 SVG 내부 요소들 (JSX 형식) \*/}

&nbsp;       <path d="..." className="path" stroke="..." strokeWidth="..." />

&nbsp;       {/\* ... 다른 SVG 요소들 ... \*/}

&nbsp;   </svg>

);



export default YourComponentName;



Next.js 프로젝트에서 사용 예시

변환된 .tsx 파일을 Next.js 프로젝트의 components 폴더나 적절한 위치에 저장한 후 다음과 같이 가져와 사용할 수 있습니다:



// components/MyIcon.tsx (예시)

import MyIcon from './components/MyIcon'; // 실제 파일 경로에 맞게 수정



function MyPage() {

&nbsp; return (

&nbsp;   <div>

&nbsp;     <h1>내 페이지</h1>

&nbsp;     {/\* className을 통해 Tailwind CSS 유틸리티 클래스 적용 가능 \*/}

&nbsp;     <MyIcon className="w-10 h-10 text-blue-500" />

&nbsp;     <MyIcon className="w-6 h-6 text-green-600 hover:text-green-800" />

&nbsp;   </div>

&nbsp; );

}



export default MyPage;



🛠️ 사용된 기술

HTML5: 웹 페이지 구조를 위한 마크업 언어.



CSS (Tailwind CSS): 빠르고 반응형인 UI 스타일링을 위한 유틸리티 우선 CSS 프레임워크.



JavaScript: 동적인 기능 구현 및 파일 처리 로직.



JSZip: 클라이언트 측에서 ZIP 파일을 생성하고 조작하기 위한 라이브러리.



FileSaver.js: 클라이언트 측에서 파일을 저장(다운로드)하기 위한 라이브러리.

