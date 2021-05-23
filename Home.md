Advantages (beyond its architectural purity):
* have a single place to change if something changes in the email environment. 
* shared email templates
* can use multiple email providers and hide complexity of dealing with them

Disadvantage: 
a single point of failure, if the mail service  goes down for any reason, you can no longer send email at all from anywhere. Running multiple instances and load balancers to direct traffic between them can in part alleviate that risk, at the cost of higher complexity.

### API:

This API should only accept **_POST_** http request with below parameters in body:

Explanation (all are required):

- `to`: List of emails of destiny
- `subject`: Subject of email
- `content_type`: Content type of email that it can be **_text/plain_** or **_text/html_**
- `body`: Content of email

Example of request to send a email:

```json
{
  "to": ["example_1@example.com", "example_2@example.com"],
  "subject": "Hi all",
  "content_type": "text/html",
  "body": "<h1>This is the body of my Email in HTML format</h1>"
}
```