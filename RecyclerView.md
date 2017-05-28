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