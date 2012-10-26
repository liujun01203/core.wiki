The ownCloud custom file chunking algorithm that is used to upload big files via WebDAV. This is implemented in ownCloud 4.5 and higher:

- Someone want´s to upload a big file for example big.mpg
- The client splits the file into several chunks
- The size of the chunks is flexible and can be optimized for best performance in the future.
- The indivdual chunks are uploaded via WebDAV to the server.
- The order of the uploads is not important.
- And the upload can talk a long time and can be interruped without problems.
- The client sends a custom http header to enable chunked uploading mode on the server so that we always stay backward compatible.
- The files are uploaded to the final location with a special name:  <path/filename>-chunking-<transferid>-<chunkcount>-<index>
- Example:  big.mpg-chunking-4711-20-3
- The transferid is a random id that signals the server that specific chunks belong together.
- The Server detects the files during upload as chunk files and keeps them in a temp folder
- The server moves the file to the final place with the final name when all parts are uploaded
- Last WebDAV requests ends when final file is in place. (syncron transfer)
- temp folder is cleaned once a day to remove failed old uploads.




In a second step this can be extended to support paetial updating of files. This is not yet implemented.
- The client generated a parts list with hashed for the different chunks
- The server provides an addtional REST API to check the hashes.
- The client sends the list of chunks and hashes to the server via this new API
- Server responds with list of which chunks are needed and prepares the upload directory.
- The client sends only the changed chunks.
