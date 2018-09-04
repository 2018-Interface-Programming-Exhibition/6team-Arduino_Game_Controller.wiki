## 0. 기본적인 필드 및 이동작용 생성

먼저 실험을 하기위한 필드를 만들어야 했다.

기본적인 테스트를 위해서 개발해야 되는 조건은 다음과 같았다.
### 1. 플레이어를 움직일 수 있어야 한다.
### 2. 플레이어를 따라서 카메라가 움직일 수 있어야 한다.

그리하여 짠 두 개의 코드가 다음과 같다.

아래는 1번 에서 하려 한 플레이어를 움직이기 위한 코드이다.
```java
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Movement : MonoBehaviour {
    float speed = 5.0f;//움직이는 속도.
	// Use this for initialization
	void Start () {
		
	}
	
	// Update is called once per frame
	void Update () {
        if (Input.GetKey(KeyCode.W))//앞으로 움직이기
        {
            transform.Translate(Vector3.forward * speed * Time.deltaTime);
        }
        if (Input.GetKey(KeyCode.S))//옆으로 움직이기
        {
            transform.Translate(Vector3.back * speed * Time.deltaTime);
        }
        if (Input.GetKey(KeyCode.A))//왼쪽으로 움직이기
        {
            transform.Translate(Vector3.left * speed * Time.deltaTime);
        }
        if (Input.GetKey(KeyCode.D))//오른쪽으로 움직이기
        {
            transform.Translate(Vector3.right * speed * Time.deltaTime);
        }
        if (Input.GetKey(KeyCode.LeftArrow))//왼쪽회전
        {
            transform.Rotate(Vector3.down * 5.0f);
        }
        if (Input.GetKey(KeyCode.RightArrow))//오른쪽회전
        {
            transform.Rotate(Vector3.up * 5.0f);
        }
        if (Input.GetKeyDown(KeyCode.R))//에러시 현재 씬 재시작
        {
            Application.LoadLevel(Application.loadedLevel);
        }
    }
}
```

다음은 2번에, 카메라가 플레이어를 따라다니게 하기 위한 코드이다.
```java
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class follow_camera : MonoBehaviour {
    public Transform p;// 어떤 물체를 따라 움직일 것 인가를 정한다.
    public float smooth = 5f; //부드럽게 따라가기 위해서 지정.
    private Transform tr;// 카메라가 무엇을 바라볼 지 지정하기 위함이다.
    // Use this for initialization
    void LateUpdate()//가장 마지막에 업데이트 된다. 맨 마지막에 구성이 다 되고 플레이어를 따라 움직이게 하기 위함.
    {
        float cangle = Mathf.LerpAngle(tr.eulerAngles.y, p.eulerAngles.y, smooth * Time.deltaTime);
        Quaternion rot = Quaternion.Euler(0, cangle, 0);
        tr.position = p.position - (rot * Vector3.forward * 10) + (Vector3.up * 5);
        tr.LookAt(p);
    }

    void Start () {
        tr = GetComponent<Transform>();
	}
	
	// Update is called once per frame
	void Update () {
		
	}
}
```


## 1. 마우스와 객체간의 상호작용 기본코드

마우스 클릭시 발동
```java
void OnMouseDown()
{
         do.something();
}
```
마우스가 오브젝트 위에 올라갔을때 발동
```java
void OnMouseEnter()
{
        do.something();
}
```
마우스가 오브젝트에서 빠져나갔을때 발동
```java
void OnMouseExit()
{
        do.something();
}
```
마우스가 오브젝트 클릭 후 손가락을 떼었을떄 발동
```java
void OnMouseUp()
{
        do.something();
}
```
마우스 클릭하고 있는 상태에서 발동
```java
void OnMouseDrag()
{
        do.something();
}
```

베틀그라운드 처럼 물체를 f키를 눌러서 집을 수 있게 하려면 다음과 같은 순서를 따르면 된다.
1. 사물에 collider 구성체를 넣는다.
2. 적당히 조절한다.
3. 사용자와 collider 가 접촉할때, 그리고 그 collider 박스 위에 마우스가 있을 때, 또, 그 때 input 한 키가 상호작용 키 일때 물체를 집는다.

