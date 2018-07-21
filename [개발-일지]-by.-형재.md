# 형재의 개발 일지

***

### 특이사항
Key-value coding requires Objective-C. In Swift 4 you have to mark members accessible from Obj-C explicitly:

@objcMembers
class Person: NSObject {

or

class Person: NSObject {
    @objc var name = ""
    var age = 0
}

***


podfile만들기 위해서 프로젝트를 생성한 후 pod init 명령을 내릴때 RuntimeError - [Xcodeproj] Unknown object version. 에러가 뜬다면,
=> Sudo gem install cocoapods --pre 하면 된다.

***

16진수 color를 사용할 수 있게 하는 코드(hex color) : https://crunchybagel.com/working-with-hex-colors-in-swift-3/

TextFieldEffects 라이브러리 사용하는데 있어서
dlopen(TextFieldEffects.framework, 1): no suitable image found. Did find: TextFieldEffects.framework: required code signature missing for 'TextFieldEffects.framework' 에러 나왔을떄 대처법.
-> swift 파일의 @IBDesignable를 지워준다. 그리고 잠시 기본 텍스트필드 클래스로 변경하고 텍스트필드의 사이즈를 캔버스와 알맞게 맞춰준다.

***

참고강좌 : 인프런,유데미 : Firebase 서버를 통한 IOS 앱 HowlTalk 만들기

## 180515(화) <로그인 기능 설정 및 복습>
### 1.회원가입버튼 / 취소버튼
addTarget은 객체를 상황에 따라 필요한 함수로 연결 시킬 수 있다.
즉, action으로 연결되지않고 outlet으로 연결된 객체를 클릭시 함수를 실행할 수 있도록 할 수 있다. 
viewDidLoad()에 써준다.
selector에 들어갈 함수는 @objc를 앞에 써줘야 하는데, 안써주더라도 fix누르면 자동으로 해준다.

`signUp.addTarget(self, action: #selector(signUpEvent), for: .touchUpInside)`

`cancleButton.addTarget(self, action: #selector(cancleEvent), for: .touchUpInside)`

`@objc func signUpEvent(){`
        `Auth.auth().createUser(withEmail: email.text!, password:  password.text!){ (user,err) in`
            `let uid = user?.uid`
            `Database.database().reference().child("users").child(uid!).setValue(["name":self.name.text!])`
        `}`
  `}`
    

`@objc func cancleEvent(){`
        `self.dismiss(animated: true, completion: nil)`
  `}`

### 2. 이미지피커 추가하기
info.plist 에 Privacy - Photo Library Additions Usage Description 항목 추가하기.(권한을 줘야한다)

`class SignUpViewController: UIViewController 이부분을`
`class SignUpViewController: UIViewController, UINavigationControllerDelegate, UIImagePickerControllerDelegate`
이렇게 네비와 픽커 두개 추가해준다.

viewDidLoad에 다음 추가
`imageView.isUserInteractionEnabled = true`
`imageView.addGestureRecognizer(UITapGestureRecognizer(target: self, action: #selector(imagePicker)))`

함수 생성
` @objc func imagePicker(){`
        `let imagePicker = UIImagePickerController()`
        `imagePicker.delegate = self`
        `imagePicker.allowsEditing = true`
        `imagePicker.sourceType = UIImagePickerControllerSourceType.photoLibrary`
        
        `self.present(imagePicker, animated: true, completion: nil)`
    `} //실행시 앨범이 열린다.`
    
    `func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [String : Any]){`
        `imageView.image = info[UIImagePickerControllerOriginalImage] as! UIImage`
        `dismiss(animated: true, completion: nil)`
    `}`

signUpEvent에서 storage에 이미지 넣고 ,프로필이미지까지 db에 저장하기 위해서 수정
`@objc func signUpEvent(){`
        `Auth.auth().createUser(withEmail: email.text!, password:  password.text!){ (user,err) in`
            `let uid = user?.uid`
            `let image = UIImageJPEGRepresentation(self.imageView.image!, 0.1)`
            
            `Storage.storage().reference().child("userImages").child(uid!).putData(image!, metadata: nil, completion: {(data,err) in`
                `let imageUrl = data?.downloadURL()?.absoluteString`
                `Database.database().reference().child("users").child(uid!).setValue(["name":self.name.text!, "profileImageUrl":imageUrl])`
            `})`
        `}`
    `}`

Config.swift를 만들고
자신의 스토리지 추가해주면 끝
static var STORAGE_ROOF_REF = "gs://newbrotalk.appspot.com/"

## 180516(수) <채팅앱 이벤트, 디자인>
### 1.로그인이벤트 / 로그아웃

