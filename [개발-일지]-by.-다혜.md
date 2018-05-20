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
(1) Error checking with a pop up message using ProgressHUD(Lec.18)
ProgressHUD 쓰임 at implemented funcs on signIn & singUP 
- bridging-Header.h 통해 obj-C에서 swift로 변환됨
- ProgressHUD.showSuccess() //report Success
- ProgressHUD.showError() //report Error

(2) Analysis of ProgressHUD part of the uploadButton_Click
- imageData를 firebase friendly format 으로 DB에 push 하기 위해서, storageRef on FB에 imageData를 push.
- storageRef is where we want to store photos
<Implementation of signUp 참고하기>
- we put all photo in a folder, under the STORAGE_ROOF_REF
- each photo has a relative path which we chose to be the corresponding FB user Id
- this is like directly structure of our computers, we have a root folder with a sub folder containing all profile photos. Each has a name using the current user id.
<Implement to send photo data to DB>
- The storage data should be tied up with the user info
- So, we need to generate some sort of id for each post.
- It's up to you to choose this relative path, but make sure its name is meaningful
- Swift는 unique id automatically allocate해주는 기능 내장. NSUUID() 임.
- NSUUID().uuidString 은 the unique id를 convert into the string format.
- 지금 우리가 구현 중인 FB method는 requires string input

(3) Difference between viewDidLoad and viewWillAppear
ViewDidLoad is called when the view is loaded in to memory.
i.e if you are using storyboard, the app has unarchived the view and loaded it into memory(not yet on screen).
When the app is ready to load the view on the screen it will call the viewWillAppear method.
In your case, if you want to execute code before the view appears on screen, you could add it in either viewDidLoad or viewWillAppear.(https://stackoverflow.com/questions/33751109/why-viewdidload-gets-called-before-viewwillappear/33751143) 


[3] Have to do next


[4] conclusion
- 사진 없이 포스팅 하는 길은 험난하다.. 사진 없애는데 몇 시간 투자했지만 실패...
- 다른 건 건드리지도 못 함




<Day 10> 2018.04.03

[1] Today's objectives
- detail view 완성
- writingView에서 upload 버튼 누르기 전에 에러체킹하기!
- 검색 틀 세우기

[2] 개발기록
(1) Writing view elements 재정비
- eligibility -> numOfVacan
- duration -> location
- location -> time
- numOfVacan delete
- contact delete


<Day 11> 2018.04.22

[1] Today's objectives
- detail view 완성
- writingView에서 upload 버튼 누르기 전에 에러체킹하기!
- 검색 틀 세우기

[2] Development Record
- Error Checking for uploading writing view => Complete!
* All blank must be filled in for the upload button to be activated, except 'description'.
  
- Create detail view
* First, implement functions => modify design

- Create Api.swift for the each DB nodes (e.g. post, user, explore feed..)to more flexibly access and fetch data on DB
ref. Lecture 39 (http://zero2launch.io/courses/74464/lectures/2000707)


[3] Note that!!
- Thread error: I got it when I didn't allocate the detailViewController.swift class into the detailview.storyboard and use the class in the override func prepare()
* in this case, why was it classified as Thread error, not just normal error?

[4] Result
- Created the detail view
- Connected the detail view with the title label on the explore table view cell!
- Need more implementation to load data to the detail view (Next time, should reference Lecture 71 from 3:30)



<Day 11> 2018.04.23


eligibility -> Number of Vacancies
duration -> location
location -> Time



<Day 12>

<Day 13>

<Day 14>

<Day 15>

<Day 16> 2018.05.15

1. Study 'How to fetch specific data from Firebase and display on the DetailTableCell'
(1) Reference Lec 38 - How to display comments for ANY post
* How to access from HomeTableViewCell to HomeViewController
[1] Create instance variable of the cell class in the HomeTableViewCell e.g. var homeVC: HomeViewController?

[2] This means, now each homecell now has property of type 'HomeViewController'

[3] So, HomeViewController instance can feed itself as data to the homecell

[4] This can be done by setting the homeVC property of cell to self.

[5] homeVC will be used in homecell to controller the HomeViewController in the homecell. That means now we can use homeVC to perform the segue we want(in the lecture to perform the comment segue: e.g. homeVC?.performSegue(wihtIdentifier: "CommentSegue", sender: nil))

* How to fetch specific comment data from FB with the postId

[1] Let's say that the post instance fetched to the homecell contains the post key on the DB.

[2] Then we can simply extract that property in the post, and then transmit it when 'performing the segue'. 

[3] So, we need to remodel the post class, so that post class has the 'id'property. Be careful, we need to use FB post id as a 'id' not user id who set the post!

[4] So we need to a property to hold the Firebase post keys in the post class.

<DAY17> 2018.05.20
[iOS] 다혜작업 5/20 06:16-09:25 (우왓아까는시간호주시간으로생각해서헷갈렸어요!)
<5/20 다혜 개발 목표>
1.	디테일뷰에 DB 데이터 로드 완성


<Today’s Objectives>
Reference: Lec 38, 39, 71, 72
-	Access DB with postId
-	Display Data on the actual view
-	Rearrange codes by APIs

<What I have done>
1.	Connect ExploreViewController.swift and DetailViewController.swift
2.	Rearrange codes in DetailVeiwCell.

<Parts where modification happened>
1.	ExploreTableViewCell
2.	DetailTableViewCell
3.	ExploreViewController
4.	DetailViewController
5.	Explore.Storyboard
<What I have learn>
1.	Difference between observe(.childAdded, with:{}) & observeSingleEvent (ref. 35-36)
<What to do in the next time>
1.	observeSingleEvent를 사용해서, 피드처럼 매번 새로운 포스팅이 업데이트 되는 것이 아니라, 해당 postId 상에 올려져 있던 데이터들을 어떻게 딱 한 번만! 하나의 cell에만 끌고 올 수 있는 것인지… 공부 공부 .. 공부..!!
2.	Lec 32-36까지의 내용을 두루두루 참고해서 개발 진행했음.
3.	API 활용하는 방식에 대한 공부 필요!!

*머지된 사항이 있습니다. Pull해서 upstream 최신버전으로 업데이트 부탁드려요
*자신의 로컬 버전이 현재 업스트림최신과 같은 버전인지 항상 확인 및 풀 요망 ㅎㅎ
<5/20 9:18pm 개발진행상황>
1.	결론적으로, 아직 디테일뷰에 데이터가 디스플레이 되지는 않음
2.	디테일뷰에 postId에 해당하는 DB 상 데이터에 access하고 해당 postId에 생성된 properties(e.g. title, category, etc..)를 load하는 것까지는 성공!
3.	그러나, 디스플레이 하는 데서 여전히 실패…
<5/20 9:18pm 변동이 있었던 파일들>
1.	ExploreTableViewCell
2.	DetailTableViewCell
3.	ExploreViewController
4.	DetailViewController
5.	Explore.Storyboard
<추가적 코멘트>
1.	observeSingleEvent를 사용해서, 피드처럼 매번 새로운 포스팅이 업데이트 되는 것이 아니라, 해당 postId 상에 올려져 있던 데이터들을 어떻게 딱 한 번만! 하나의 cell에만 끌고 올 수 있는 것인지… 공부 공부 .. 공부..!! 필요해!!! ㅜㅜ
2.	Lec 32-36까지의 내용을 두루두루 참고해서 개발 진행했음.

