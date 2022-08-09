### Layout

```
Inside Linear Layout      

    <ListView
        android:id="@+id/listView"
        android:divider="@color/black"
        android:dividerHeight="2dp"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />


```

### Layout Resource File
```
    <?xml version="1.0" encoding="utf-8"?>
    <TextView xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="25dp"
        android:layout_margin="10dp"
        />

```

### MainActivity
```

    String[] strArr = {"Bangladesh", "Canada", "Malaysia"};
    

        ArrayAdapter arrayAdapter =  new ArrayAdapter<String>(getApplicationContext(),
                          R.layout.list_item, strArr);

        ListView listView = findViewById(R.id.listView);
        listView.setAdapter(arrayAdapter);


```

### OnItemClick

```

        listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                String country = arrayAdapter.getItem(i).toString();
                Toast.makeText(MainActivity.this, ""+country, Toast.LENGTH_SHORT).show();
            }
        });    

```
