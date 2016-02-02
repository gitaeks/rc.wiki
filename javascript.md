# 모달 modal.js

# 전환 페이지 (Page Transitions).page.js

# 팝오버 popover.js
어떤 요소에 부가적인 정보를 위해 작은 콘텐츠 오버레이를 추가합니다. 제목과 콘텐츠의 길이가 0 인 팝오버는 절대 보여지지 않습니다.
> #### 플러그인 의존성
> 팝오버는 rc 플러그인이 반드시 포함되어야 합니다. 


> #### Opt-in 기능성
> 성능 이유로, 툴팁과 팝오버 data-api 들은 opt-in 입니다. 이 의미는 당신은 그들을 스스로 초기화 해야한다는 것입니다.
> 페이지의 모든 팝오버를 초기화하는 한가지 방법은 그들을 `data-toggle` 로 선택하는 것입니다.

```
$(function () {
    $('[data-toggle="popover"]').popover()
    })
```

## 사용법
자바스크립트로 팝오버를 설치합니다.
```
$('#example').popover(options)
```
### 옵션
옵션은 data 속성이나 자바스크립트로 전해질 수 있다. data 속성은 `data-animation=""` 처럼 `data-`에 옵션명을 덧붙히면 됩니다

| 이름  | 유형 | 기본값 | 설명 |
| --- | --- | --- | --- |
| animation  | boolean  | true  | 팝오버에 페이드 전환을 적용합니다.  |
| backdrop  | boolean or the string `static`  | true  |  배경을 포함합니다. 그렇지 않으면, 클릭 시 모달을 닫지 않는 배경을 위해 `static` 을 명시하세요.  |
| container  | string | true  | 특정 요소에 팝오버를 붙힙니다. 예: `container: 'body'` 이 옵션은 특히 작동하는 요소 근처 문서흐름에서 팝오버를 위치하는데 유용합니다. - 팝오버가 윈도우가 리사이즈 되는 동안 작동하는 요소로부터 멀리 떠다니는 것을 막아줍니다  |


# 팝업 popup.js

# 쉬트 sheet.js

# 로더 loader.js

# 피드백 feedback.js