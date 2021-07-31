## Issue
구현하고자 하는 기능 단위로 issue를 발행한다.


-----

## Branch

### 브랜치 생성 규칙

기능단위로 브랜치를 생성한다. <br>
브랜치명은 아래와 같은 규칙을 따른다.<br>
<br>


### 브랜치 계층 구조

master > develop > feat/MainPageUI <br>
* feature 브랜치에서 개발 후 develop 브랜치로 Pull Request를 통해 merge 한다.
* 직접 develop 브랜치에 push하지 않는다.

-----------

## Pull Request

- 개별 기능구현이 완성이 되면, `develop`브랜치로 Pull Request를 요청하여 merge요청을 한다. <br>
- Pull Request 를 merge하기 전에는 서로 notify 한다. <br>
- 매 작업 전에는 develop 브랜치를 pull해서 최신 상태를 로컬로 가져오는 과정을 거친다. <br>
