## 문제
![20240421_012429](https://github.com/hyeonwoody/globlalMarket/assets/75844701/a42b7d27-9427-4af1-aee4-70250753ee04)

**카테고리 별 표준 옵션** 기능 추가 도중,
**frontend** 단에서 새로 추가 된 필드로 인해 기존 **backend** 객체에 매핑이 안 되는 문제가 발생했습니다.

<br>

**frontend**에서 **카테고리 별 표준 옵션**을 설정하는 기능을 추가 할 때

새로운 인터페이스 `ProductOptionStandard`을 추가하여

기존의 **단독형 옵션** `ProductOptionSimple`과 구분하지만,

**backend**에서는 **표준 옵션**과 **단독형 옵션**을 다르게 구분하는 로직을 구현하지 않아

**frontend**와 **backend**간의 타입 불일치로 매핑이 되지 않는 것이었습니다.

<br>
 


## 해결
![20240421_114207](https://github.com/hyeonwoody/globlalMarket/assets/75844701/3013716a-c37a-4011-9b22-bcba34414070)

**카테고리 별 표준 옵션**을 설정을 할 때만

Jackson `ObjectMapper`로 매핑이 되지 않으므로,

이를 해결하기 위해 `JsonDeserializer`를 구현하여 역직렬화를 해줍니다.

`JsonDeserializer`을 상속 받아 `deserialize`를 오버라이드 해줍니다.


## 관련 커밋
>[ ✨FEAT : Apply standard option information when registering product](https://github.com/hyeonwoody/globalMarket-private/commit/bc8b82bdacc67dc8a7f8d90400ac5a5a593e674f)