    func loginEvent(){
        Auth.auth().signIn(withEmail: email.text!, password: password.text!){ (user, err) in
            if(err != nil){
                let alert = UIAlertController(title: "에러", message: err.debugDescription, preferredStyle: UIAlertControllerStyle.alert)
                alert.addAction(UIAlertAction(title: "확인", style: UIAlertActionStyle.default, handler: nil))
                self.present(alert, animated: true, completion: nil)
            }
        }
    }

viewDidload의 loginButton outlet에 addTarget하기
loginButton.addTarget(self, action: #selector(loginEvent), for: .touchUpInside)

그 밑에 리스너 추가하기
Auth.auth().addStateDidChangeListener{(auth, user) in
            if(user != nil){
                let view = self.storyboard?.instantiateViewController(withIdentifier: "MainTabbarController")
                self.present(view!, animated:true, completion: nil)
            }
        }

시작시 강제로그아웃 (viewDidLoad의 super.viewDidLoad() 바로 밑에 위치)
try! Auth.auth().signOut()

signUpViewController도 가입이 완료되면 dismiss되도록 수정(values도 따로 let으로 빼냈음)
let values = ["userName":self.name.text!, "profileImageUrl":imageUrl]
                Database.database().reference().child("users").child(uid!).setValue(values, withCompletionBlock: {(err, ref) in
                    if(err==nil){
                        self.cancleEvent()
                    }
                })


### 2. PeopleView 만들기
CocoaTouch - NSObject subclass로 UserModel 만들기
//NSObject : The root class of most Objective-C class hierarchies 사용법 주의, 맨위 참고
@objcMembers
class UserModel: NSObject {
    
    var profileImageUrl : String?
    var userName : String?
}

PeopleViewController 만들고 스토리보드의 view에 클래스 등록하기

import UIKit
import SnapKit
import Firebase
import FirebaseDatabase
import FirebaseStorage

class PeopleViewController: UIViewController, UITableViewDelegate, UITableViewDataSource {
    
    var array : [UserModel] = []
    var tableview : UITableView!
    //Class 'PeopleViewController' has no initializers 에러는 UITableView 에 ! 붙이면 해결된다.
    //변수이름은 tableview, 함수이름은 tableView로 설정했다.
    
    override func viewDidLoad() {
        super.viewDidLoad()
        //tableview만들기
        tableview = UITableView()
        tableview.delegate = self
        tableview.dataSource = self
        tableview.register(UITableViewCell.self, forCellReuseIdentifier: "Cell")
        view.addSubview(tableview)
        tableview.snp.makeConstraints{ (m) in
            m.top.equalTo(view).offset(20)
            m.bottom.left.right.equalTo(view)
        }
        
        Database.database().reference().child("users").observe(DataEventType.value, with: { (snapshot) in
            self.array.removeAll() //중복되는 데이터 막기위해서 지우고 다시시작
            
            for child in snapshot.children{ //데이터 불러오는 코드
                let fchild = child as! DataSnapshot
                let userModel = UserModel()
                userModel.setValuesForKeys(fchild.value as! [String : Any])
                self.array.append(userModel) //데이터가 쌓인다
            }
            DispatchQueue.main.async {
                self.tableview.reloadData()
            }
            //갱신되게 하는 코드
        })
    }
    
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return array.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableview.dequeueReusableCell(withIdentifier: "Cell", for :indexPath)
        
        let imageview = UIImageView()
        cell.addSubview(imageview)
        imageview.snp.makeConstraints{ (m) in
            m.centerY.equalTo(cell)
            m.left.equalTo(cell)
            m.height.width.equalTo(50)
        }
        URLSession.shared.dataTask(with: URL(string: array[indexPath.row].profileImageUrl!)!) {
            (data, response, err) in
            DispatchQueue.main.async {
                imageview.image = UIImage(data: data!)
                
                imageview.layer.cornerRadius = imageview.frame.size.width/2
                imageview.clipsToBounds = true
                //동그랗게 사진만들기
            }
        }.resume() //일시중단된경우 task를 다시 시작합니다.
        
        let label = UILabel()
        cell.addSubview(label)
        label.snp.makeConstraints{ (m) in
            m.centerY.equalTo(cell)
            m.left.equalTo(imageview.snp.right).offset(30)
        }
        label.text = array[indexPath.row].userName
        
        return cell
    }
    
    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        return 50
    }//테이블당 높이
    
   

    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    }

}



## 180517(목) <채팅방 데이터 베이스 만들기>

## 180518(금) <메세지, 말풍선, 키보드 만들기>

## 180519(토) <대화방 리스트, 메세지 타임스탬프>

다음주 목표 :  CAUStudy 프로젝트에 다시 구현해내기.
그 다음 목표 : 푸쉬메세지, 상태메세지뷰, 메세지 읽음표시, 단체 채팅방 만들기 학습 (앱 업데이트로 구현)

**************계획실패*******************

# 180714 :
챗 스토리보드 추가. constrain 지정.
asset에 이미지 추가( slicing -> 중간 해줘야함 )
아...ctrl 하고 땡겼는데 outlet 안되서 한참 헤맸는데, 
custom class 등록을 안했어서 그렇다.

다른사람을 누르면 -> 채팅방이 생성되고
->채팅방이 생성되면 -> chat에 채팅방이 표시된다...

그전에톡만들던것은
FireBase상에 users, comments 가 따로 저장되는 버그.
한글은 comment가 제대로 안들어가는 버그가 발생했다.

Object-C, swift legacy 코드로 작성되어서
버그가 많은것 같다.
swift native로 내가 스스로 다시 다짜야할것 같다 ㅠㅠ


---
### 7/20
어떻게든 스위프트로 바꿔봤다...어느정도
기초강의 zero2launch에서 모델을 완벽하게 짜놨다고 생각했고,
그것을 최대한 이용하려고 했다.
다음에 꼭 복습할것이다.

그리고...왜 챗스토리보드에서 텍스트필트랑 버튼이 안뜨지?했는데
탭바에 가려서 안뜨던거였다 ㅠㅠ;;
조심하자

### 7/21
겨우 ObjectMapper 라이브러리 설치에 성공했다.
일단은 이걸로 작업하지만,
swift4부터는 따로 이 라이브러리 필요없이
Codable 기능을 이용하면 json코드를 사용할 수 있다고 한다.
(사실 아직도 왜 json코드를 사용하는지는 모름;;)
그래도 시간되면 codable라이브러리를 익혀서 수정하는 시간을 가지고 싶다.
