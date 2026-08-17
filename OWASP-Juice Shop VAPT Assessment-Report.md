### **Project 6 : VAPT Assessment Report**





#### **OWASP Juice Shop**



**Project:** Project 6: VAPT Assessment Report Website  
**Assessment Type:** Web Application Vulnerability Assessment and
Penetration Testing  
**Target:** OWASP Juice Shop  
**Testing Environment:** Kali Linux  
**Target Address:** 127.0.0.1:3000  
**Assessment Date:** 17 August 2026  
**Status:** Completed







#### **Assessment Information**



|**Item**|**Details**|
|-|-|
|**Assessment Type**|Web Application VAPT|
|**Target Application**|OWASP Juice Shop|
|**Target Host**|127.0.0.1|
|**Target Port**|3000|
|**Protocol**|HTTP|
|**Testing Platform**|Kali Linux|
|**Deployment Method**|Docker|
|**Authorization**|Intentionally Vulnerable Training Application|
|**Findings Identified**|7|
|**Assessment Status**|Completed|

## 

## 

#### **1. Executive Summary**





A Web Application Vulnerability Assessment and Penetration Testing assessment was conducted against an intentionally vulnerable instance of OWASP Juice Shop hosted locally on Kali Linux. The assessment was restricted to the authorized laboratory target at 127.0.0.1:3000. The objective was to identify, validate, document, and assess common web application security weaknesses.

Testing covered authentication, injection, client side scripting, access control, information disclosure, error handling, security headers, and password recovery. Seven findings were validated. The most significant findings were SQL Injection, DOM Based Cross Site Scripting, Broken Access Control, and Weak Security Questions in the password recovery mechanism.

## 

## 

#### **2. Assessment Objective**



The assessment objectives were:

1. Identify exposed application services and endpoints.
2. Understand application HTTP request and response behavior.
3. Identify vulnerable functionality.
4. Safely validate suspected vulnerabilities.
5. Capture evidence for each finding.
6. Assess severity and potential impact.
7. Provide remediation recommendations.
8. Produce professional content for the VAPT report website.

## 

## 

#### **3. Scope**



##### **3.1 In Scope**



|**Scope Item**|**Details**|
|-|-|
|**Application**|OWASP Juice Shop|
|**Host**|127.0.0.1|
|**Port**|3000|
|**Protocol**|HTTP|
|**Target URL**|http://127.0.0.1:3000|
|**Environment**|Local Kali Linux laboratory|
|**Authorization**|Intentionally vulnerable training application|

### 

##### **3.2 Out of Scope**

Testing was not performed against real world websites, third party systems, external infrastructure, unrelated hosts, or systems without authorization. Post exploitation activities, persistence, lateral movement, and attacks against external systems were not part of this assessment.









#### **4. Testing Methodology**



##### **4.1 Laboratory Setup**



Docker availability was verified using:

&#x09;**docker --version**

Docker was then configured and the Juice Shop container was started using:

&#x09;**sudo docker run --rm -p 3000:3000 bkimminich/juice-shop**



The application was accessed through:

&#x09;**http://127.0.0.1:3000**

![OWASP Juice Shop Application Interface](./assets/1.jpg)

### 

##### **4.2 Service Verification**



The local service was verified using:

&#x09;**ss -tulpn | grep 3000**



The HTTP service was tested using:

&#x09;**curl -I http://127.0.0.1:3000**



A targeted Nmap scan was performed against the authorized local service:

&#x09;**nmap -sV -p 3000 127.0.0.1**

### 

### 

##### **4.3 Web Traffic Interception**



Burp Suite was used to observe HTTP traffic between the browser and Juice Shop. The Burp Suite embedded browser was used to access the application. HTTP history was reviewed to identify endpoints and parameters. Burp Suite Repeater was used to reproduce and safely modify individual requests during validation.

![Burp Suite Traffic Interception](./assets/2.jpg)





##### **4.4 Vulnerability Identification**



Testing focused on authentication, authorization, input handling, search functionality, password recovery, file access, error handling, and HTTP security headers.





##### **4.5 Vulnerability Validation**



Each finding was validated by observing normal behavior, performing a controlled test against the local target, comparing the response, and collecting evidence.

## 

## 

#### **5. Tools Used**



|**Tool**|**Purpose**|
|-|-|
|**Kali Linux**|Security testing environment|
|**Docker**|Local deployment|
|OWASP Juice Shop|Intentionally vulnerable target|
|**Burp Suite**|HTTP interception and request analysis|
|**Burp Browser**|Application interaction|
|**Nmap**|Service identification|
|**cURL**|HTTP response and security header inspection|

