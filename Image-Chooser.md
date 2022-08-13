```

    private void openFileChooser() {
        Intent intent = new Intent();
        intent.setType("image/*");
        intent.setAction(Intent.ACTION_GET_CONTENT);
        startActivityForResult(intent, Pick_Image_Request);
    }
```

```

    @Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        if (requestCode == Pick_Image_Request && resultCode == RESULT_OK && data != null
        && data.getData() != null)
        {
            imageUri = data.getData();
            Picasso.get().load(imageUri).into(ivImage);
        }

    }


```

### Extension

```

    private String getFileExtension(Uri imageUri)
    {
        ContentResolver contentResolver = getContentResolver();
        String ext = contentResolver.getType(imageUri);            // image/jpeg
        return ext.substring(ext.indexOf('/') + 1);
    }

```
