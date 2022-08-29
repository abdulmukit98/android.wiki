Data  entry

```

    DatabaseReference databaseReference; 
    databaseReference = FirebaseDatabase.getInstance().getReference("student");

        String key = databaseReference.push().getKey();
        Student student = new Student(name, age);
        databaseReference.child(key).setValue(student);

.addOnSuccessListener
.addOnFailureListener

Model variable must be public        
```

### Retrive Data

```

  
      databaseReference = FirebaseDatabase.getInstance().getReference("product");
        databaseReference.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {
                for (DataSnapshot dataSnapshot: snapshot.getChildren()) {
                    Product product = dataSnapshot.getValue(Product.class);
                    System.out.println(product.toString());
                }
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {
                Toast.makeText(CatalogView.this, error.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });


```
