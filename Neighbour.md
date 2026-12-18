# TryHackMe: Neighbour

This room demonstrates web enumeration and an insecure direct object reference (IDOR) in a profile page. The screenshots below follow the investigation from discovering the web service to confirming access to the admin profile.

## 1. Enumerating the target

The Nmap scan finds SSH on port 22 and an Apache web server on port 80. Since the room centers on a web application, the HTTP service is the next place to investigate.

<img width="675" height="248" alt="Nmap scan showing SSH and HTTP services" src="https://github.com/user-attachments/assets/abdf8a09-339b-4699-a401-b549fe0c2e32" />

## 2. Inspecting the login page

The site presents a standard login form and points visitors toward a guest account. This gives us a low-privilege way to explore the application.

<img width="433" height="264" alt="Neighbour login page" src="https://github.com/user-attachments/assets/9adaea0d-e23a-447d-992f-effa4745218e" />

Viewing the page source reveals a developer comment containing the guest credentials and an explicit note about the admin account. This is a useful clue to keep in mind while exploring the authenticated pages.

<img width="686" height="225" alt="Login form source with a comment about the guest and admin accounts" src="https://github.com/user-attachments/assets/e37c4497-a26f-446b-879c-bd5bba098dbd" />

## 3. Exploring the guest profile

I use the guest account details shown in the source to sign in. The form accepts the guest username and password.

<img width="433" height="257" alt="Login form filled with the guest username" src="https://github.com/user-attachments/assets/c8c2276c-9964-450d-b091-6dda154562bb" />

After login, the profile URL includes `user=guest`. The page's warning not to view a neighbour's profile hints that profiles may be selected using this URL parameter.

<img width="872" height="120" alt="Guest profile page with user=guest in the URL" src="https://github.com/user-attachments/assets/117209cc-4ebe-4b68-a651-78eafc9f0c47" />

The guest page source also contains a comment suggesting that the admin account could be vulnerable. Together with the user parameter in the profile URL, this points to checking whether access controls are correctly enforced for other profiles.

<img width="675" height="285" alt="Guest profile source containing a comment about the admin account" src="https://github.com/user-attachments/assets/972e1184-4d6f-4a1a-a12d-5984c835d280" />

## 4. Confirming the access-control issue

Requesting the admin profile displays the room flag. This confirms that the profile identifier can be changed to access data belonging to another user, demonstrating the IDOR issue in this lab.

<img width="602" height="157" alt="Admin profile page displaying the room flag" src="https://github.com/user-attachments/assets/0b728daf-d262-4211-98e3-3512d6f28a4f" />