## 

## 



#### **6. Reconnaissance**



The application was accessed locally through the browser and its HTTP traffic was inspected through Burp Suite. During initial browsing, application endpoints including authentication,
product, challenge, translation, administrative API, and basket functionality were observed.

![Application Endpoints Interception](./assets/3.jpg)

The login endpoint was identified as:

&#x09;**POST /rest/user/login**

The basket functionality was identified through requests such as:

&#x09;**GET /rest/basket/6**

![HTTP History Log Endpoint Identification](./assets/6.jpg)

The exposed FTP directory was identified at:

&#x09;**http://127.0.0.1:3000/ftp/**

## 

## 

#### **7. Vulnerability Summary**



|**ID**|**Vulnerability**|**Severity**|**Category**|**Status**|
|:-:|-|:-:|-|:-:|
|**V 01**|SQL Injection|**Critical**|Injection|Confirmed|
|**V 02**|DOM Based Cross Site Scripting|**High**|Client Side Injection|Confirmed|
|**V 03**|Broken Access Control and IDOR|**High**|Access Control|Confirmed|
|**V 04**|Sensitive Information Exposure|**Medium**|Information Disclosure|Confirmed|
|**V 05**|Verbose Error Disclosure|**Low**|Security Misconfiguration|Confirmed|
|**V 06**|Missing Content Security Policy Header|**Low**|Security Configuration|Confirmed|
|**V 07**|Weak Security Question and Insecure Password Recovery|**High**|Authentication|Confirmed|



## 

## 

#### **8. Detailed Vulnerability Findings**

##### 

##### **8.1 V 01 : SQL Injection**

###### **Description**

A SQL Injection vulnerability was identified in the Juice Shop authentication functionality. The login endpoint accepted manipulated input in the email parameter and returned a successful authentication response.



###### **Affected Endpoint**

&#x09;**POST /rest/user/login**

#### 

###### **Test Input**

&#x09;**' OR 1=1--**

The normal login request body was equivalent to:

&#x09;**{"email":"test@example.com","password":"test123"}**

![Normal Login Request Construction](./assets/7.jpg)

Observing normal behavior returned a 401 Unauthorized response:

![Baseline Failed Login Response (401 Unauthorized)](./assets/8.jpg)

#### 

###### **Evidence**

The manipulated request returned:

&#x09;**HTTP/1.1 200 OK**

The response included an authentication token. Juice Shop also reported that the Login Admin challenge had been successfully solved.

![SQL Injection Authentication Bypass Evidence](./assets/9.jpg)

#### 

###### **Impact**

Successful exploitation can allow authentication bypass and unauthorized access to application functionality.

#### 

###### **Severity**

&#x09;**Critical**

#### 

###### **Recommendation**

* Use parameterized queries or prepared statements.
* Implement strict server side input validation.
* Avoid dynamically constructing SQL statements from user supplied input.
* Use least privilege database accounts.









##### **8.2 V 02 : DOM Based XSS**



###### **Description**

A DOM Based Cross Site Scripting vulnerability was identified in the Juice Shop search functionality.

#### 

###### **Test Input**

&#x09;**`<iframe src="javascript:alert(`xss`)">`{=html}**

#### 

###### **Evidence**

The browser executed the JavaScript and displayed an alert containing:

&#x09;**xss**

Juice Shop also reported that the DOM XSS challenge had been successfully solved.

![DOM XSS Challenge Solved Notification](./assets/10.jpg)

#### 

###### **Impact**

Successful XSS may allow malicious JavaScript to execute in a victim's browser context and perform unauthorized client side actions.



###### **Severity**

&#x09;**High**

#### 

###### **Recommendation**



* Apply contextual output encoding.
* Avoid unsafe DOM manipulation.
* Validate and sanitize user controlled input.
* Implement a strong Content Security Policy as defense in depth.







##### **8.3 V 03 : Broken Access Control and IDOR**



###### **Description**

A Broken Access Control vulnerability was identified in the basket API. An authenticated user could change the basket identifier and retrieve another user's basket information.

#### 

###### **Affected Endpoint**

&#x09;**GET /rest/basket/{id}**

The authenticated user's basket was observed as:

&#x09;**GET /rest/basket/6**

![Legitimate Basket Request](./assets/4.jpg)

The request was then changed to:

&#x09;**GET /rest/basket/1**

#### 

###### **Evidence**

The modified request returned:

&#x09;**HTTP/1.1 200 OK**

The response contained:

