# Overview
Butterknife is a light weight library to inject views into Android components. It uses annotation processing.
## Prerequisite
Add support library:
```java
    compile 'com.jakewharton:butterknife:8.5.1'
    annotationProcessor 'com.jakewharton:butterknife-compiler:8.5.1'
```
## Activity Binding
- Use **_@BindView_** to find a view ID and **_ButterKnife.bind(this)_** to inject into Activity
```java
class ExampleActivity extends Activity {
      @BindView(R.id.title) TextView title;

     @Override public void onCreate(Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
           setContentView(R.layout.simple_activity);
           ButterKnife.bind(this);
          // TODO Use fields...
       }
}
```
## Non-Activity Binding
1.  **Fragment**
 Similar with activity binding, but we use  _**ButterKnife.bind(this, view)**_ in onCreateView() instead of **_ButterKnife.bind(this)_** ;
2. **View holder**
Another use is simplifying the view holder pattern inside of a list adapter.
```java
static class ViewHolder {
    @BindView(R.id.title) TextView name;

    public ViewHolder(View view) {
      ButterKnife.bind(this, view);
    }
  }
```
## View List
Group multiple views into a List or array.
Use **_@BindViews_** replace for **_@BindView_** as below
```java
@BindViews({ R.id.first_name, R.id.middle_name, R.id.last_name })
List<EditText> nameViews;
```
The _**apply**_ method allows you to act on all the views in a list at once.
## Listener Binding
Use _**@OnClick**_ to set onClick instead of _**setOnclickListener()**_
## Binding Reset
 When binding a fragment in _**onCreateView()**_ , Butter Knife returns an _**Unbinder**_ in _**onDestroyView**_ .
```java
 private Unbinder unbinder;
//...
@Override public void onDestroyView() {
    super.onDestroyView();
    unbinder.unbind();
  }
```
## Mutil-method Listener
Use **@OnItemSelected()** to set on select that item
## Note
Can include _**findById**_ method, but we have to find views on a View, Activity, or Dialog like this.
```java
View view = LayoutInflater.from(context).inflate(R.layout.thing, null);
TextView firstName = ButterKnife.findById(view, R.id.first_name);
```


* http://jakewharton.github.io/butterknife/
* http://www.vogella.com/tutorials/AndroidButterknife/article.html
* [RoboGuice vs ButterKnife](https://dzone.com/articles/dependency-injection-roboguice)
* [Dagger vs ButterKnife](https://stackoverflow.com/questions/20821148/difference-between-dagger-and-butterknife-android)
* **Next: [Dagger](http://square.github.io/dagger/) ?**