Cancelable events can be canceled by listeners. To create a cancelable event, extend the [Event](https://github.com/cyklon73/JEvent/blob/master/src/main/java/de/cyklon/jevent/Event.java) class and implement the [Cancelable](https://github.com/cyklon73/JEvent/blob/master/src/main/java/de/cyklon/jevent/Cancellable.java) interface

```java
public class MyEvent extends Event implements Cancelable {

}
```
To implement the methods, create a Boolean variable that is set via setCanceled and queried via isCanceled
```java
private boolean canceld = false;

@Override
public boolean isCanceld() {
	return canceld;
}

@Override
public void setCanceled(boolean canceled) {
	this.canceld = canceld;
}
```

Alternatively, you can simply extend the [CancelableEvent](https://github.com/cyklon73/JEvent/blob/master/src/main/java/de/cyklon/jevent/CancellableEvent.java) class
### with CancelableEvent class
```java
public class MyEvent extends CancelableEvent {

	public MyEvent() {
		super();
	}

}
```
### with Cancelable interface
```java
public class MyEvent extends Event implements Cancelable {

	private boolean canceld = false;
	
	public MyEvent() {
		super();
	}

	@Override
	public boolean isCanceld() {
		return canceld;
	}

	@Override
	public void setCanceled(boolean canceled) {
		this.canceld = canceld;
	}
}
```