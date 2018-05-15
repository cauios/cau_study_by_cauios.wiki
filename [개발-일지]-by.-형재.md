형재의 개발 일지

podfile만들기 위해서 프로젝트를 생성한 후 pod init 명령을 내릴때 RuntimeError - [Xcodeproj] Unknown object version. 에러가 뜬다면,
=> Sudo gem install cocoapods --pre 하면 된다.

16진수 color를 사용할 수 있게 하는 코드(hex color) : https://crunchybagel.com/working-with-hex-colors-in-swift-3/

TextFieldEffects 라이브러리 사용하는데 있어서
dlopen(TextFieldEffects.framework, 1): no suitable image found. Did find: TextFieldEffects.framework: required code signature missing for 'TextFieldEffects.framework' 에러 나왔을떄 대처법.
-> swift 파일의 @IBDesignable를 지워준다. 그리고 잠시 기본 텍스트필드 클래스로 변경하고 텍스트필드의 사이즈를 캔버스와 알맞게 맞춰준다.

180514(월) <채팅앱 개발>