그러면 다음과 같은 코드를 사용자의 캐릭터를 구성하는 스크립트에 넣는다.
```java
void OnTriggerEnter(Collider other){
if(Input.Mouseposition(other)){
if(Input.GetkeyDown("f")){
do.something();}
}
}
```
여기서, 화면에 뭔가를 올리고 싶다면, 다음과 같은 GUI 텍스트 파일을 만들면된다.

```java 
public class GuiText : MonoBehaviour {
    Text CText;
    Text a; //a 라는 변수에 해당 아이템의 이름을 불러올 것이다.
    void Start(){
        CText = GetComponent<Text>();

    }
 
    void Update(){
         CText.text = a+"을(를) 주으려면 F키를 누르세요.";
        
    }
 
  
}
```
이렇게 짠 이후, 다시, 위에 코드에서 물체의 collider와 충돌했을 경우에 메세지를 출력하려면,
GuiText.a="아이템 이름"
이런식으로 아이템이름을 지정해 주면 된다.

## 2. 인벤토리 작성

인벤토리를 만들기 위해서는 canvas와 panel을 이용해야한다.
이들이 생성되면 게임의 맵 보다 엄청나게 큰 화면으로 나오니 주의하자.

이들의 사이즈를 조절하기 위해서는 2D로 봐야하는데, 숫자 2를 누르면 된다.

인벤토리에 들어가는 이미지는 현재 "절대강좌! 유니티-이재현 저/ 위키북스,2018년" 을 사용하고 있으며, 
추후 변경할 수 도 있다.

먼저 인벤토리 내 아이탬 이동을 위해 짠 두 개의 코드 Drag 와 Drop 을 소개하겠다.

Drag.cs
```Unity
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;

public class Drag : MonoBehaviour, IDragHandler, IBeginDragHandler, IEndDragHandler
{
    private Transform itemTr;
    private Transform inventory;
    private Transform Holdingitem;
    private CanvasGroup canvasGroup;
    private Transform Slot;

    public static GameObject draggingItem = null;

    void Start()
    {
        itemTr = GetComponent<Transform>();
        inventory = GameObject.Find("Inventory").GetComponent<Transform>();
        
        Slot = GameObject.Find("slot").GetComponent<Transform>();

        Holdingitem = transform.parent;
        
        canvasGroup = GetComponent<CanvasGroup>();
    }


    public void OnDrag(PointerEventData eventData)
    {
        //마우스가 아이템을 끌어들이게 변경.
        itemTr.position = Input.mousePosition;
    }


    public void OnBeginDrag(PointerEventData eventData)
    {
        //인벤토리로 부모 갈아타기
        this.transform.SetParent(inventory);
        //아이탬정보 저장
        draggingItem = this.gameObject;
        //다른 이벤트 차단
        canvasGroup.blocksRaycasts = false;
        
       
    }


    public void OnEndDrag(PointerEventData eventData)
    {
        //저장했던 정보 삭제
        draggingItem = null;
        //다른 이벤트 활성화
        canvasGroup.blocksRaycasts = true;

        //슬롯에 놓은게 아니면 원래 제자리로 돌려보냄.
        if ((itemTr.parent == inventory))
        {
            itemTr.SetParent(Holdingitem.transform);
        }
    }
}
```

Drop.cs
```Unity
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.EventSystems;

public class Drop : MonoBehaviour , IDropHandler
{

    public void OnDrop(PointerEventData eventData)
    {
        if (transform.childCount == 0)
        {
            Drag.draggingItem.transform.SetParent(this.transform);
        }
    }
}
```

또한, 게임의 시스템들을 전체적으로 관할하는 게임메니저 오브젝트를 만들고,
그 안에 GMscript 를 만들어서 관리를 한다.

GMscript.cs
```Unity
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GMscript : MonoBehaviour {
    public Texture ItemNear;//아이템 근처에 가면 나타나는 메세지 
    public CanvasGroup invenCG;//인벤 켄버스그룹 구성성분 저장변수
	void Start () {
        InvenOpen(false);   
	}
	
	// Update is called once per frame
	void Update () {
		
	}
    public void InvenOpen(bool open)//인벤 활성/비활성화 함수
    {
        invenCG.alpha = (open) ? 1.0f : 0.0f;
        invenCG.interactable = open;
        invenCG.blocksRaycasts = open;
    }
}
```

