## 뭐 하는 프로젝트인가요?
설명에 있잖아요. ActiveX 만드는 프로젝트입니다.

## 로드맵
### 동작 확인 완료
- AhnLab Safe Transaction (`ASTxHandler`)
- K-Defense (`KDefenseHander`)
- MagicLine4NP (`MagicLineHandler`)
- Wizvera Veraport (`VeraportHandler`)

### 구현중
- AnySign for PC (`AnySignHandler`)
- INISafe CrossWeb (`CrossWebHandler`)
- TouchEnExKey (`TouchEnNxHandler`)

### 구현 예정
- nProtect Online Security (`NProtectHandler`)

## 프로젝트 구조
- `Handlers/`: 실제 각 "플러그인" 을 구현하는 핸들러 코드들의 집합
- `Resources/`: 이미지나 기타 파일 등 리소스 파일들의 집합

## 개발 환경
* [Visual Studio 2017 Preview version 15.3](https://www.visualstudio.com/vs/preview/)
* [.NET Core 2.0 Preview 1](https://www.microsoft.com/net/core/preview)

## FAQ
- 왜 굳이 아직 릴리즈되지도 않은 닷넷 코어 2.0을 써서 VS 2017 프리뷰를 귀찮게 설치해야 하나요?
  - 닷넷 코어 1.1은 아직 닷넷 프레임워크에서 포팅되지 않는 기능이 많고 여러모로 불완전합니다.
- 그럼 왜 굳이 닷넷 코어를 써야 하나요? 그냥 닷넷 프레임워크나 아예 파이썬 같은걸 쓰면 안 되나요?
  - 그냥 써 보고 싶었어요. 사실 지금 생각하면 대체 왜 그런 생각을 했나 모르겠네요.
- 주변 사람들한테 이 레포 말하고 다녀도 되나요?
  - 공개적인 장소에서는 아니요. 폐쇄된 장소에서는 괜찮습니다.
- 기여하고 싶어요!
  - 기여해주세요! 저는 귀찮아서 더 못 해먹겠어요.