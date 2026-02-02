Expressjs and jQuery File Upload 
=================

An example consuming ```blueimp-file-upload-expressjs``` node module

Demo : http://expressjs-fileupload.cloudno.de/

Tutorial: http://thejackalofjavascript.com/uploading-files-made-fun

Public APIs
-----------

### GET /upload
Fetches the list of uploaded files.

### POST /upload
Uploads a new file. The file data should be included in the request body.

### DELETE /uploaded/files/:name
Deletes the file with the specified name.

Configuration
-------------

- **tmpDir**: Temporary directory for file uploads.
- **publicDir**: Public directory for uploaded files.
- **uploadDir**: Directory where files are stored after upload.
- **uploadUrl**: URL path for accessing uploaded files.
- **maxPostSize**: Maximum size for POST requests.
- **minFileSize**: Minimum file size for uploads.
- **maxFileSize**: Maximum file size for uploads.
- **acceptFileTypes**: Regular expression for accepted file types.
- **inlineFileTypes**: Regular expression for file types that can be displayed inline.
- **imageTypes**: Regular expression for image file types.
- **imageVersions**: Image version settings, including width and height.
- **accessControl**: Access control settings, including allowed origins and methods.
- **nodeStatic**: Static file server settings, including cache duration.

Install
-------

* Download or clone this repo
* run ```npm install```
* run ```node www/bin```
