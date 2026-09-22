# Welcome to the django-fast-modeladmin wiki!

A faster way to customize your django admin. fast.

# Installation
```
pip install django-fast-modeladmin
```

# Getting started

Add fast_modeladmin to INSTALLED_APPS:
```python
# settings.py
INSTALLED_APPS = [
    ...,
    'fast_modeladmin'
]

...

FAST_MODELADMIN = (...)
```

Add your first model:
```
FAST_MODELADMIN = ({'model': 'app_name.mode_name'},)
```

Or register all:

```
FAST_MODELADMIN_REGISTER_ALL = True
```

Or both (with adding specific configuration to a specific model)

# Support in the future
django-fast-modeladmin will continue to add support for more options for the modeladmin, fixes and improvements for simpler and easier usage.\
We hope you continue to enjoy django-fast-modeladmin and all of it's features!