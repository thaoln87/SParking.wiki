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
``



* http://jakewharton.github.io/butterknife/
* http://www.vogella.com/tutorials/AndroidButterknife/article.html
* [RoboGuice vs ButterKnife](https://dzone.com/articles/dependency-injection-roboguice)
* [Dagger vs ButterKnife](https://stackoverflow.com/questions/20821148/difference-between-dagger-and-butterknife-android)
* **Next: [Dagger](http://square.github.io/dagger/) ?**