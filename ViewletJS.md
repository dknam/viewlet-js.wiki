<p align="center" width="100%">
    <img width="60%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-logo3.png"> 
</p>

<br/>
<br/>

# 1. Overview

#### Concept

<ins>`vscode`의 viewlet, slit view등과 같은 Layout System에 영감을 받아 이 프로젝트는 시작 되었습니다.</ins>

<b>[viewlet]</b>

>(computing) In certain content management systems, a region of a page where customizable content can be rendered.<br/><br/>
>(컴퓨팅) 특정 콘텐츠 관리 시스템에서 사용자 지정 가능한 콘텐츠를 렌더링할 수 있는 페이지 영역

vscode를 포함한 대부분의 IDE에서 제공하는 code editor layout 시스템을 web page layout에 적용해보려고 합니다. 

IDE의 code editor는 각 파일의 확장자를 기반으로 서로 다르게 정의된 여러 기능들을 통합하여 관리하고 있습니다. 

ViewletJS는 다양한 방법(ReactJS, VueJS, html등)으로 개발된 웹 페이지를 통합하여 관리(배치, 랜더링등) 할 수 있는 개발 환경을 제공하려 합니다.

<p align="" width="100%">
    <img width="35%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-concept.png"> 
</p>

<br/><br/>

#### Goal

ViewletJS는 vscode 내부적으로 적용된 여러 패턴과 기법들을 학습하여 실제 프로젝트에 적용해 보는 것을 목표로 합니다.

물론, 추후 학습 수준을 넘어 production 레벨로 발전시켜 나갈 예정입니다. 

그 시작의 첫 번째 목표는 아래와 같습니다.

1. vscode가 제공하는 기본적인 code editor layout management system을 web page layout management system으로 확장해 봅니다.

2. typescript decorator를 활용한 dependency injection 패턴을 구현해 봅니다.

3. Observer 패턴을 활용해 인접한 계층 간의 communication을 위한 push service를 구현해 봅니다.(disposable, observable)

<br/>
<br/>

#### Next Step

위 목표가 달성 되면 웹페이지를 배치, 랜더링 할 수 있는 기본적인 환경이 구성 됩니다.

그 이후는 아래와 같은 단계로 진행해 갈 예정입니다.

