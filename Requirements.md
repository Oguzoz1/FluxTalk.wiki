# About
The requirements in this document have been prepared using the [Easy Approach to Requirements Syntax (EARS)](https://alistairmavin.com/ears/) methodology. EARS is a simple yet powerful technique for writing clear and unambiguous requirements by using a structured template. This approach helps ensure that requirements are easily understandable, consistently formatted, and less prone to errors, making them more effective in guiding the development process.

# Functional Requirements

## Security Requirements [(IS)](https://github.com/Oguzoz1/FluxTalk/issues/9)

1. **Input Validation:**  
   - When data is received, then the server shall validate and sanitize all incoming data to prevent injection attacks and malformed data.
   [(IS)](https://github.com/Oguzoz1/FluxTalk/issues/11)

2. **Encrypted Communication:**  
   - When data is transmitted, then the server shall encrypt all data between the server and clients.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/10)

3. **Error Handling:**  
   - If an error occurs, then the server shall handle it gracefully.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/13)

4. **Rate Limiting:**  
   - When a client makes requests, then the server shall enforce rate limiting to restrict the number of requests a client can make within a specific timeframe.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/12)

5. **User Authentication**
   - When the client wants to connect to the server, then the server shall authenticate the user for connection.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/10)


## Client Auto-Update Requirements

1. **Version Check:**
   - When the client is initialized, then the client shall send its current version to the server before accepting any other requests. If the client version does not match the server version, then the client shall disconnect.

2. **File List Distribution:**
   - When the client requests the current build, then the server shall provide a list of files for the current build version.

3. **File Comparison:**
   - When the client receives the file list from the server, then the client shall compare its local file list against the server's file list to identify any differences.

4. **File Download:**
   - If the local files differ from the server files, then the client shall download the different or missing files from the server.

5. **Post-Update Verification:**
   - When the client has downloaded the necessary files, then the client shall re-compare the file list and version to ensure the update was successful.
## Notification Requirements

1. **Sound Notification:**  
   - When a message is received and the application window is not focused, then the application shall notify the user with a sound.

2. **Mute Notifications:**  
   - Where the user has selected to mute notifications, then the application shall not play sound notifications.

3. **Notification Timing:**  
   - When a message is received within a short time frame, then the application shall limit sound notifications to prevent spamming.

4. **Unread Message Indicator:**  
   - When there are unread messages, then the application shall display a notification icon on top of the application icon.

# Non-Functional Requirements
## Security Requirements

1. **Resource Exhaustion Prevention:**  
   - While processing client requests, then the server shall prevent resource exhaustion by limiting the amount of data a client can send and the number of concurrent connections.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/12)

2. **Port Limiting:**  
   - When configuring the server, then the server shall limit open ports to only those necessary for operation.

3. **Secure Libraries/Services:**  
   - Where encryption and authentication are required, then the server shall utilize existing libraries or services to ensure compliance with security best practices.[(IS)](https://github.com/Oguzoz1/FluxTalk/issues/10)

## Client Auto-Update Requirements

1. **Data Integrity:**
   - Where files are downloaded, then the client shall ensure that all files are downloaded completely and accurately before replacing any local files.

2. **Performance:**
   - When performing updates, then the client shall minimize downtime to ensure a quick transition between client versions.

