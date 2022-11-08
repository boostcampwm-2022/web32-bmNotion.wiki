이번 프로젝트는 release 기반 소프트웨어로 개발하므로 **GitFlow 전략**을 선택하였음.

![image](https://user-images.githubusercontent.com/73741112/200482331-6832dd53-2189-40b5-8ae9-f59ad849da20.png)
> [원본 게시물](http://nvie.com/posts/a-succesful-git-branching-model)

# 우리만의 브랜치 전략

## How it works
### 개발 및 주요 지점
**feature > develop > release > hotfix > main**

* 위 순서들은 왼쪽으로 갈수록 포괄적인 가지이며 main branch를 병합할 경우 왼쪽에 있는 모든 branch들에 있는 커밋들도 병합하도록 구성하였음.
* 단일 main branch 대신 두 개의 branch(main, develop)을 사용하여 프로젝트 기록을 기록함.
* main branch는 공식 release histor를 저장하고 develop branc는 기능에 대한 통합 브랜치 역할을 함.

### 메인 브랜치
![image](https://user-images.githubusercontent.com/73741112/200482242-102f7481-9fba-433f-bb41-373cc8492072.png)

메인 브랜치는 main branch와 develop branch 두 종류이다.

main branch는 배포 가능한 상태만을 관리하는 브랜치. 버전 태그(v1.0)

develop branch는 다음 버전을 개발하는 브랜치. -> 통합 브랜치의 역할: 평소에 이 브랜치를 기반으로 개발을 진행함.

***

### feature branch
![image](https://user-images.githubusercontent.com/73741112/200485152-4bda1564-9b53-454a-88e4-bcf027454320.png)

⇥ 생성되는 지점: develop

⇥ 병합되는 지점: develop

⇥ 이름설정: feature/{_**이슈번호**_}

⇥ 새로운 기능을 추가할 때 주로 사용하는 branch

***

### release branch
![image](https://user-images.githubusercontent.com/73741112/200485172-9f6b3fd7-e1ef-416f-93a1-627fae28b753.png)


⇥ 생성되는 지점: develop

⇥ 병합되는 지점: develop | main 

⇥ 이름설정: release/{버전} 

⇥ 새로운 제품을 배포하고자 할 때 사용하는 branch

***

### hotfix branch
![image](https://user-images.githubusercontent.com/73741112/200485195-eedf7cfb-6e58-42b7-80b3-0be4992518db.png)


⇥ 생성되는 지점: main

⇥ 병합되는 지점: develop | main 

⇥ 이름설정: hotfix/{이슈번호}

⇥ 제품에서 버그가 발생했을 경우에는 처리를 위해 이 가지로 해당 정보들을 모아준다. 버그에 대한 수정이 완료된 후에는 develop, main에 곧장 반영해주며 tag를 통해 관련 정보를 기록해주는 branch

***

## 요약
```
main - 라이브 서버에 제품으로 출시되는 브랜치.
develop - 다음 출시 버전을 대비하여 개발하는 브랜치.
feature/{이슈번호} - 추가 기능 개발 브랜치.
release/{버전} - 다음 버전 출시를 준비하는 브랜치. develop 브랜치를 release 브랜치로 옮긴 후 테스트를 진행 후, main 브랜치로 병합
hotfix/{이슈번호} - main 브랜치에서 발행한 버그를 수정하는 브랜치.
```

***

[사진 원본 게시물](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
