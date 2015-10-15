GMail has TLS login blocked by default for new accounts and every now and then they switch it off on some old accounts also. To be able to send mail using GMail from PellMon you might have to activate 'allow less secure apps' in the gmail settings. [https://support.google.com/accounts/answer/6010255?hl=en](https://support.google.com/accounts/answer/6010255?hl=en)

sample settings for gmail:

    [email]
    server=smtp.gmail.com:587
    username=xxxxx@gmail.com
    password=yyyyy
    from=zzzzz@mail.com
    to=aaaaa@gmail.com
    subject=PellMon status
    conditions=alarm