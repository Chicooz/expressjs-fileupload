Expressjs and jQuery File Upload 
=================

An example consuming ```blueimp-file-upload-expressjs``` node module

Demo : http://expressjs-fileupload.cloudno.de/

Tutorial: http://thejackalofjavascript.com/uploading-files-made-fun

Install
-------

* Download or clone this repo
* run ```npm install```
* run ```node www/bin```

Public APIs
-----------

### GET /upload
Fetches the list of uploaded files.

### POST /upload
Uploads a new file. The file data should be included in the request body.

### DELETE /uploaded/files/:name
Deletes the specified file by name.

Configuration
-------------

The file upload manager can be configured using the following options in `routes/uploadManager.js`:

- `tmpDir`: Temporary directory for file uploads.
- `publicDir`: Public directory for uploaded files.
- `uploadDir`: Directory where files are stored.
- `uploadUrl`: URL path for accessing uploaded files.
- `maxPostSize`: Maximum allowed post size.
- `minFileSize`: Minimum allowed file size.
- `maxFileSize`: Maximum allowed file size.
- `acceptFileTypes`: Regular expression for accepted file types.
- `inlineFileTypes`: Regular expression for inline file types.
- `imageTypes`: Regular expression for image file types.
- `imageVersions`: Configuration for image resizing.
- `accessControl`: CORS settings for file access.
- `nodeStatic`: Cache settings for static files.
