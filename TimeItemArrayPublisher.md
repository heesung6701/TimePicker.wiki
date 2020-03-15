#### TimeItemArrayPublisher

TimeItemArrayPublisher는 Array<TimeItem>을 가지고 있는 Publisher이다.
```
class TimeItemArrayPublisher(size: Int, init: (Int) -> TimeItem) : Publisher<Array<TimeItem>> {

private val array = Array<TimeItem>(size) { init(it) }
...
```
하지만 operator를 이용해서 배열과 같이 접근이 가능하다.
```
operator fun set(index: Int, element: TimeItem) {
    array[index] = element
    notifyObserver()
}

operator fun get(index: Int): TimeItem {
    return array[index]
}
```
여기서 주의할 점은 setter 함수를 호출하면 내부의 배열의 값을 바꾸면서 Observer에게 이 사실을 알린다.


```
class TimeItemArrayPublisher(...) : Publisher<Array<TimeItem>>, Observer<TimeItem>  {
```
TimeItemArrayPublisher는 배열의 요소인 TimeItem의 속성이 변경되는 것 또한 관측 하고 있다.  따라서 **TimeItemArrayPublisher는 Array을 제공하는 Publisher**이면서 **TimeItem을 관측하는 Observer**이다.
