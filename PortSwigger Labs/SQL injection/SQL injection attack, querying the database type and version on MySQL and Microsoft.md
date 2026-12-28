This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.

To solve the lab, display the database version string.

Okay so this one was a bit easier that the previous one because now i understood UNION attacks.

Solution:

- First I verified SQLi vulnerability by injecting `'` in the category parameter in the URL.
- Then I figured out the number of columns in the table using `'+UNION+SELECT+NULL,NULL--+` (NOTE: I didn't know mysql needs a empty character after `--` or I had to use `#`. So I used `--+`)
- Since the table had two columns, I injected the payload ``'+UNION+SELECT+@@version,+NULL--+`` by intercepting the request using Burp.