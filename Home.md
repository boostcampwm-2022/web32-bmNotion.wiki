## 팀 _BM Notion_

### Never Break Mind

중요한 건 _"꺾이지 않는 마음"_

|J064|J175|J178|J190|
|---|---|---|---|
|<img src="https://user-images.githubusercontent.com/89392012/206983783-e562b0fb-2a90-4ef0-b7bc-adfacd0c6450.png" width="90" >|<img src='https://user-images.githubusercontent.com/36416495/206983287-49a706c9-d016-4fa2-b5b5-9219f9f53995.png' width="90" height="120">|<img src='https://user-images.githubusercontent.com/73741112/201021968-869346ed-9bc5-424c-a823-c4352379f643.jpeg' width="90" height="120">|<img src="https://user-images.githubusercontent.com/82529771/201257534-e18423d3-30f6-4605-b7a0-8b8b104b7fd3.png" width="90" height="120">|
|[@김현호](https://github.com/hhnn0)|[@장현준](https://github.com/jhj9109)|[@전인성](https://github.com/jis8140)|[@정현우](https://github.com/ingyobot)|

[📜Team ground rule](https://github.com/boostcampwm-2022/web32-bmNotion/wiki/%F0%9F%93%9CTeam-ground-rule)


## 프로젝트 소개


<p align="center">
  <img src="https://user-images.githubusercontent.com/89392012/206983590-4d2142da-35fb-4cd6-8cc8-55d39bf0ba3b.png" alt="logo" width="350" height="350" />
</p> 

### 💻 프로젝트 개요

팀 단위의 워크 스페이스 관리 및 실시간 문서 작업을 제공하는 웹 서비스입니다.

### 🎓 기획 의도 및 프로젝트 목표

저희 이번 프로젝트의 목표는 서비스 제공의 목적을 두기 보다는 하나의 주제에 대한 학습에 초점을 맞췄습니다. 주제에 관련해서는 많은 토론을 통해 구현해볼 요소가 많고, 확장성이 큰 에디터를 주제로 선정하였고, 다양한 협업 에디터 서비스 중 노션을 벤치마킹하기로 결정하였습니다. 노션을 선택한 이유로는 노션이 큰 성장세를 보이는만큼, 노션의 동작방식을 분석하고 구현하는 과정에서 질 높은 학습이 일어날 것이라고 생각했습니다.

### 💁🏻 Wiki

* :clipboard: [Tech Spec](https://github.com/boostcampwm-2022/web32-bmNotion/wiki/Tech-Spec)
* :memo: [Backlog & Loadmap](https://docs.google.com/spreadsheets/d/1mNCnT3gwvBx2rRCcqKtVunsq4QcMKSDxoTbR87z7YYE/edit?usp=sharing)
* :books: [Story Board](https://www.figma.com/file/ArXJTWAcg7QkQBcpoLjotw/bmNotion?node-id=65%3A1227)

## 기술 스택
![NodeJS](https://img.shields.io/badge/Node.js-v16.14.2-339933?logo=node.js&style=plastic)
![typescript](https://img.shields.io/badge/typescript-v4.8.4-007acc?logo=typescript&style=plastic)
![javascript](https://img.shields.io/badge/javascript-ES2020-yellow?logo=javascript&style=plastic)
![react](https://img.shields.io/badge/react-v17.0.1-61dafb?logo=React&style=plastic)
![express](https://img.shields.io/badge/express-v4.17.1-eee?logo=Express&style=plastic)
![webpack](https://img.shields.io/badge/webpack-v5.6.0-8dd6f9?logo=Webpack&style=plastic)
![jotai]()
![styled components]()
![mongoDB]()
![Ncloud]()
![NGINX]()
![pm2]()

## 기능
### 🎛️ 마크다운 기반 에디터

> 페이지의 내용을 블록 단위로 관리할 수 있습니다.
> 
- 블록의 타입을 설정하여 텍스트의 스타일을 설정하거나 특수한 블록을 추가할 수 있습니다.
- 마크다운 문법을 사용하여 블록의 스타일을 변경할 수 있습니다.
- 드래그 앤 드롭을 통해 페이지의 내용을 변경할 수 있습니다.

### ⚙️ 워크스페이스 관리

> 팀원을 초대하여 워크스페이스 단위로 문서들을 공유할 수 있습니다.
> 
- 워크스페이스에 팀원을 초대할 수 있습니다.
- 팀원에게 권한을 설정할 수 있습니다.

### ⛓️ 실시간 공동 편집

> 작성한 문서의 수정 내용이 함께 보고 있는 팀원의 내용에 반영됩니다.
