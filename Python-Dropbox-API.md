# Dropbox Python API
Notes on what I've learned about the [Python Dropbox API](https://www.dropbox.com/developers/documentation/python)

[Complete Documentation](http://dropbox-sdk-python.readthedocs.io/en/latest/)

## Installing and importing the api
```
pip3 install dropbox
```

```python
import dropbox
```

## Uploading a file:
```python
# open a dropbox with an access token
dbx = dropbox.Dropbox('YOUR_ACCESS_TOKEN')
# Get account information
dbx.users_get_current_account()
# List file items in folder
for entry in dbx.files_list_folder('').entries:
    print(entry.name)
# Upload a small file (150 MB or less)
text = 'Hello, World!' # For example just set a string and encode it as bytes
dbx.files_upload(text.encode('utf-8'), '/hello/hello_world.txt')
```
To upload a file larger than 150 MB. Instead, create an upload session with :meth:`files_upload_session_start`.
