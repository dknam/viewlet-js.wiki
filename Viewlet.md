<p align="center" width="100%">
    <img width="60%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-logo3.png"> 
</p>

<br/>
<br/>

# 1. 프로젝트의 구성

ViewletJS는 총 3개의 Mono-Repo로 구성됩니다.

|package|description|
|------|---|
|:open_file_folder: viewlet-application|ViewletJS 구성과 사용을 위한 주요 모듈을 제공하는 패키지|
|:open_file_folder: viewlet-beans|bean을 등록할 수 있는 데코레이터를 제공하는 패키지|
|:open_file_folder: viewlet-ui|Alert, Confirm, Popup frame, Layer와 같은 기본 UIKIT을 제공 하는 패키지|

<br/>
<br/>

### 1.1. :open_file_folder: viewlet-application

application 패키지에는 ViewletJS의 핵심 기능을 담당하는 Core 모듈과 사용자에게 노출 될 주요 인터페이스가 정의 되어 있습니다.

|module|description|
|------|---|
|:page_facing_up: application_context.ts|ViewletJS의 global context입니다. global bean container역할|
|:page_facing_up: viewlet_context.ts|viewlet 단위로 생성. 주로 viewlet 단위의 excutable, service등의 동작을 제어|
|:page_facing_up: application_configurations.ts|ViewletJS의 주요 설정을 위한 helper 모듈|
|:page_facing_up: application.ts|ViewletJS의 entry 포인트이며 사용자에 노출되는 interface를 제공|

<br/>
<br/>

### 1.2. :open_file_folder: viewlet-beans

|module|description|
|------|---|
|:page_facing_up: executable.ts|@executable 데코레이터를 제공하며 executable 모듈을 bean container에 등록|
|:page_facing_up: service.ts|@service 데코레이터를 제공하며 service 모듈을 bean container에 등록|
|:page_facing_up: viewlet.ts|@viewlet 데코레이터를 제공하며 viewlet모듈을 bean container에 등록|
|:page_facing_up: component.ts|@component 데코레이터를 제공하며 component 모듈을 bean container에 등록|

<br/>
<br/>

### 1.2. :open_file_folder: viewlet-ui

ViewletJS는 기본 UI를 제공합니다. 기본 UI는 ReactJS로 개발 되었습니다.


|module|description|
|------|---|
|:open_file_folder: viewlet-ui-component|alert, confirm, button, viewer 같은 기본 UI 컴포넌트|
|:open_file_folder: viewlet-ui-handler|표준 GUI 모듈 제공(IViewletUI)|
|:open_file_folder: viewlet-ui-container|react-redux 기반의 메인 컨테이너 컴포넌트|