&#x09;**"id": 1**

and:

&#x09;**"UserId": 1**

This demonstrated unauthorized access to another basket.

![IDOR Broken Access Control Evidence](./assets/5.jpg)





###### **Impact**

An attacker may access information belonging to other users by manipulating object identifiers.

#### 

###### **Severity**

&#x09;**High**

#### 

###### **Recommendation**



* Perform server side authorization checks for every object access.
* Verify that the authenticated user owns or is authorized to access the
requested basket.
* Use centralized authorization controls.

## 

## 

##### **8.4 V 04 : Sensitive Information Exposure**

#### 

###### **Description**

The application exposed an FTP style directory through:

&#x09;**http://127.0.0.1:3000/ftp/**

The directory listing revealed multiple files, including a confidential acquisition document.

![Exposed FTP Directory Listing](./assets/11.jpg)

#### 

###### **Evidence**

The directory exposed files including:

&#x09;**acquisitions.md**

&#x09;**package.json.bak**

&#x09;**package-lock.json.bak**

&#x09;**suspicious\_errors.yml**

&#x09;**incident-support.kdbx**

The acquisitions document was directly accessible without authentication
and contained a warning identifying the document as confidential.

![Confidential Acquisitions Document Exposure](./assets/12.jpg)

#### 

###### **Impact**

Public exposure of confidential files can disclose internal business information and provide attackers with useful reconnaissance data.

#### 

###### **Severity**

&#x09;**Medium**

#### 

###### **Recommendation**



* Remove confidential files from publicly accessible directories.
* Disable directory listing in production.
* Store sensitive files outside the web document root.
* Review backup files before deployment.







##### **8.5 V 05 : Verbose Error Disclosure**





###### **Description**

Verbose error information was observed when unsupported file types were requested from the exposed FTP functionality. The error response disclosed application and framework information.

#### 

###### **Evidence**



The error response exposed:

&#x09;**OWASP Juice Shop Express ^4.22.1**

and an internal path similar to:

&#x09;**/juice-shop/build/routes/fileServer.js**

The response also contained Express module paths and stack trace information.



###### **Impact**

Verbose errors can disclose framework versions, internal paths, and implementation details that assist attacker reconnaissance.



###### **Severity**

&#x09;**Low**



##### **Recommendation**



* Disable verbose errors and stack traces in production.
* Return generic error messages to users.
* Log detailed errors only on the server side.







##### **8.6 V 06 : Missing Content Security Policy Header**



###### **Description**



HTTP security headers were inspected using cURL. The response included:

&#x09;**X-Content-Type-Options: nosniff**

and:

&#x09;**X-Frame-Options: SAMEORIGIN**

However, no Content Security Policy header was observed.

## 

###### **Test Command**

&#x09;**curl -I http://127.0.0.1:3000**

#### 

###### **Evidence**



The response did not contain:

&#x09;**Content-Security-Policy**

This is classified as a security hardening issue rather than claiming that missing CSP independently proves exploitability.

#### 

###### **Impact**

CSP provides an additional defense in depth layer against certain client side attacks, including some XSS scenarios.

#### 

###### **Severity**

&#x09;**Low**

#### 

###### **Recommendation**



* Implement an appropriate Content Security Policy.
* Use a restrictive policy based on legitimate application resources.
* Avoid unsafe directives where possible.

## 

## 

##### **8.7 V 07 : Weak Security Question and Insecure Password Recovery**





##### **Description**

A weakness was identified in the password recovery mechanism for the Jim account. The recovery process relied on a security question whose answer could be discovered and used to complete the password reset.



###### **Test Request**

The reset request contained values equivalent to:

&#x09;**"email": "jim@juice.sh-op"**

&#x09;**"answer": "Samuel"**

&#x09;**"new": "123456"**

&#x09;**"repeat": "123456"**

![Password Reset Request Construction](./assets/13.jpg)

#### 

###### **Evidence**

The password reset request returned:

&#x09;**HTTP/1.1 200 OK**

The response returned the user's account information and showed an updated account timestamp. The response also contained a password hash. The hash is intentionally excluded from this report and must be redacted from any screenshots or public repositories.

![Successful Password Reset Response Evidence](./assets/14.jpg)

![Reset Jim Password Challenge Solved Notification](./assets/15.jpg)

#### 

###### **Impact**

Weak security questions can allow attackers to reset user passwords when answers can be guessed, researched, or discovered. Successful exploitation can result in account takeover.

#### 

###### **Severity**

&#x09;**High**



###### Recommendation



