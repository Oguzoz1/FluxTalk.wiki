# Tentative Design Documents

## Client Auto-Update
When a user initializes the client, it sends its version to the server for verification. If the client's version differs from the server's, the client requests a file list from the server, compares it with its local files, and downloads any missing or updated files. After updating, the client rechecks its version against the server. If the version matches, the update is complete; if not, the client disconnects and requests a full build from the server. If the versions match initially, the client proceeds to connect with the server. This process ensures the client is always running the correct version and is up-to-date.
### Sequence Diagram
![image](https://github.com/user-attachments/assets/b60e1c70-0731-479b-b3b0-d1281357a77f)
