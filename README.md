# CMSMailer

**Deprecated.** CMSMailer provides a compatibility layer for older CMS Made Simple modules that send email. It delegates mail operations to `cms_mailer`. It has no editor interface.

## Send a message from an existing module

Inside a CMSMS module method, obtain the CMSMailer instance and set the recipient, subject and message body. Replace the example address with the intended recipient.

```php
$mailer = $this->GetModuleInstance('CMSMailer');
$mailer->AddAddress('editor@example.org', 'Site editor');
$mailer->SetSubject('Article ready for review');
$mailer->IsHTML(true);
$mailer->SetBody('<p>An article is ready for review.</p>');
$mailer->SetAltBody('An article is ready for review.');
$sent = $mailer->Send();
```

## Reuse the mailer

Check the result of `Send()` before reporting success. Call `Reset()` before composing an independent message on the same instance so that recipients and message settings do not carry over. Set the new addresses and body after the reset.
