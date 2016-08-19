We use camelCase



# Order in class
~~~ java
// First sort by:
public class Foo {
	// public
	// package
	// protected
	// private
}
~~~

~~~ java
// Second sort by:
public class Foo {
	// field
	// methods
}
~~~

~~~ java
// Android exception:
public class Foo {
	// lifecycle methods in order
	// public
	// package
	// protected
	// private
}
~~~

# Fields:

~~~ java
// Sample:
public class Foo {
	private TextView _textView;
	private Adapter _adapter;
	private RecyclerView _recyclerView;
}
~~~
