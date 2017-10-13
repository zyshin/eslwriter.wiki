1. Write and format the (bilingual) email properly

2. Send emails in Django's interactive console `python manage.py shell`

```
from .scripts.send_mails import send_emails
from django.contrib.auth.models import User

title = u''
text = u''  # replace '\n' with '\\n' in Sublime
html = u''  # copy from raw view in mail host's web client
emails = [user.email for user in User.objects.filter(is_active=True, is_staff=False).only('email')]

send_emails(title, text, html, emails, interval=1)  # send 1 email per second
```

_Mail host limits sending frequency. Can also use its web client to manually send to multiple receivers separately at one time._