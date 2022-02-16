### Idea
Firebase retrieve data in asynchronous ways. That means it takes time to load data. But the api skip this so  that we don't face trouble. Doing so, cant get the data outside **onSuccess** block because it isn't loaded yet.

The idea is to create an interface contain method to fetch the data. Our interface work as a **time bomb**. We just need to **pass it through** the right position where data is fetched (**inside onSuccess**). This interface create a portal to outside world. By calling the interface , we can reform the method and utilize the data when we need.

### Basic retrive
```
        databaseReference = FirebaseDatabase.getInstance().getReference("product");
        databaseReference.addValueEventListener(new ValueEventListener()
        {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot)
            {
                for (DataSnapshot s : snapshot.getChildren())
                {
                    Product val = s.getValue(Product.class);
                    products.add(val);
                }

                // we receive list of products here
                
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error)
            {
                Toast.makeText(MainActivity.this, error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
```

* If There is one **variable = value** type model.
```
1
Name = Mukit
2
Name = Karim
3
Name = Sadia
...
...
String s = snapshot.child("Name").getValue(String.class);
```


* or If We create a model containing only string variable name
```
Class Model
{
    String Name;
    // constructor
    // setter // getter // tostring
}

Then 
Model model = snapshot.getValue(Model.class);
```


## Async
Create an interface / callback

```
public interface ISync
{
    void CaptureData(List<Product> products);
}
```

* Then Create a function which fetch our data 
```
    public void ReadData(ISync iSync)
    {
        databaseReference = FirebaseDatabase.getInstance().getReference("product");
        databaseReference.addValueEventListener(new ValueEventListener()
        {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot)
            {
                for (DataSnapshot s : snapshot.getChildren())
                {
                    Product val = s.getValue(Product.class);
                    products.add(val);
                }
              
                // we pass our data to ISync interface 
                iSync.CaptureData(products);
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error)
            {
                Toast.makeText(MainActivity.this, error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });

    }
```

* Now we can call our function anywhere in the code.
```
       ReadData(new ISync()
        {
            @Override
            public void CaptureData(List<Product> products)
            {
                for (Product product: products)
                {
                    System.out.println(product.toString());
                }
            }
        });
```

> Here ISync receive our data through **CaptureData(parameter)** <br>
We then write this method how we like to process the data