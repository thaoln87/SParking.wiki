# Overview
 * A new ViewGroup and the successor of ListView and GridView.
 * Provides the ability to implement both horizontal and vertical layouts.
# Compared to ListView
| Content  | RecyclerView |ListView|
| ------------- | ------------- | -------------|
| Required ViewHolder in Adapters  | require   |do not require|
| Customizable Item Layouts  | has a RecyclerView.LayoutManager that allows any item layouts including horizontal lists or staggered grids | only layout items in a vertical linear arrangement and this cannot be customized|
|Easy Item Animations| has the RecyclerView.ItemAnimator class for handling item animations.|No|
|Manual Item Decoration|android:divider|RecyclerView.ItemDecoration|
|Manual Click Detection|AdapterView.OnItemClickListener|RecyclerView.OnItemTouchListener but has no built-in click handling|

# Using the RecyclerView
Using a RecyclerView has the following key steps:
1. Add RecyclerView support library to the gradle build file.
2. Define a model class to use as the data source
3. Add a RecyclerView to your activity to display the items
4. Create a custom row layout XML file to visualize the item
5. Create a RecyclerView.Adapter and ViewHolder to render the item
6. Bind the adapter to the data source to populate the RecyclerView

## Installation
Add support library
``` java
dependencies {
    ...
    compile 'com.android.support:recyclerview-v7:25.3.1'
}
```
## Defining a Model
Create a model of Time for parking:
```java
public class TimeParking {
// To display on item
    public String timeText;
// To get value of item
    public int  valueOfTime;

    public TimeParking(String time, int value) {
        this.timeText = time;
        this.valueOfTime = value;
    }
}
```
## Create the RecyclerView within Layout
```java
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

    <android.support.v7.widget.RecyclerView
      android:id="@+id/recyclerViewList"
      android:layout_width="match_parent"
      android:layout_height="match_parent" />

</RelativeLayout>
```
## Creating the Custom Row Layout
Layout for each item
```java
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">
    <TextView
        android:id="@+id/txtHours"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingTop="5dp"
        android:paddingBottom="5dp"
        android:paddingRight="15dp"
        android:paddingLeft="10dp"
        android:layout_gravity="center_vertical"
        android:textColor="@color/black"/>
</LinearLayout>
```
## Creating the RecyclerView.Adapter
 Create the basic adapter extending from RecyclerView.Adapter
```java
public class AdapterRecyclerView extends RecyclerView.Adapter<AdapterRecyclerView.RecyclerViewHolder> {
}
```
 Pass in the time for parkign array into the constructor
```java
public class AdapterRecyclerView extends RecyclerView.Adapter<AdapterRecyclerView.RecyclerViewHolder> {
public AdapterRecyclerView(List<TimeParking> listData) {
           this.listData = listData;
       }
}
```
 Note that we specify the custom ViewHolder which gives us access to our views.
```java
public class AdapterRecyclerView extends RecyclerView.Adapter<AdapterRecyclerView.RecyclerViewHolder> {
     //....
    // Provide a direct reference to each of the views within a data item
    // Used to cache the views within the item layout for fast access
 public static class RecyclerViewHolder extends RecyclerView.ViewHolder {
        TextView txtHeader;

        public RecyclerViewHolder(View itemView) {
            super(itemView);
            txtHeader = (TextView) itemView.findViewById(R.id.txtHours);
        }

    }
}
```
**Every adapter has three primary methods:**
1. onCreateViewHolder to inflate the item layout and create the holde
2. onBindViewHolder to set the view attributes based on the data
3. getItemCount to determine the number of items
```java
public class AdapterRecyclerView extends RecyclerView.Adapter<AdapterRecyclerView.RecyclerViewHolder> {
 // ... constructor and member variables
 // Usually involves inflating a layout from XML and returning the holder
@Override
    public RecyclerViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater inflater = LayoutInflater.from(parent.getContext());
        View itemview = inflater.inflate(R.layout.recyclerview_hours, parent, false);
        return new RecyclerViewHolder(itemview);
    }
 // Involves populating data into the item through holder
@Override
    public void onBindViewHolder(RecyclerViewHolder holder, final int position) {
            //...
    }
// Returns the total count of items in the list
 @Override
    public int getItemCount() {
        return listData.size();
    }
}
```
## Binding the Adapter to the RecyclerView
In the activity (or fragment), we define and set for adapter
```java
        LinearLayoutManager layoutManager = new LinearLayoutManager(getContext());
        layoutManager.setOrientation(LinearLayoutManager.HORIZONTAL);

        recyclerView = (RecyclerView) view.findViewById(R.id.recyclerViewList);
        adapter = new AdapterRecyclerView(createTimeListObject());

        recyclerView.setLayoutManager(layoutManager);
        recyclerView.setAdapter(adapter);
```
### To set onClick on each item, we define a RecyclerOnItemClickListener interface 
```java
public interface RecyclerOnItemClickListener {
    /**
     * Called when an item is clicked.
     *
     * @param childView View of the item that was clicked.
     * @param position  Position of the item that was clicked.
     */
    void onItemClick(View childView, int position);
}
```
 In the AdapterRecyclerView, getting item click.
```java
  holder.itemView.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                //...
                    if (mItemClickListener != null){
                        mItemClickListener.onItemClick(v, position);
                    }
                }
            });
}
```
In the activity (or fragment), we implement itemClick
```java
  adapter.SetOnItemClickListener(new RecyclerOnItemClickListener() {
            @Override
            public void onItemClick(View childView, int position) {
                TimeParking timeParking = timeParkingList.get(position);
               //... Do anything base on position you click
            }
        });
```