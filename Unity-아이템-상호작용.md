1. 마우스와 객체간의 상호작용 기본코드
-----------------------------------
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