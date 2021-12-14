# **자동 병합 불가**
우테코 미션 방법은, 본 레포지토리를 `fork`하여 내용을 구현하고,`PR` 을 보내는 방식이다. 

이번 미션을 하며 이미 fork 를 한 뒤 본 레포지토리에 변경 사항이 생겼고, 그 상황에 대해 이해한 바를 정리했다. 


## **PR(Pull Request)**
공통된 틀을 가지고, 변경 내용을 작업자들이 확인 후, 모두 동의하면 그 내용을 공통 내용에 포함시키는 작업이다. 


---

## 병합 충돌 예시와 해결 방법

> ### **본 레포지토리 만들기**


<img width="350" alt="스크린샷 2021-12-14 오후 2 09 47" src="https://user-images.githubusercontent.com/26570275/145936915-ca690cb3-9035-4086-b410-7a9edf0039d8.png">


> ### **본 레포 포크해서 작업 하기**
<img width="350" alt="스크린샷 2021-12-14 오후 2 11 31" src="https://user-images.githubusercontent.com/26570275/145937045-65736eb9-8e82-4b10-b70f-2f2a8dbf0a60.png">


> ### **본 레포의 변경 사항 발생**

<img width="350" alt="스크린샷 2021-12-14 오후 2 13 12" src="https://user-images.githubusercontent.com/26570275/145937182-781fd644-dbb2-4e08-b547-8406a8bce9e5.png">


> ### **포크된 레포에서 구현 완료 후 PR 요청**
<img width="350" alt="스크린샷 2021-12-14 오후 2 14 42" src="https://user-images.githubusercontent.com/26570275/145937316-1285f22d-1d7a-45ba-b8ea-1b7dca157c75.png">

> ### **본 레포에 있는 내용이 포크된 레포에 없어서 충돌 발생(어떤 내용을 따라갈지 선택해야함)**
 

<img width="350" alt="스크린샷 2021-12-14 오후 2 18 24" src="https://user-images.githubusercontent.com/26570275/145937681-d1476c68-ed85-4416-ae4d-3ceeba2fc70b.png">


> ### **에러 남**
 <img width="350" alt="스크린샷 2021-12-14 오후 2 18 37" src="https://user-images.githubusercontent.com/26570275/145937697-2326c3cb-3962-414a-a124-587af35ef7eb.png">


## **충돌 해결 방법**
이럴 때는 본 레포지토리에서 변경 사항을 받아오면 된다. 

> ### upstream이란? Fork의 대상이었던 원래의 저장소를 뜻한다. 
아래 내용을 따라가자 
```
- git remote add upstream (레포지토리 주소)
- git remote -v (현재 연결된 레포 확인)
  = 여기에서 origin 은 현재 내 레포 위치이고, upstream 으로 pull 받을 주소가 등록 되어야 한다.
- git pull upstream [브랜치명]
- 충돌 나는 부분이 있으면 병합 후 머지
- git push origin [PR 보낼 나의 브랜치명] 

```

> ### **설명**

`remote 는 원격 저장소`를 뜻하는데, 내 컴퓨터에 있는 로컬 저장소와 연결하여 값을 주고 받는 다리라고 생각하자.

맨 처음 `origin은 본 레포(upstream) 을 fork(복사)했기 때문에 1차적으로 내용`을 가져오지만, 

그 이후 `upstream 에서 추가된 내용은 가져오지 않는다.`


여기서 `로컬에 upstream 을 등록`하게 되면, `fork 이후 추가된 내용을 가져올 수 있다.`

---

### **그림을 통한 설명**


<img width="718" alt="스크린샷 2021-12-14 오후 2 21 51" src="https://user-images.githubusercontent.com/26570275/145938025-d99de165-1fa9-465b-91fe-a850b7135014.png">

## **느낀점**
```
과거 프로젝트를 할 때 PR 로 해보는 연습을 했었다. 

그 덕분에 git 에 대한 흐름을 미리 이해하고 있었는데,

이번에 PR 충돌에 대한 원인과 해결방법을 다시한번 살펴보게 되며

협업을 할 때 구현 내용을 효과적으로 병합하기 위한 다양한 방법들을 git 이 지원하는구나 느꼈다.

git에 내용은 방대해서 계속해서 알아가야할 것 같다. 
```

## **참고**

- [Pull request에서 발생하는 충돌 해결하기](https://planbs.tistory.com/entry/Git-Pull-request%EC%97%90%EC%84%9C-%EB%B0%9C%EC%83%9D%ED%95%98%EB%8A%94-%EC%B6%A9%EB%8F%8C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0)
- [How To Set Upstream Branch on Git](https://devconnected.com/how-to-set-upstream-branch-on-git/)
