# Dropbox Python API
Notes on what I've learned about the [Python Dropbox API](https://www.dropbox.com/developers/documentation/python)

[Complete Documentation](http://dropbox-sdk-python.readthedocs.io/en/latest/)

See: [Dropbox Developer Blog](https://blogs.dropbox.com/developers/)

May want to look at this example application: [Backup and Restore](https://github.com/dropbox/dropbox-sdk-python/tree/master/example/back-up-and-restore)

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
## Uploading a large file
To upload a file larger than 150 MB. Instead, create an upload session with :meth:`files_upload_session_start`.

See: <https://www.dropboxforum.com/t5/API-support/python-upload-big-file-example/m-p/166627#M6013>

```python
# TODO: Use with, exception handling, del
#       To ensure cleanup of resources?
#       For now just using del at the end in case it is necessary.

dbx = dropbox.Dropbox('YOUR_ACCESS_TOKEN')
# TODO: Check for success

MEGABYTE = 1000000  # 1000 * 1000 Alternate would be 1024 * 1024
CHUNK_SIZE = 150 * MEGABYTE

# Source file path
file_path = '/home/michael/Pictures/2017/03/28/20170328_195058.jpg'
# Destinatoin TODO: Need to figure out mode and autorename parameter
commit_info = dropbox.files.CommitInfo(path="/Uploaded_from_SDK/20170328_195058.jpg")

with open(file_path, mode='rb') as file_to_upload:
    session_start_result = dbx.files_upload_session_start(b"",)
    # TODO: Check for successful result
    session_cursor = dropbox.files.UploadSessionCursor(session_id=session_start_result.session_id, offset=file_to_upload.tell())
    # TODO: Check for successful cursor creation
    while True:
        file_chunk = file_to_upload.read(CHUNK_SIZE)
        if len(file_chunk) == 0:
            break
        print("{} bytes read from file.".format(len(file_chunk)))
        dbx.files_upload_session_append_v2(file_chunk, session_cursor)
        session_cursor.offset = file_to_upload.tell()
        print("{} bytes uploaded.".format(session_cursor.offset))

dbx.files_upload_session_finish(b"", session_cursor, commit_info)
```

