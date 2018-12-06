## DEPRECATED - This module should be considered deprecated because it doesn't support the latest dagger version and Android has now a better implementation of [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel) that's recommended and maintained by Google

**NOTE**: This module has been refactored in **v2.4.0**

**mvp** module does not provide any additional annotation.

This module allows you to easily implement MVP architecture in your app with the help of **Dagger2**.

[[/res/mvp.png]]

NOTE: When I write **UI class**, I mean android Activity, Fragment or View class.

### How to implement:

1. Add `Dagger2` to your gradle dependencies.
    ```
    compile 'com.google.dagger:dagger:2.x'
    apt 'com.google.dagger:dagger-compiler:2.x'
    ```

2. Create an interface for your view by extending [IView](https://github.com/FrantisekGazo/Blade/blob/master/module/mvp/src/main/java/blade/mvp/IView.java).
    ```Java
    public interface IMyView extends blade.mvp.IView {
        void show(String something);
    }
    ```

3. Create a Presenter that will interact with the view interface.
You can either extend [BasePresenter](https://github.com/FrantisekGazo/Blade/blob/master/module/mvp/src/main/java/blade/mvp/BasePresenter.java)
or implement [IPresenter](https://github.com/FrantisekGazo/Blade/blob/master/module/mvp/src/main/java/blade/mvp/IPresenter.java).
    ```Java
    public class MyPresenter extends blade.mvp.BasePresenter<IMyView> {

        public void onUserDidSomething() {
            String s = // do something ...

            if (getView() != null) {
                getView().show(s);
            }
        }

        //...
    }
    ```

4. Create an implementation for your view interface with `@Inject`ed presenter field (can be more than one).
Presenter field is supported for android Activity, Fragment and View subclasses.
    ```Java
    public class MyView extends android.support.v4.app.Fragment implements IMyView {

        @Inject
        MyPresenter mPresenter;

        @Override
        public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
            super.onViewCreated(view, savedInstanceState);
    
            yourDaggerComponent.inject(this);
        }

        @Override
        void show(String something) { /* ... */ }

        // ...
    }
    ```

5. Every android Activity class, that can contain android Fragment or View class with presenter, needs to be known to Blade.
You need to annotate this class with `@Blade`.
    ```Java
    @Blade
    public class MyActivity extends Activity {
        // ...
    }
    ```

### How does it work?

Each time you try to inject some presenter to UI class, 
Blade acts as a middle man between your code and dagger2 injector
and manages presenter instances so that correct presenter is injected.

Important thing is to **NOT** use any scope on dagger2 provide method for presenters 
(otherwise you could get same presenter in multiple views).

Thanks to this, presenter is independent of UI class lifecycle 
and each time device is rotated (or other configuration change occurs)
IU class gets the same presenter as before. 
Presenter is created when needed (`IPresenter.onCreate(Object)` is called) 
and destroyed when UI class finishes (`IPresenter.onDestroy()` is called).
When presenter is injected to a view `IPresenter.onBind(View)` is called 
and when the view is destroyed (either because of configuration change or completely) `IPresenter.onUnbind()` is called. 

Each UI class has its own lifecycle method since when injection is allowed:
 - **Activity** : since `onCreate(Bundle)`
 - **Fragment** : since `onCreate(Bundle)`
 - **View** : since `onAttachedToWindow()`

### Presenter state

As you surely know, android Activity can be killed in order to reclaim resources and then be restored back from state in the future.

Therefore **presenter** needs to be able to restore its state too. 
For this purpose use `@State` annotation on fields that are needed (don't forget to add **state** Blade module).
```Java
public class MyPresenter extends blade.mvp.BasePresenter<IMyView> {

    @State
    boolean mFlag;
    @State
    SomeData mData;

    //...
}
```

Every-time presenter in being saved `IPresenter.onSaveState(Object)` is called 
and when it is recreated from state `IPresenter.onCreate(Object)` is called with non-null parameter.

The parameter in `IPresenter.onCreate(Object)` and `IPresenter.onSaveState(Object)` is intentionally of type `java.util.Object` (during runtime presenter gets `android.os.Bundle`). 
This way thanks to using `@State` instead of manually storing values to and from `Bundle` you can **unit test your presenters**!
So make sure you keep presenters in pure Java and use this possibility to improve your tests ;)

### Presenters inside ViewPager

In case you want to use `android.support.v4.app.FragmentStatePagerAdapter` for Fragments inside your ViewPager,
use instead [MvpFragmentStatePagerAdapter](https://github.com/FrantisekGazo/Blade/blob/master/module/mvp/src/main/java/blade/mvp/MvpFragmentStatePagerAdapter.java).
This implementation ensures that presenters are destroyed correctly when needed.
