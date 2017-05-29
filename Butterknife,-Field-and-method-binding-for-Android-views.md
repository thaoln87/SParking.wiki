# Overview
Butterknife is a light weight library to inject views into Android components. It uses annotation processing.
## ACTIVITY BINDING
- Use @BindView to find a view ID and ButterKnife.bind(this) to inject into Activity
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
## NON-ACTIVITY BINDING
1.  Fragment
 Similar with activity binding, but we use  ButterKnife.bind(this, view) in onCreateView() instead of ButterKnife.bind(this);
2. View holder
Another use is simplifying the view holder pattern inside of a list adapter.
```java
static class ViewHolder {
    @BindView(R.id.title) TextView name;

    public ViewHolder(View view) {
      ButterKnife.bind(this, view);
    }
  }
```
## VIEW LISTS
Group multiple views into a List or array.
Use @BindViews replace for @BindView as below
```java
@BindViews({ R.id.first_name, R.id.middle_name, R.id.last_name })
List<EditText> nameViews;
```
The apply method allows you to act on all the views in a list at once.
## LISTENER BINDING
Use @OnClick to set onClick instead of setOnclickListener()
## BINDING RESET
 When binding a fragment in onCreateView, Butter Knife returns an Unbinder in onDestroyView.
```java
 private Unbinder unbinder;
//...
@Override public void onDestroyView() {
    super.onDestroyView();
    unbinder.unbind();
  }
```
## MULTI-METHOD LISTENERS
Use @OnItemSelected() to set on select that item
## Note
Can include findById method, but we have to find views on a View, Activity, or Dialog like this.
```java
View view = LayoutInflater.from(context).inflate(R.layout.thing, null);
TextView firstName = ButterKnife.findById(view, R.id.first_name);
```


* http://jakewharton.github.io/butterknife/
* http://www.vogella.com/tutorials/AndroidButterknife/article.html
* [RoboGuice vs ButterKnife](https://dzone.com/articles/dependency-injection-roboguice)
* [Dagger vs ButterKnife](https://stackoverflow.com/questions/20821148/difference-between-dagger-and-butterknife-android)
* **Next: [Dagger](http://square.github.io/dagger/) ?**