1. ViewletService의 고도화 - atomic design pattern 기반의 MetadataViewlet 개발
2. MonoRepo 환경 구성 - viewlet-workbench / viewlet-js / viewlet-platform / viewlet-apps 레파지토리 구성
3. 통합 개발 환경 구축 - 통합 빌더(rollup, webpack), vscode-extension
4. TDD 적용 - [selenuim](https://www.selenium.dev), [Testing Library](https://testing-library.com/), [chai](https://www.chaijs.com)를 활용한 테스트 프레임워크 개발해 보기

<br/>
<br/>

## 1.1. 용어 정의

### ViewletJS

다양한 형태의 유저 인터페이스를 구성하기 위한 Javascript Framework


### ViewletContainer

ViewletJS에서 제공하는 Main Container이다. 화면에 랜더링 될 영역을 표시합니다(viewport)

ViewletJS는 ViewletContaienr를 통해 Alert, Confirm, Layer등과 같은 기본 UI 기능을 제공합니다.

ViewletContainer는 React와 React-Redux로 개발 됩니다.


### Viewlet

독립성을 가진 유저 인터페이스의 최소 단위입니다.

각 viewlet은 다양한 형태의 라이브러리를 이용하여 개발 가능하며, ViewletContainer에 의해 화면에 배치됩니다.

### Viewer

ViewletContainer와 Viewlet을 연결하는 물리적인 인터페이스 역할을 합니다.

ViewletContainer는 Viewer를 통해 각 Viewlet을 배치하고, Viewlet은 Viewer를 통해서 랜더링 됩니다.

Viewer는 React로 개발된 Component입니다.

### ApplicationContext

ViewletJS의 global context이며, application 단위의 bean container 역할을 합니다.

### ViewletContext

Viewlet 단위의 context이며 주로 Viewlet 단위의 bean container 역할을 합니다.

ApplicationContext를 통해 생성 됩니다.

<br/>
<br/>

## 1.2. 기능 명세

### 1.2.1 ViewletJS는 여러 Viewlet을 자유롭게 배치할 수 있습니다.

ViewletJS는 SingleView, SplitView, EmbededView, PopupView등을 지원 합니다.

<p align="" width="100%">
    <img width="80%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-viewconcept.png"> 
</p>


<br/>
<br/>

### 1.2.2 ViewletJS는 기본 UI 기능을 제공 합니다.

ViewletJS는 기본 UI 기능을 포함하고 있습니다. 

ViewletJS의 UI 모듈은 ReactJS로 개발되었으며 각 Viewlet은 Viewlet-UI-Handler 모듈을 통해 기본적인 UI 기능을 사용 할수 있습니다.

<p align="" width="100%">
    <img width="80%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-ui-handler.png"> 
</p>


<br/>
<br/>

### 1.2.3 Viewlet은 독립적인 랜더링 파이프를 가질수 있습니다.

Viewlet은 IViewletAdoptor 인터페이스를 통해 다양한 형태로 구성할 수 있습니다.

ReactJS, VueJS, HTML등을 사용해 다양한 방법으로 유저 인터페이스를 개발할 수 있습니다.

<p align="" width="50%">
    <img width="30%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/viewletjs-iviewletadoptor.png"> 
</p>


<br/>
<br/>



# 2. ViewletJS 설계

ViewletJS을 처음부터 개발해 나가면서 프레임워크의 설계 방법, 의존성 주입을 위한 여러 도구, 각 Layer 간의 커뮤니케이션 방법등 다양한 개발 패턴에 대해 학습해 봅니다.

## 2.1. 인터페이스 정의

### 2.1.1. 경계 정의

프로그램(로직)을 구현하는 것은 내부와 외부의 경계를 지속적으로 설정해 가는 과정입니다.

구매 금액에 따른 배송비를 책정하는 아주 간단한 함수를 하나 예를 들어 보겠습니다.

```ts
function calcDeliveryFee(totoal_price: number, distance: number) {
    if (totoal_price> 30000) {
        return 0;
    } else {
        return distance * 1000;
    }
}
```

위 함수는 구매한 금액이 30,000원 이상이면 배송비는 무료이고, 그 이하면 1km당 1,000원의 배송비를 책정하는 정책을 구현했습니다.

무료 배송 가능 구매 금액, km당 배송비는 `calcDeliveryFee` 함수 내부에 정의되어 있고. 전체 구매 금액과 배송 거리는 함수 외부에 정의 되어있습니다.

이는 곧 `calcDeliveryFee` 함수 역할과 책임은 아래와 같음을 나타냅니다.

- 책임: 무료 배송 가능 금액과 거리당 배송비 책정
- 역할: 총 구매 금액과 배송 거리에 따른 배송비 산출

또 자연스럽게 각 개별 구매 내역을 통한 전체 구매 금액 산정, 배송 거리 산정 기준 등에 대한 책임은 `calcDeliveryFee` 함수를 사용하는 곳에 있음을 말하고 있습니다.

<br/>
<br/>

그런데, 무료 배송 가능 구매 금액 20,000원으로 변경되면 어떻게 될까요?

우리는 `calcDeliveryFee` 함수를 아래와 같이 변경할 수 있습니다.

```ts
function calcDeliveryFee(totoal_price: number, distance: number, delivery_fee_per_distance: number) {
    if (totoal_price> 30000) {
        return 0;
    } else {
        return distance * delivery_fee_per_distance;
    }
}
```

이제 더이상 거리당 배송비를 책정하는 것은 `calcDeliveryFee`의 책임이 아닙니다.

<ins>우리는 이렇게 `calcDeliveryFee` 함수의 경계(`arguments`)를 변경함으로써 해당 함수의 역할과 책임에 대해 새롭게 정의 하였습니다.</ins>

<br/>
<br/>

프로그래밍이란, 내가 할 수 있는 것과 하지 못하는 것에 대한 경계를 명확하게 구분해가는 과정입니다.

다양한 플랫폼에서 잘 동작하게 개발된 라이브러리이든, 

협력, 역할, 책임론에 입각하여 정교하게 설계된 객체지향 적인 어플리케이션 아키텍처이든,

모두 마찬 가지입니다.

아무리 유연하게 설계된 어플리케이션 아키텍처라도 플랫폼의 물리적인 한계를 넘어 설수 없으며, 

아무리 정교하게 작성된 알고리즘도 예측할수 없는 상수에 대한 처리는 할 수 없습니다. 

외부 환경에 의존적인 코드를 내부에서 외부로 옮겨가며 그 경계를 새롭게 정의해 가는 것이 오랜 생명력을 가지는 프로그램을 만드는 방법입니다.

<br/>
<br/>

### 2.1.2. 경계 표현(external interface)

모든 프로그램은 경계를 갖습니다. 그 프로그램이 크건 작건, 복잡하건 단순하건 모두 동일합니다.

그 경계는 함수의 arguments, 라이브러리의 API, 어플리케이션의 configuration.xml등과 같이 각 프로그램의 목적에 따라 다양한 형태로 표현됩니다.

사용자는 제공자가 정의한 경계의 표현에 따라 각각의 역할과 책임에 대해 인지 할수 있습니다.

<br/>
<br/>

아주 간단한 예를 보겠습니다.

```ts
function bootstrap() {
    const app = new viewletjs.application("#container")
    app.load();  //ViewletContainer 로드
}
bootstrap();
```

위 코드는 우리가 만들 ViewletJS 프레임워크의 pseudocode입니다.

보통 우리는 위 코드를 보면 아래와 같은 예상을 합니다.
1. 실행 중인 document에는 `container`라는 id를 가진 HTMLElement가 존재 할 것이다.
2. ViewletJS는 `#container`라는 요소를 찾아서 내부에 정의된 로직에 랜더링 할 것이다.


일반적인 상황에서 위 코드는 우리의 예상대로 잘 동작할 것입니다.

<br/>
<br/>

그리고 위 코드는 자연스럽게 ViewletJS의 역할과 책임에 대한 정의를 하고 있습니다.

<p align="center" width="100%">
    <img width="80%" src="https://github.com/dknam/viewlet-js/raw/main/docs/images/module_internal.png"> 
</p>


#### 1. viewletjs.application 클래스의 생성자
```ts
new viewletjs.application("#container")
```
첫번째 코드에서 viewletjs.application 클래스의 생성자 파라미터로 `#cotainer` 라는 DOM의 id를 전달 함으로써 ViewletContainer가 랜더링될 위치에 대한 결정권은 외부에 있음을 나타냅니다.

#### 2. viewletjs.application 인스턴스의 load() 메소드
```ts
app.load()
```
두번째 코드는 `#container` 하위 노드에 ViewletJS를 로딩하는 것에 대한 책임은 ViewletJS 내부에 있음을 의미합니다. 그것이 어떠한 방법이던지 사용자는 관심을 두지 않습니다. 오로지 ViewletJS의 내부에서 모든 것을 결정합니다.

<br/>
<br/>


좀더 나가서 필요한 주요 로직을 간단하게 구현해 봅시다.

[application.tsx]
```ts
import { ViewletContainer } from "./ViewletContainer";

export class Application {
	constructor(public _container: string) {}

	load() {
		ReactDOM.render(
            document.querySelector(`#${this._container}`), 
            <ViewletContainer />);
	}
}

