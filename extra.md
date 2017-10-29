**extra** module provides [@Extra](#extra) annotation.

# @Extra
Annotation for generating `newIntent()` methods for your [Activity](http://developer.android.com/reference/android/app/Activity.html) or [Service](http://developer.android.com/reference/android/app/Service.html) classes.

Without using this library you would have to write this:

```Java
public class MyActivity extends Activity {

    private static final String EXTRA_TEXT = "extra_text";
    private static final String EXTRA_DATA = "extra_data";

    public static Intent newIntent(Context context, String text, MyData data) {
        Intent intent = new Intent(context, MyActivity.class);
        intent.putExtra(EXTRA_TEXT, text);
        intent.putExtra(EXTRA_DATA, data);
        return intent;
    }

    private String mText;
    private MyData mData;

    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Bundle extras = getIntent().getExtras();
        mText = extras.getString(EXTRA_TEXT);
        mData = (MyData) extras.getParcelable(EXTRA_DATA);
    }
}
```

But with this library you can write this:

```Java
public class MyActivity extends Activity {

    @Extra
    String mText;
    @Extra
    MyData mData;

}
```

Class `blade.I` (= Intent) is automatically generated for you.
This class contains 2 methods for each `Activity` class with annotated fields:
* ` Intent forX(Context c, T1 extra1[, T2 extra2, ...]) ` - Creates new `Intent` which can be used for starting new activity. This lets you add additional flags to this intent.
* ` void startX(Context c, T1 extra1[, T2 extra2, ...]) ` - Creates new `Intent` and starts new activity.

e.g. for `MyActivity` class it contains methods named `forMyActivity(Context,String,MyData)` and `startMyActivity(Context,String,MyData)`.
So you can easily start new Activity by calling:
```Java
I.startMyActivity(context, "some-string", new MyData());
```
And given values will be injected to corresponding fields annotated with `@Extra` at the beginning of `onCreate(Bundle)` method
(in `Service`/`IntentService` at the beginning of `onStartCommand(Intent, int, int)`/`onHandleIntent(Intent)`).

Class `blade.I` is not `final` so that you can extend it and add more methods.

## `launchMode:singleTop` Activity

This module also supports Activities with [launchMode:singleTop](https://developer.android.com/guide/topics/manifest/activity-element.html#lmode).
The fields annotated with `@Extra` are also injected at the beginning of `onNewIntent(Intent)`.

## Custom serialization

Since version `2.6.0` you can supply a class parameter to the annotation. 
This class should implement the [blade.Bundler](https://github.com/FrantisekGazo/Blade/blob/master/core/src/main/java/blade/Bundler.java) interface 
and you can use it to provide custom serialization and deserialization for your types.

Example:
```Java
public class MyActivity extends Activity {

    @Extra(MyTypeBundler.class)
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
