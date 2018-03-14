<Github 작업 환경 구현하기>
이 작업은 https://gmlwjd9405.github.io/2017/10/28/how-to-collaborate-on-GitHub-2.html 기반으로 작업하되, 조금 더 디테일한 설명 덧붙였습니다.

* upstream repository와 origin repository 이름 구분해주세요
* upstream repository는 cauios/cau_study_by_cauios이구요 (url - https://github.com/cauios/cau_study_by_cauios.git)
* 여러분의 개인 origin repository는 여러분아이디명/cau_study_by_cauios가 될 것입니다. 제 예를 들면 joyfuldahye/cau_study_by_cauios 이런식으로요! (url - https://github.com/joyfuldahye/cau_study_by_cauios.git)

<작업 tutorial> 
[1] 포크하기

 https://github.com/cauios/cau_study_by_cauios 에 들어가서 fork 떠서 나의 origin remote repository 만들기
포스팅 상의 2. 중앙 원격 저장소를 포스해서 자신만의 원격 저장소 만들기를 참고해서 작업해주세요

[2] 자신의 local mac에 작업할디렉토리 생성해주기 (즉, 폴더 생성해주기)
예시: /Users/Davee/Desktop/github 라는 디렉토리 생성. 참고로 예시에서 Davee는 맥유저네임입니다.
이 디렉토리 안에 나의 local 작업환경을 구현할 것임. 즉 이 프로젝트와 관련된 모든 작업은 이 디렉토리 안에서 이뤄질 것.

[3] 해당 디렉토리 안에 로컬 저장소 만들기

포스팅 상의 3.을 기반으로 진행하되, 커맨드의 위치가 [2]에서 생성한 디렉토리여야 합니다.
‘작업디렉토리명 맥의유저네임$’ 상태에서 깃 커맨드를 입력하는 것이지요.
즉, 위의 예시를 활용하면 
‘github Davee$’ 상태에서 깃 커맨드를 작성하는 것입니다.

이때 주의사항은 우리의 중앙 원격 저장소(upstream)이 아닌 나 개인의 원격 저장소(origin) 것을 클론해야 한다는 것입니다.
저의 깃헙 유저네임이 joyfuldahye이므로 저의 경우 origin 주소는 https://github.com/joyfuldahye/cau_study_by_cauios.git 입니다.

따라서 저의 예시대로 진행하면

daveeui-mbp:github Davee$ git clone https://github.com/joyfuldahye/cau_study_by_cauios.git

$ 전까지는 커맨드 진행하는 디텍토리와 유저를 나타내는 것이고, 직접 입력하는 커맨드는 $ 이후인 git clone https://github.com/joyfuldahye/cau_study_by_cauios.git
가 되는 것이지요.

[4] upstream과 origin연결하기
방금까지의 작업으로 origin과 local의 연결은 완료가 되었습니다. 즉, 이미 origin은 생성이 된 상황인 거죠. 이제는, upstream과 origin을 연결해야겠죠.

포스팅의 4.를 활용하되 이 때 디렉토리 위치를 잘 확인해야 합니다!

클론을 떠서 내깃헙작업디렉토리 안에 이제 프로젝트 폴더가 생겼을 것입니다! 바로 그 폴더로 커맨드 명령 위치를 옮겨야 합니다.

위의 예시대로 하면, 내깃헙작업디렉토리 안에 생긴 프로젝트 폴더 명은 깃헙상프로젝트명과 같은’cau_study_by_cauios’입니다.

따라서 

$ cd /Users/Davee/Desktop/github/cau_study_by_cauios

이렇게 입력해서 해당 위치로 이동하구요!

그럼 위치가

daveeui-mbp:cau_study_by_cauios Davee$ 

이런 방식으로 될 것입니다! 즉 우리의 그 프로젝트 폴더 위치에 있게 되어요! 이제 이 상황에서 포스팅의 4.에 나온 명령어를 사용하면 됩니다

daveeui-mbp:cau_study_by_cauios Davee$  git remote add upstream https://github.com/cauios/cau_study_by_cauios.git

[5] 생성된 업스트림, 오리진 현황 확인하기
위의 작업까지 마치면 이제 업스트림과 오리진이 잘 연결되었는지 확인해봐야겠죠

윗 단계와 마찬가지로 프로젝트폴더 위치 상에서 ‘git remote -v’커멘드를 치면 됩니다.

저의 예시로 보면

daveeui-mbp:cau_study_by_cauios Davee$ git remote -v

이렇구요! 이에 대한 결과는

origin	https://github.com/joyfuldahye/cau_study_by_cauios.git (fetch)
origin	https://github.com/joyfuldahye/cau_study_by_cauios.git (push)
upstream	https://github.com/cauios/cau_study_by_cauios.git (fetch)
upstream	https://github.com/cauios/cau_study_by_cauios.git (push)

이렇게 뜹니다!! :)