Overview
This lab demonstrates how Missing Function Level Access Control happens when a web application hides administrative functionality on the frontend instead of enforcing role checks on the backend. By inspecting the page source, forcing JSON responses on hidden endpoints, and abusing an unprotected HTTP method with mass assignment, I was able to extract restricted user hashes and escalate my own account to an administrator.

Walkthrough my labs
1. Finding Hidden Menu Items (MissingFunctionAC.lesson/1)
To see what functionality the application was hiding from regular users, I right-clicked the navigation menu bar on the lesson page and opened Browser DevTools to inspect the HTML DOM. Expanding the <ul> and <li> elements inside the menu container revealed two items hidden purely via inline CSS (style="display: none;"): Users and Config. Entering Users and Config into the form confirmed the hidden routes and cleared the first stage.

2. Calling the Unprotected Users Endpoint (MissingFunctionAC.lesson/2)
![alt text](../pictures/missing-func/m2.png)
Knowing a Users endpoint existed, I needed to retrieve the userHash belonging to Jerry. First, I submitted a dummy hash on the page to capture POST /WebGoat/access-control/user-hash in Burp Suite and sent it to Repeater so I could reuse my active JSESSIONID cookie. Changing the HTTP method to GET on /WebGoat/access-control/users initially returned an HTML template, so I added the Content-Type: application/json header to force raw JSON serialization:
GET /WebGoat/access-control/users HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>
Content-Type: application/json

3. Probing the Patched Endpoint (MissingFunctionAC.lesson/3 – Part 1)
![alt text](../pictures/missing-func/m3.png)
In the final stage, the developers moved the endpoint to /WebGoat/users and added an authorization check. Sending GET /WebGoat/users with Content-Type: application/json in Burp Repeater returned 403 Forbidden because my account (reachh) was not listed as an admin. To test whether the role check only restricted GET requests, I switched the HTTP method to POST with an empty JSON body {}:
HTTP
POST /WebGoat/users HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>
Content-Type: application/json

{}

4. Escalating Privileges via Mass Assignment (MissingFunctionAC.lesson/3 – Part 2)
![alt text](../pictures/missing-func/m4.png)
Seeing the admin boolean exposed in the schema, I sent a POST request to /WebGoat/users using my exact WebGoat username (reachh) and set "admin": true to grant myself admin privileges:

HTTP
POST /WebGoat/users HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>
Content-Type: application/json

{
  "username": "reachh",
  "password": "pass123",
  "admin": true
}
Noted: Once the server returned 200 OK confirming the user record was created with admin rights, I switched the method back to GET /WebGoat/users (keeping Content-Type: application/json) and sent it again. This time the request succeeded with 200 OK and returned the user list containing Jerry's updated userHash, which I submitted on the page to complete the lab.