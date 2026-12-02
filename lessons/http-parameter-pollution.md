Overview
This lab demonstrates how HTTP Parameter Pollution (HPP) occurs when an application processes multiple parameters with the same name inconsistently across validation and business logic. By observing how the backend parses duplicate query/form parameters and injecting a second recipient parameter into the transfer request, I bypassed the recipient allowlist check and transferred 100 credits to an unapproved account.

Walkthrough my labs
1. Observing Parameter Parsing (HttpParameterPollution.lesson/1)
![alt text](../pictures/http-param/pic2.png)
To see how the application handles duplicate parameter names, I submitted the form on Page 2 first with both name fields set to WebGoat, and then again after changing the second input to a different value. Comparing the output confirmed that the server treats the first parameter value separately from the full parameter array.

2. Bypassing Transfer Validation via HPP (HttpParameterPollution.lesson/2)
![alt text](../pictures/http-param/pic3.png)
The transfer form only permits sending 100 credits to alice and blocks direct transfers to attacker. However, the backend validates the first recipient parameter while executing the transfer using the last recipient parameter. To exploit this mismatch, I submitted the default transfer request (recipient=alice&amount=100), intercepted it in Burp Suite, and appended a duplicate recipient=attacker parameter so alice would pass validation while attacker received the funds:

POST /WebGoat/HttpParameterPollution/transfer HTTP/1.1
Host: lab.0x11.space
Cookie: JSESSIONID=<my_session_id>
Content-Type: application/x-www-form-urlencoded

recipient=alice&recipient=attacker&amount=100