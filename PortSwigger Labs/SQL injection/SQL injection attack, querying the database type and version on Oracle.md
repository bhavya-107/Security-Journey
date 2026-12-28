This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.

To solve the lab, display the database version string.

This challenge was a bit confusing for me. I don't have a history of working with databases so I didn't have any idea about version strings and UNION attacks.

I started with studying both about how UNION attacks work and also what queries can retrieve version of the database.

Upon reading the hint of the lab, i found out that I need DUAL table for this lab, another thing i didn't know about. So I studied that too.

Solution:

- I verified the SQL injection vulnerability by injecting `'` after the `category=Pets` in the URL.
- Then I figured out the number of columns in the table by intercepting the request and injecting the payload `'+UNION+SELECT+'fdgd','dgdf'+FROM+DUAL--`. I used it with one value and then two to figure out the table had two columns.
- Then I similarly injected the payload ``'+UNION+SELECT+BANNER,+NULL+FROM+v$version--`` by intercepting the request.