```

[viewlet_container.tsx]
```ts
import React from "react";

export class ViewletContainer extends React.Component {

    render() {
        return <div>ViewletContainer</div>
    }
}
```

우리의 모듈은 의도한 대로 잘 동작하고 있습니다.

ViewletJ는 내부적으로 ReactJS를 이용해 ViewletContainer 컴포넌트를 개발하기로 하였고, 사용자가 원하는 위치에 정확하게 랜더링 되어 동작하고 있습니다.

<br/>
<br/>

### 2.1.3. 경계 변경


:worried:그런데..

앞으로 모바일(React-Native)에서도 ViewletJS를 이용해서 개발해야 하는 상황이 발생 했습니다.

과연 지금 코드로 모바일에서도 잘 동작 할까요?


지금까지 우리는 웹 환경에 대한 고려만 하고 개발 했습니다.

하지만 이제는 모바일 환경에 대한 고려도 해야만 합니다.

지금의 ViewletJS 코드 내부에는 특정 환경에 종속적인 코드가 있습니다. 

바로 `docuemnt`, `ReactDOM`과 같은 코드 입니다.

해당 코드는 웹 환경에서만 동작합니다.

<ins>이는 더이상 해당 코드를 ViewletJS가 책임질 수 없게 되었음을 의미합니다.</ins>

<ins>ViewletJS는 모바일에서도 동작 해야 한다는 새로운 요구사항이 추가 되었으므로 그에 따른 역할과 책임에 대한 정의도 달라져야 합니다.</ins>

<br/>
<br/>

```typescript
function bootstrap() {
    const app = new viewletjs.application({
    })
    app.load();  //ViewletContainer 로드
}
bootstrap();
```


# 2. 모듈의 구성

ViewletJS는 총 3개의 Mono-Repo로 구성됩니다.

|package|description|
|------|---|
|:open_file_folder: viewlet-application|ViewletJS 구성과 사용을 위한 주요 모듈을 제공하는 패키지|
|:open_file_folder: viewlet-beans|bean을 등록할 수 있는 데코레이터를 제공하는 패키지|
|:open_file_folder: viewlet-ui|Alert, Confirm, Popup frame, Layer와 같은 기본 UIKIT을 제공 하는 패키지|

<br/>
<br/>

## 2.1. :open_file_folder: viewlet-application

application 패키지에는 ViewletJS의 핵심 기능을 담당하는 Core 모듈과 사용자에게 노출 될 주요 인터페이스가 정의 되어 있습니다.

|module|description|
|------|---|
|:page_facing_up: application_context.ts|ViewletJS의 global context입니다. global bean container역할|
|:page_facing_up: viewlet_context.ts|viewlet 단위로 생성. 주로 viewlet 단위의 excutable, service등의 동작을 제어|
|:page_facing_up: application_configurations.ts|ViewletJS의 주요 설정을 위한 helper 모듈|
|:page_facing_up: application.ts|ViewletJS의 entry 포인트이며 사용자에 노출되는 interface를 제공|

<br/>
<br/>

## 2.2. :open_file_folder: viewlet-beans

|module|description|
|------|---|
|:page_facing_up: executable.ts|@executable 데코레이터를 제공하며 executable 모듈을 bean container에 등록|
|:page_facing_up: service.ts|@service 데코레이터를 제공하며 service 모듈을 bean container에 등록|
|:page_facing_up: viewlet.ts|@viewlet 데코레이터를 제공하며 viewlet모듈을 bean container에 등록|
|:page_facing_up: component.ts|@component 데코레이터를 제공하며 component 모듈을 bean container에 등록|

<br/>
<br/>

## 2.2. :open_file_folder: viewlet-ui

ViewletJS는 기본 UI를 제공합니다. 기본 UI는 ReactJS로 개발 되었습니다.


|module|description|
|------|---|
|:open_file_folder: viewlet-ui-component|alert, confirm, button, viewer 같은 기본 UI 컴포넌트|
|:open_file_folder: viewlet-ui-handler|표준 GUI 모듈 제공(IViewletUI)|
|:open_file_folder: viewlet-ui-container|react-redux 기반의 메인 컨테이너 컴포넌트|

<br/>
<br/>


