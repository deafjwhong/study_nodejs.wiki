# NPM 소개
* NPM = Node Package Manager
* Node.JS 은 다양한 모듈을 제공해줌.
  * Node.JS 에서 제공하는 모듈 : HTTP, OS 등등
  * Javascript 에서 제공하는 모듈 ( Date, String, Array, Math 등등 )
* NPM 은 앱스토어 / 구글스토어 처럼 다양한 모듈을 제공해준다.

# 모듈 설치하기.
* Global 타입으로 설치하기
  * `npm install -g (packageName)`
  * 주로 프로젝트에만 국한된 패키지가 아닌, 어느 프로젝트에 필요한 보조성향이 짙은 패키지를 설치할 때 Global 타입으로 설치함.
  * 해당타입으로 설치하는 패키지 예
    * 소스용량을 줄어주는 패키지, 빌드 시켜주는 패키지 등등
* Local 타입으로 설치하기
  * `npm install (packageName)`
  * 프로젝트 내에서만 사용할 경우에 사용.
  * `--save` 옵션을 추가해주면 해당 프로젝트의 패키지 리스트에 추가 되어져서 관리하기가 용이함.

# 모듈 관리하기.
* `npm init` 으로 `package.json` 생성하여 관리.
* 설치할 때, 프로젝트에 포함시키고 싶다면 `--save`옵션을 넣어주면 리스트에 추가됨.
  * 향후에 `npm install`을 통해서 `package.json`에 들어가있는 패키지들을 자동으로 설치할 수가 있음.

# 모듈 사용하기.
```javascript
var _ = require('underscore');
//require('패키지명') 으로 모듈을 가져와서 변수 _ 에 담아줌으로써 underscore 기능을 사용할 수 있음.

var arr = [1,2,3,4,5];

console.log(_.first(arr));    // underscore 기능 사용예제.
```