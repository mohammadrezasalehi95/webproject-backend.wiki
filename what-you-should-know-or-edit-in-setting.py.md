# ALLOWED_HOSTS

you must add all of your host you want have permission to requesting to your website

and our #default is
```
ALLOWED_HOSTS = ["192.168.1.6", "localhost", "0.0.0.0", "127.0.0.1", "192.168.205.99"]
```

#LOGGING
if you want to change log system you must change our logging setting
for more detail go to [LOGGING](https://docs.djangoproject.com/en/2.1/topics/logging/)`
and our #default is
```
LOGGING = {
    'disable_existing_loggers': False,
    'version': 1,
    'handlers': {'console': {'class': 'logging.StreamHandler', 'level': 'INFO', }, },
    'loggers': {'': {'handlers': ['console'], 'level': 'DEBUG', 'propagate': False, }, 'django.db': {}, },
}

```