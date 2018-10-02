## 10장 null 대신 Optional

* 자바 8에서는 값이 있거나 없음을 표현할 수 있는 클래스 java.util.Optional<T>를 제공
* 팩토리 메서드 Optional.empty, Optional.of, Optional.ofNullable 등을 이용해서 Optional 객체를 만들 수 있음
* Optional 클래스는 스트림과 비슷한 연산을 수행하는 amp, flatMap, filter 등의 메서드 제공
* Optional로 값이 없는 상황을 적절하게 처리하도록 강제 가능

![표10-1_Optional_클래스의_메서드](https://user-images.githubusercontent.com/24932090/46329425-27a6fc00-c648-11e8-870e-14300c91be4f.png)