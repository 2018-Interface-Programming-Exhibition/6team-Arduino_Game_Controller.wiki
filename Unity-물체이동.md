1. (사용자 입력 X) 물체 이동시키기
<pre><code> 
void Update(){
float delta = 0.1f;
float newXPosition = transform.position.x - delta;
transform.position.x = new Vector3(newXPosition, y , z);
if (transform.position.x > 1.0)(delta = 0.1f);
else if (transform.position.x < -1.0)(delta = -0.1f);
}
</code></pre>
