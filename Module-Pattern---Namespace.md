### <Module Pattern>

### Namespace

꽤나 괜찮은 예제

http://blog.javarouka.me/2012/02/javascripts-pattern-2-module-pattern.html

위 글에서 마지막 예제
----------------------
```javascript
var spec = {
    url: '/some/path/data',
    callback: function(data) { ... }, // 콜백 지정
    parser: function jsonParser(data) { ... } // 파서 지정
}; // 모듈화. 생성 인자로 객체를 받는다.

// spec 객체를 바탕으로 객체 생성.
var dataModule = (function(spec) {
    
    // private 영역 시작

    // 데이터 캐시
    var dataCache = {};
    
    // 데이터 캐시 아이디
    var id = 0;
    
    var url = spec.url || '/default/data';
    // ... 기타 사용 변수
    
    var connectServer = function() { ... }
    var sendRequest = function(opt) { ... }
    var parseData = spec.parser || function(data) { ... };
    
    var callback = spec.callback || function() { };    
    var headers = spec.headers || {};

    // private 영역 끝.
    
    
    // 필요한 것만 공개. 접근 제한은 public이 된다
    // 리턴되는 객체의 메서드들은 클로저로서
    // private 영역의 변수에 접근이 가능하다.
    return {
        send: function() {
            connectServer(spec.url, spec.method);
            var data = sendRequest(headers);
            dataCache[id++] = data;
            return parseData(data, callback);
        },
        cache: function(id) { return dataCache[id]; },
        getLastCacheId: function() { return id; }
    } 
    
})(spec); // 익명 함수를 바로 실행

// @Test 코드
// 데이터 요청
var rs = dataModule.send();
console.log(dataModule.getLastCacheId()) // 마지막 요청 아이디
```
-----------------------

바로 실행에 대한 궁금증 
})(spec) 이부분

http://beomy.tistory.com/9

자바스크립트 함수 즉시 실행(Immediately-invoked function expression)
---------------
```javascript
(function () {
    // statements
})()
```
함수 표현(Function expression)은 함수를 정의하고, 변수에 함수를 저장하고 실행하는 과정을 거칩니다. 하지만 즉시 실행 함수는 함수를 정의하고 바로 실행하여 이러한 과정을 거치지 않는 특징이 있습니다. 함수를 정의하자마자 바로 호출하는 것을 즉시 실행 함수라고 이해하면 편할 것 같습니다.

모듈에서 new 사용에대한 궁금증
--------------
[깃 문서](https://github.com/codepink/codepink.github.com/wiki/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EB%AA%A8%EB%93%88,-%EB%AA%A8%EB%93%88-%ED%8F%AC%EB%A7%B7,-%EB%AA%A8%EB%93%88-%EB%A1%9C%EB%8D%94%EC%99%80-%EB%AA%A8%EB%93%88-%EB%B2%88%EB%93%A4%EB%9F%AC%EC%97%90-%EB%8C%80%ED%95%9C-10%EB%B6%84-%EC%9E%85%EB%AC%B8%EC%84%9C)

위의 글을 참고

Namepace
-------------
http://www.nextree.co.kr/p7650/
여기 글 참고

import export
--------------
`export`
```javascript
// lib.js

// Export the function
export function sayHello(){  
  console.log('Hello');
}

// Do not export the function
function somePrivateFunction(){  
  // ...
}
```
`import`
```javascript
import { sayHello } from './lib';

sayHello();  
// => Hello
```

호환성
------------
그래서 우리는 이미 ES6 모듈 포맷을 사용할 수 있지만, 브라우저에서 코드를 실행하기 전에 Babel과 같은 변환기를 사용해 ES5 모듈 포맷(AMD 또는 CommonJS)으로 코드 변환이 필요하다.

ES5의 모듈 패턴
EcmaScript5 및 이전 버전은 모듈을 염두해두고 디자인되지 않았다. 시간이 지나면서 개발자들은 자바스크립트의 모듈화 디자인을 시뮬레이션하기 위해 다양한 패턴을 고안해 냈다.

이러한 패턴이 어떻게 생겼는지 아이디어를 제공하기 위해, 즉시 실행 함수 표현식(IIFE, Immediately Invoked Function Expressions) 과 노출식 모듈(Revealing Module) 2가지를 살펴보려고 한다.

[깃 문서](https://github.com/codepink/codepink.github.com/wiki/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EB%AA%A8%EB%93%88,-%EB%AA%A8%EB%93%88-%ED%8F%AC%EB%A7%B7,-%EB%AA%A8%EB%93%88-%EB%A1%9C%EB%8D%94%EC%99%80-%EB%AA%A8%EB%93%88-%EB%B2%88%EB%93%A4%EB%9F%AC%EC%97%90-%EB%8C%80%ED%95%9C-10%EB%B6%84-%EC%9E%85%EB%AC%B8%EC%84%9C)

에서 원문 확인 가능

Prototype 과 생성자에 대한 글
--------------
https://www.zerocho.com/category/JavaScript/post/573c2acf91575c17008ad2fc

싱글톤 패턴을 위한 글
-------------
https://www.zerocho.com/category/JavaScript/post/57541bef7dfff917002c4e86

패턴별 공부
------------
세 번째는 생성자 패턴입니다. 이것도 이미 배웠죠? 상속을 배울 때 다뤘습니다! 대부분의 객체는 이 패턴으로 만들게 됩니다. 특히 상속이 필요할 때는 제일 많이 쓰이죠. 모듈 패턴과 생성자 패턴을 조합해서 코드를 보기 좋게 만들 수 있습니다.

패턴을 크게 정리한 다음

어떤 패턴이 좋을지 왜 그렇게 썼는지 말해줘야 할듯

네가지 패턴들에 대한 글
------------
https://kkd927.github.io/general/web/javascript/2017/04/12/4-JavaScript-Design-Patterns-You-Should-Know.html

생성자 강제 패턴
------------
https://joshuajangblog.wordpress.com/tag/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%ED%8C%A8%ED%84%B4/

패턴들에 대해 써놓은 글
-----------
http://frontend.diffthink.kr/2016/06/blog-post.html