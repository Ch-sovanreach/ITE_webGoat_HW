Overview
This lab demonstrates how Insecure Direct Object References (IDOR) happen when a web application relies on user-controlled IDs in API endpoints without checking if the logged-in user actually owns that data. By intercepting the profile requests and modifying the URL path and HTTP method, I was able to read another user's profile and change their role and profile color.

Walkthrough my labs
1. Logging In (IDOR.lesson/1)
To test authorization issues, I first needed a valid user session. I logged into the lesson form using the provided credentials (tom / cat), which gave me an active JSESSIONID cookie to work with in my proxy.

2. Finding Hidden Fields in the Response (IDOR.lesson/2)
![alt text](../pictures/idor/idor2.png)
Next, I opened DevTools to watch the network traffic and clicked View Profile. On the webpage, only name, color, and size showed up, but looking at the raw JSON response from GET /WebGoat/IDOR/profile revealed two extra fields that the front end hides:
{
  "role": 3,
  "color": "yellow",
  "size": "small",
  "name": "Tom Cat",
  "userId": "2342384"
}

3. Guessing the RESTful URL Pattern (IDOR.lesson/3)
![alt text](../pictures/idor/idor3.png)
Since the endpoint follows a standard REST structure, accessing a specific profile directly just requires appending the userId to the path. Using Tom's ID from the previous step, I submitted WebGoat/IDOR/profile/2342384, which confirmed the endpoint pattern.

4. Viewing Another User's Profile (IDOR.lesson/4 – Part 1)
![alt text](../pictures/idor/idor4.png)
To see if the backend checks ownership, I captured the GET /WebGoat/IDOR/profile request in Burp Suite and sent it to Repeater. Because 2342384 is just a sequential number, I incremented the ID in the URL path (2342385, 2342386, etc.) until I hit 2342388, which belonged to Buffalo Bill:

HTTP
GET /WebGoat/IDOR/profile/2342388 HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>

5. Modifying Another User's Profile (IDOR.lesson/4 – Part 2)
![alt text](../pictures/idor/idor5.png)
For the final step, I needed to update Buffalo Bill's profile to lower his role number (which gives higher privileges in this app) and change his color to red. In the same Burp Repeater tab, I changed the method from GET to PUT, added the Content-Type: application/json header, and sent the updated JSON body:

HTTP
PUT /WebGoat/IDOR/profile/2342388 HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>
Content-Type: application/json

{
  "role": 1,
  "color": "red",
  "size": "large",
  "name": "Buffalo Bill",
  "userId": "2342388"
}