####                                    **How login actually work:**



**Open website:** first of all i can write a URL of website to open this like i can write www.learnhub.com. This can go to DNS server because the server does not understand domain names. The DNS server matches the name and gives an IP address. The browser then uses this IP to send a request to the server. Server can accept the request and gave the website but then i can open a login page and then send the request again like that www.learnhub.com/signup or anything else now the browser does not need to contact the DNS server again to get the IP address because it can store the address in the cache memory and send it to the server. server can see the backend GET signup page request and send an HTML,CSS and JS file browser can see the html file and design it using CSS and then gave the page to the user. User can signup on it by giving their credentials and send it to server. Server can store it in the data base and now when user can login to that page browser can send request of login by giving username and password server can match the credentials with the data in the data base if it can match with that then server can generate JWT token that contains a header, payload, and signature and send it to the browser. The browser can save this in cookies or memory so now whenever user can send any message or request also attach that token by which server can take it as an authenticated person and allow him to send or receive any thing from that website or app



**Refresh the page:** when user refresh the page it can send that token to the server due to which server can recognized it as an authenticated and not logout to that site or app

**Logout:**

When we can logout to that browser can delete the information stored in cookies like token or session id and server can also use already used For stateless JWT, the server does not need to delete anything. If sessions are used, the server can delete the session ID stored in the database as login information.



####                                 **HTTP(hyper text transfer protocol):**



http is a set of rules and regulation that can be used between web server and browser. for example: if i can send a request to the server this request can be go to server using http protocol This means HTTP can contain metadata, such as request headers (from client) containing the request line like POST /login HTTP, and request header like content type, cookies etc and request payloads like user actual data username and password and response header file(from server), representation headers(encoding/compression) and payload headers(data)



####                                     **Statelessness:**

&nbsp;

in statelessness server can work independently there is no need to store or remember data to server. for example in the JWT server can just make a token and send it to browser and browser can send that token with every request by which server can recognized him. Server doesn't need to store credentials or sessions etc. if there are multiple servers any server can handle the user by verifying that token.

\*\***Request**:\*\* that a client can send to server using request line like Get/login/http , and request header that contain the file type or cookies , and request payload that contain the actual body of request like username or password

**Response:** response should be given by the server that can also contain same like the request if we want web access then all this should be happen through the http protocol.

####                                        **Cookies:**



cookies are some type of files that are present in the cache of our browser and can take our information . these cookies are actually come from the websites that we can open or visit. actually what should these can do? and also store my login information when i can close this and reopen after week this site can remember me by knowing my information from cookies and also gave me only that things to which my focus is greater this is helpful and timesaving because now i can't need to find that i want website already recognized me and also provide that i want. We called this type of cookies first party cookies. There are also third party cookies that can stole our private information and use for their own use. these cookies can be enter if we can open any site and enable cookies then these can be enter this can be depend on sites some can show pop up of enable some may not and all the information in cookies is also not encrypted. If u want to stop cookies go in to the setting of your browser and there's an option of block all cookies disable this.



####                                         **Session:**



when we can send our credentials to the server then it can make a session id and store it in data base and send it to browser in cookies . now when the user can send message to that server also attach that session address by which server can take him as an authenticated person. session is only on server side user just have session id.

####                                     **Authentication:**



authentication(who are you?):in authentication we can prove that we are authenticated person by giving our credentials to that. for example i can open a Facebook and in the beginning i need to login first in this i can gave my credentials to prove authenticity that i am the right person to gave acess to that app or site.

#### &nbsp;                                    **Authorization:**



in authorization we can use what we need to do means what's you access on which resources you can use and which you cant use. for example in Facebook i can see only my information and i also see some others uploaded things like pages or links but not able to write it or delete it because the Facebook server cannot give me access. Only the person who owns the content is authorized to delete or edit it   

&nbsp;                               

#### &nbsp;                                     **Frontend:**



frontend is that part of site that a client can see and use it for example in a website everything like pictures buttons or anything other texts are frontend that we can see

#### &nbsp;                                      **Backend:**



The backend is the part of the website where logic is present. It handles how things actually work and stores data securely. for example when i can login my all info go to database this logic is present in the backend that a server cant see this actually actions that are performed in the site



####                                        **Hashing:**



Hashing is a one-way process that converts data into a fixed-length string. It is not encryption and cannot be reversed. that can contain a string of key like values that no one can understand it. No one can decrypt it and it's encryption is different for every password. for example when we can gave password in credentials it can go to server in hashed form even server didn't know the password but only the hash value. it can protect from the attacker who is waiting for stealing a password

#### &nbsp;                         **why passwords are not in plain text?**



If passwords are stored in plain text, anyone can know the password as we know that nothing is secured on the internet so anyone can see and use our passwords. for example when someone get access to the database he can know our password because it is stored in plain text if it should store in ciper text or in hashed value no one can understand our password.



#### &nbsp;                    **Why the browser never talks directly to the database?**



because it can be a security risk. Browser can work on the user's advice whatever user can says it can does If the user could access the database directly, attackers could steal credentials and misuse them. That is why the browser never talks directly to the database.                                    



#### &nbsp;                                    **SQL \& Non-SQL:**



actually both are database that can store data they may store data in sequential or in non sequential.SQL stores data in structured tables with rows and columns. Tables can be linked together through relationships. For example, MySQL is an SQL database

NoSQL databases store data in a flexible format, such as documents or key-value pairs. For example, MongoDB is a NoSQL database.

#### &nbsp;                                  **Failure thinking:**



think about solution or planning about what should i can do if the system should be crashed or anything else should be. In this design an unworkable software and then find the solution to make it workable. In a failure thinking developer can always develop a software by keeping in mind that user may give unexpected input and he knows what he can do when user can send him or user can type that input because input is dependent on user not system.So, a person who develops software while keeping in mind what to do if it does not work as expected, and who knows the solution to such problems, is considered a good developer.

#### &nbsp;                                    **Self analysis:**



The thing that surprised me the most was cookies, because I had never really thought deeply about them before. I used to consider cookies as something unauthenticated and not very important. Later, I learned that there are things called first-party cookies, and that completely changed my understanding of how authentication and sessions actually work. Another thing that shocked me was realizing that databases do not store our actual email passwords. Instead, they store sessions, and the session ID is kept on the user’s side. Before this, I believed that login credentials were directly stored and reused, but understanding session-based authentication made me see how systems protect user identity more securely.

The third thing that really stood out to me was failure thinking. I found it very interesting and eye-opening. I did not know that there is an entirely different way of thinking where a developer actively plans for situations in which the system or the user does something unexpected. Learning that I can think in advance about what actions to take if the system behaves differently than expected completely changed how I look at software design.

Overall, discovering these concepts was exciting and motivating. They helped me understand that software development is not just about making things work, but about thinking deeply about how systems behave in real-world conditions.

These topics helped me realize that real engineering starts where assumptions end.

