
* Create Instance


```

    FirebaseAuth firebaseAuth;
    firebaseAuth = FirebaseAuth.getInstance();
```

* On-click
```

        firebaseAuth.createUserWithEmailAndPassword(gmail, password).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {
                caProgress.setVisibility(View.INVISIBLE);
                if (task.isSuccessful())
                {
                    Toast.makeText(CreateAccount.this, "Registered", Toast.LENGTH_SHORT).show();
                }
                else
                {
                    Toast.makeText(CreateAccount.this, "Failed", Toast.LENGTH_SHORT).show();
                }
            }
        });

```

* sign in

```


        firebaseAuth.signInWithEmailAndPassword(email, password).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {
                lgProgress.setVisibility(View.INVISIBLE);
                if (task.isSuccessful())
                {
                    Toast.makeText(MainActivity.this, "login", Toast.LENGTH_SHORT).show();
                }
                else
                {
                    Toast.makeText(MainActivity.this, "" + task.getException().getMessage(), Toast.LENGTH_SHORT).show();
                }
            }
        });

```


* Sign Out

```

    FirebaseAuth.getInstance().signOut();
    finish();

```

* get Current USer
```

        FirebaseUser  firebaseUser = FirebaseAuth.getInstance().getCurrentUser();
        System.out.println(firebaseUser.getEmail());

```
