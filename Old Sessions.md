# Old Sessions
by David Gaviria  
category: Web Exploitation  

Proper session timeout controls are critical for securing user accounts. If a user logs in on a public or shared computer but doesn’t explicitly log out (instead simply closing the browser tab), and session expiration dates are misconfigured, the **session may remain active indefinitely.**
  
This then allows an attacker using the same browser later to access the user’s account without needing credentials, exploiting the fact that sessions never expire and remain authenticated.
  
Your friend tells you to check out a new social media platform he built a few years ago. Although its still under development, he said the site is almost complete. He also mentioned that he hates constantly logging into sites, and so has made his page that 'once you login, you never have to log-out again'!

## Go through
1. The first thing we could do is register an account and login to the website first.
2. After we access the web page, through the comment we know that there are strange page at ``/sessions``
3. So we could insert ``/sessions`` into our url like ``http://dolphin-cove.picoctf.net:port_number/sessions``
  
Result:
```
1) session:V49gCun5eL9x29IU5ZviNxBoUAAKCD4tItkNixRZJxY, {'_permanent': True, 'key': 'admin'}

2) session:rW5FsG_G4GkDtbA7XSgr1F0BTlvC2_-Wax6y3ijtPWI, {'_permanent': True, 'key': 'Soda'}
```
4. The ``/sessions`` page contain my session and admin session, so I copy the session of admin
5. Now I need to find a way to use admin session to login
6. Thus, I have to do cookie tampering with Developers Tools
7. Open Developers Tools > Application > Cookies
8. At this page, there show the cookies used by this website and the value of session was shown
9. After I replace the original value of session  with admin session and back to the main page of the website
10. I successfully login to admin account and the flag was shown

# Wrong action !!
After I get the admin session when my first try, I make a new cookie and paste the admin session into the value.  
This will cause the session belong to my user instead of login to the admin page.  
If make this mistake, just restart the website and do it again.

# Other ways
- Burp Suite
- Session hijacking
