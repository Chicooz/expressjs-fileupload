Expressjs and jQuery File Upload 
=================

An example consuming ```blueimp-file-upload-expressjs``` node module

Demo : http://expressjs-fileupload.cloudno.de/

Tutorial: http://thejackalofjavascript.com/uploading-files-made-fun

API
---

### GET /upload
Fetches the list of uploaded files.

### POST /upload
Uploads a new file. The file data should be sent in the request body.

### DELETE /uploaded/files/:name
Deletes the specified file by name.

Configuration
-------------

- **tmpDir**: Temporary directory for file uploads.
- **publicDir**: Public directory for uploaded files.
- **uploadDir**: Directory where files are stored after upload.
- **uploadUrl**: URL path for accessing uploaded files.
- **maxPostSize**: Maximum size of POST requests.
- **minFileSize**: Minimum file size for uploads.
- **maxFileSize**: Maximum file size for uploads.
- **acceptFileTypes**: Regular expression for accepted file types.

Install
-------

* Download or clone this repo
* run ```npm install```
* run ```node www/bin```
