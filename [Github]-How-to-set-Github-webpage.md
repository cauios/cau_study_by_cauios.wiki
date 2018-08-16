[Set Basic Structure]

1. Basic setting tutorial - https://guides.github.com/features/pages/

2. How to customize contents of Git webpage - http://jmcglone.com/guides/github-pages/

----------------------------------------------------------------------------------------

[How to actually edit the downloaded template]

기본적으로 각각의 템플릿은 css폴더, fonts폴더, images폴더, js폴더, index.html파일을 갖고있다. 이 외에도 각각의 템플릿마다 그 구성요소는 상이하다.

각각의 템플릿이 갖고 있는 구성요소 모두를 github에 업로드해야 한다. 이때 폴더와 각 파일들이 다운로드 받은 그 상태의 위계 그대로 업로드 되도록 주의해야 한다. 이 구성요소를 모두 업로드해야 이미지, 폰트, 기타 에니메이션 효과들이 템플릿대로 적용될 수 있다.

index.html에서는 웹페이지상에 실제로 개제할 디테일한 내용들과 이미지들을 선택해 올리는 파일이다. 가장 쉽게 템플릿을 나의 웹페이지로 수정하는 방법은 바로 index.html을 수정하는 방법이다.

웹페이지를 구현할 github repository에 템플릿의 폴더/파일들을 모두 업로드 했다면, index.html을 local 또는 GitHub 상의 editor를 활용해 수정하면 된다.

1. index.html 상의 word text 수정하기.
template에 딸려 있는 index.html을 클릭하면 해당 템플릿을 브라우저 상에서 실행해 볼 수 있다. 이때 실행된 화면과 index.html 소스코드를 비교해가며 템플릿 상 텍스트가 들어가 있는 위치를 파악해 그에 맞춰 내가 각각의 index.html 상에서 해당 위치에 해당하는 소스코드에 입력되어있는 기존 텍스를 지우고 그자리에 내가 원하는 텍스트 내용을 입력하면 된다.

2. index.html 상의 images 수정하기.
우선 내가 webpage에서 사용하길 원하는 images를 템플릿의 images 폴더에 업로드 해야 한다. 이때 github repository상의 images 폴더에 파일을 업로드해도 괜찮고, 또는 내 로컬의 images 폴더에 이미지를 업뎃한 후 이를 github repository로 푸쉬해도 된다. 이때 중요한 것은, 해당 이미지파일이 반드시 github repository images 폴더에 존재해야 한다는 것이다.

images 폴더에 넣어준 이미지파일들을 실제로 웹페이지에 적용하기 위해선 index.html을 수정해줘야 한다. 수정 방법은 텍스트를 수정하는 방법과 같은 방식으로 시도하면 된다. 이미지들은 보통 img src="images/mobile5.png" alt="" 와 같은 방식으로 들어가 있다. 즉, 모든 이미지파일 이름 앞에서는 그 이미지가 소속된 디렉토리인 "images/"라는 키워드를 앞에 붙여주고 바로 그 뒤에 이미지 파일 이름과 확장자명을 덧붙여주면 된다. 요약하자면, "images/name_of_image_file.image_type" 이런 방식으로 적으면 되는 것이다.

이때도 역시 template 의 본래 index.html와 images 폴더에 업로드 된 이미지들을 비교해가며 웹페이지의 어떤 자리에 어떤 이미지 파일이 들어가있는지 파악한 후 해당 index.html 에서 해당 이미지 파일이 올려져 있는 곳을 파악해 그 자리를 내가 원하는 이미지 파일로 대체하면 된다.


----------------------------------------------------------------------------------------


[Understanding of HTML]

구글 상에 html을 이해하기 위한 설명 자료가 정말 많다. 템플릿 내용을 단순 수정하기 위해서는 아주 기초적인 html 지식만 갖고 있어도 무방하다. "https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics" 등 아주 다양한 컨텐츠가 있으니 구글 자료를 참고하면 좋을 것 같다.