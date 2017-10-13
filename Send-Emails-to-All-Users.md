`python manage.py shell`

```
from .scripts.send_mails import send_emails

title = u''
text = u''
html = u''
emails = []
send_emails(title, text, html, emails, interval=1)
```