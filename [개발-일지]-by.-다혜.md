다혜의 개발 일지

<DAY 9> 2018.04.02
* 익스플로어 개발 전담

[1] Today's objectives
- writing/explore feed에서 photo 지우기
- detail view 완성
- 검색 틀 세우기

1. writing/explore feed에서 photo 지우기
(1) photo 관련 source code 및 UIObject 추려내기
- exploreViewController.swift 무
- Post.swift -> class var, extension post.photoUrl
- ExploreTableViewCell.swift -> Outlet exploreImageView, func updateView() let photoUrlString
- writingViewController.swift -> Outlet writingImageView, func uploadButton_Click, func sendDataToDatabase, var selectedImage: UIImage?, override func viewDidLoad() let tapGesture, @obj func handleSelectWritingImageView(), extension WritingViewController
- Writing VC -> WritingImageView
- Explore VC -> ExploreImageView

(2) Remove those things in the reverse order of implementation
- Post.swift
- ExploreTableViewCell.swift
- Explore VC
- writingViewController.swift
- Writing VC

(3) parts to check in the middle of the removing process
- Is it okay to remove the parameter 'photoUrl: String' of sendDataToDatabase func?
-> Working perfectly
- Comment out func textFieldDidChange & handleTextField AND move the source code of it into func uploadButton_click changing all source code related to photos into that of textFieldDidChange.

[2] Additional Info to fix or implement
(1) Error checking with a pop up message using PorgressHUD(Lec.18)
ProgressHUD 쓰임 at implemented funcs on signIn & singUP 
- bridging-Header.h 통해 obj-C에서 swift로 변환됨
- ProgressHUD.showSuccess() //report Success
- ProgressHUD.showError() //report Error

(2) Difference between viewDidLoad and viewWillAppear
ViewDidLoad is called when the view is loaded in to memory.
i.e if you are using storyboard, the app has unarchived the view and loaded it into memory(not yet on screen).
When the app is ready to load the view on the screen it will call the viewWillAppear method.
In your case, if you want to execute code before the view appears on screen, you could add it in either viewDidLoad or viewWillAppear.(https://stackoverflow.com/questions/33751109/why-viewdidload-gets-called-before-viewwillappear/33751143) 


[3] Have to do next
