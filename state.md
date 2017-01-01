**state** module provides [@State](#state) annotation.

# @State
Annotation for simplifying state management.

For each class `T` containing attributes annotated with `@State` 
will Blade generate helper class named `T_Helper` with 2 static methods for state management:
* `saveState(Bundle)`
* `restoreState(Bundle)`

Classes extending from `Fragment`, `Activity` or `View` are managed automatically, 
so you don't need to call `saveState(Bundle)` or `restoreState(Bundle)`.
But other classes has to call these 2 generated methods when needed.

Without using this library you would have to write this:

```Java
public class MyActivity extends Activity {

    private static final String EXTRA_TEXT = "extra_text";
    private static final String EXTRA_DATA = "arg_data";

    private String mText;
    private MyData mData;

    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putParcelable(EXTRA_DATA, mData);
        outState.putString(EXTRA_TEXT, mText);
    }

    @Override
    protected void onRestoreInstanceState(Bundle savedInstanceState) {
        super.onRestoreInstanceState(savedInstanceState);
        mData = savedInstanceState.getParcelable(EXTRA_DATA);
        mText = (MyData) savedInstanceState.getString(EXTRA_TEXT);
    }

}
```

But with this library you can write this:

```Java
public class MyActivity extends Activity {

    @State
    String mText;
    @State
    MyData mData;

}
```

## Custom serialization

Since version `2.6.0` you can supply a class parameter to the annotation. 
This class should implement the [blade.Bundler](https://github.com/FrantisekGazo/Blade/blob/master/core/src/main/java/blade/Bundler.java) interface 
and you can use it to provide custom serialisation and deserialisation for your types.

Example:
```Java
public class MyActivity extends Activity {

    @State(MyTypeBundler.class)
    MyType mMyType;
}
```

```Java
public class MyTypeBundler implements Bundler<MyType> {

    void save(@Nullable final MyType value, @NonNull final Bundle state) {
        // save given value to the state
    }
    
    @Nullable
    MyType restore(@NonNull final Bundle state) {
        // restore and return value from state
    }
}
```
