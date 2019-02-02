for configuring all setting or any thing else that you don't want to share with other people you must set it in a config file
like:
your email setting
your email sender method and password
all secret keys that you put it into use
or other thing like above

with decouple package you can create (.env) file and put all of the into it
for example in our project you must set:
```
GOOGLE_RECAPTCHA_SECRET_KEY = '_____'
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY ='_____'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = '_____'
EMAIL_HOST_USER = '______'
EMAIL_HOST_PASSWORD = '____'
SECRET_KEY= '____'
```