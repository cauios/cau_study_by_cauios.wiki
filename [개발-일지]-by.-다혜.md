다혜의 개발 일지

<DAY 9> 2018.04.02
* 익스플로어 개발 전담

[1] Today's objectives
- writing/explore feed에서 photo 지우기
- detail view 완성
- 검색 틀 세우기

1. writing/explore feed에서 photo 지우기
(1) photo 관련 source code 및 UIobject 추려내기
- exploreViewController.swift 무
- Post.swift -> class var, extension post.photoUrl
- ExploreTableViewCell.swift -> Outlet exploreImageView, func updateView() let photoUrlString
- writingViewController.swift -> Outlet writingImageView, func uploadButton_Click, func sendDataToDatabase, var selectedImage: UIImage?, override func viewDidLoad() let tapGesture, @obj func handleSelectWritingImageView(), extension WritingViewController
- Writing VC -> WritingImageView
- Explore VC -> ExploreImageView


[2] Additional Info to fix or implement
(1) Error checking with a pop up message using PorgressHUD(Lec.18)
ProgressHUD 쓰임 at implemented funcs on signIn & singUP 
- bridging-Header.h 통해 obj-C에서 swift로 변환됨
- ProgressHUD.showSuccess() //report Success
- ProgressHUD.showError() //report Error



[3] Have to do next
