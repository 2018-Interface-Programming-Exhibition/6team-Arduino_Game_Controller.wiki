ray
---
시작점부터 지정한 방향으로 향하는 무한대의 선

필요한 변수 : 방향, 시작점

raycast
-------
physics의 메소드로 ray가 충돌체와 충돌하면 True를 아니면 False를 반환한다.

필요한 변수 : 시작점, 방향, 충돌체(RaycastHit), 최대거리, 무시할 충돌체, queryTriggerInteraction
(위의 변수를 모두 필요로 하지는 않음)

DrawRay
-------
Debug의 메소드로 지정한 시작점과 벡터만큼 선을 이어 보여준다

필요한 변수 : 시작점, 벡터, 선의 색, 보여지는 시간, depthTest

duration : How long the line will be visible for (in seconds).
depthTest : Should the line be obscured by other objects closer to the camera?

LineRenderer
------------
lineRenderer은 선을 그리는데 쓰인다.

작성한 코드
----------

```using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RayEmitter : MonoBehaviour {

    Transform goTransform;
    LineRenderer lineRenderer;
    Ray ray;
    RaycastHit hit; //충돌체
    Vector3 inDirection;
    int nReflections = 100;//단계별로 변경 수가 작을수록 어렵다
    int nPoints;

	void Start () {
        goTransform = GetComponent<Transform>();
        Debug.Log(goTransform.position);
        lineRenderer = GetComponent<LineRenderer>();
	}
	

	void Update () {
        //nReflections = Mathf.Clamp(nReflections, 1, nReflections);
        ray = new Ray(goTransform.position, goTransform.forward);
        Debug.DrawRay(goTransform.position, goTransform.forward * 100, Color.yellow);//예비선
        nPoints = 2;
        //lineRenderer.SetVertexCount(nPoints);
        lineRenderer.SetPosition(0, goTransform.position);

        for (int i = 0; i <= nReflections; i++)
        {
            if (i == 0)
            {
                if (Physics.Raycast(ray.origin, ray.direction, out hit, 100))
                {
                    inDirection = Vector3.Reflect(ray.direction, hit.normal);
                    ray = new Ray(hit.point, inDirection);
                    Debug.DrawRay(hit.point, inDirection * 100, Color.yellow);//예비선
                    Debug.Log("Object name: " + hit.transform.name);
                    if (hit.transform.name == "Lock")
                    {
                        Debug.Log("Start animation");
                    }
                    if (nReflections == 1)
                    {
                        lineRenderer.SetVertexCount(++nPoints);//선 굵기 관련
                    }
                    lineRenderer.SetPosition(i + 1, hit.point);
                }
               else
                {
                    lineRenderer.SetPosition(i + 1, transform.forward * 5000);
                }
            }

            else
            {
                if (Physics.Raycast(ray.origin, ray.direction, out hit, 100))//충돌 했다면
                {
                    inDirection = Vector3.Reflect(inDirection, hit.normal);
                    ray = new Ray(hit.point, inDirection);
                    Debug.DrawRay(hit.point, inDirection * 100, Color.yellow);//예비선
                    Debug.Log("Object name: " + hit.transform.name);
                    if (hit.transform.name == "Lock")
                    {
                        Debug.Log("Start animation");
                    }
                    lineRenderer.SetVertexCount(++nPoints);
                    lineRenderer.SetPosition(i + 1, hit.point);
                }
               /* else
                {
                    lineRenderer.SetPosition(i + 1, transform.forward * 5000);
                }*/
            }
        }
	}
}```