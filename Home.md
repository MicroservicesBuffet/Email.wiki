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