* Do not rely on security questions as the primary account recovery mechanism.
* Use secure, random, single use, time limited password reset tokens.
* Send reset links through verified recovery channels.
* Invalidate reset tokens after use.
* Apply rate limiting and monitoring to recovery attempts.







#### **9. Evidence Collection**



|**Finding**|**Evidence**|
|-|-|
|**V 01**|Burp Repeater SQL Injection request, successful authentication response, and Login Admin challenge confirmation|
|**V 02**|Browser JavaScript alert and Juice Shop DOM XSS challenge confirmation|
|**V 03**|Basket request demonstrating access to another basket|
|**V 04**|FTP directory listing and confidential acquisitions document|
|**V 05**|Verbose 403 error page containing framework and internal path information|
|**V 06**|cURL response showing absence of Content Security Policy|
|**V 07**|Successful password reset response|

Authentication tokens, password hashes, and other sensitive values must be redacted before screenshots are included in the final website or GitHub repository.

## 

## 

#### **10. Risk Assessment**



|**Severity**|**Number of Findings**|
|-|-|
|**Critical**|1|
|**High**|3|
|**Medium**|1|
|**Low**|2|
|**Total**|7|





The highest priority findings are SQL Injection, DOM Based XSS, Broken Access Control, and Weak Security Questions. SQL Injection presents the greatest immediate risk because authentication bypass was demonstrated. Broken Access Control presents a significant confidentiality risk because an authenticated user could access another user's basket.

The password recovery weakness presents a significant account takeover risk because the security question could be answered and used to reset the account password.









##### **11. Remediation Priority**



##### **Priority 1**

Remediate SQL Injection through parameterized database queries and secure input handling.

## 

##### **Priority 2**

Correct Broken Access Control by enforcing server side ownership and authorization checks for every basket request.

##### 

##### **Priority 3**

Replace weak security questions with secure token based password recovery.



##### **Priority 4**

Remediate DOM Based XSS using safe DOM handling, contextual output encoding, and input validation.

## 

##### **Priority 5**

Remove confidential files and directory listings from publicly accessible locations.



##### **Priority 6**

Disable verbose error information and internal stack traces.

## 

##### **Priority 7**

Implement a suitable Content Security Policy and continue reviewing HTTP security headers.







#### **12. Assessment Limitations**

The assessment was performed against a deliberately vulnerable local training application. The results represent the security posture of the configured Juice Shop instance and should not be interpreted as an assessment of a production environment.

The testing focused on selected beginner friendly vulnerabilities and did not attempt to identify every vulnerability present in the application. No testing was performed against unauthorized external systems.

## 

## 

#### **13. Conclusion**



The VAPT assessment of the locally deployed OWASP Juice Shop application identified seven security findings across authentication, authorization, input validation, client side security, information disclosure, error handling, and security configuration. The most serious issue was SQL Injection in the login functionality, which allowed authentication bypass and resulted in successful completion of the Juice Shop Login Admin challenge. DOM Based XSS was successfully demonstrated through the search
functionality.

Broken Access Control was confirmed by changing the basket identifier and accessing another user's basket. The assessment also identified exposure of confidential files through the FTP directory, verbose application error information, absence of a Content Security Policy header, and a weak password recovery mechanism based on a discoverable security question.

The findings demonstrate the importance of secure input handling, strong authentication and recovery mechanisms, server side authorization, secure file deployment, controlled error handling, and appropriate browser security policies. All identified issues should be addressed according to severity and business impact before similar functionality is deployed in a production environment.







#### **14. Final Finding Summary**



|**ID**|**Finding**|**Severity**|**Result**|
|-|-|-|-|
|**V 01**|SQL Injection|Critical|Authentication bypass confirmed|
|**V 02**|DOM Based Cross Site Scripting|High|JavaScript execution confirmed|
|**V 03**|Broken Access Control and IDOR|High|Unauthorized basket access confirmed|
|**V 04**|Sensitive Information Exposure|Medium|Confidential file publicly accessible|
|**V 05**|Verbose Error Disclosure|Low|Internal framework and path information exposed|
|**V 06**|Missing Content Security Policy|Low|Security hardening issue confirmed|
|**V 07**|Weak Security Question and Insecure Password Recovery|High|Password reset confirmed|





#### **15. Final Assessment Statement**



The assessment successfully demonstrated practical web application security testing against an intentionally vulnerable OWASP Juice Shop instance. The identified vulnerabilities were validated using controlled techniques and documented with supporting evidence. The resulting findings provide a technical foundation for the Project 6
VAPT Assessment Report Website.

