## 개발 환경
* [Visual Studio 2017 Preview version 15.3](https://www.visualstudio.com/vs/preview/)
* [.NET Core 2.0 Preview 1](https://www.microsoft.com/net/core/preview)

## 프로젝트 구조
- `Handlers/`: 실제 각 "플러그인" 을 구현하는 핸들러 코드들의 집합
- `Resources/`: 이미지나 기타 파일 등 리소스 파일들의 집합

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