ChaHub can provide oauth to verified applications.

Creating OAuth application
==========================

1) You must be logged in as an admin.

2) Navigate to the OAuth application management page:

<img src="https://user-images.githubusercontent.com/2185159/79189381-75bcc400-7dd6-11ea-8dd2-9a7d0205a0ef.png" height="250">

or by URL: https://chahub.org/oauth/applications/

3) Fill in the form with the appropriate settings for your client implementation of OAuth.


<img src="https://user-images.githubusercontent.com/2185159/79189470-ac92da00-7dd6-11ea-8b89-a1d61288285e.png" height="250">


Django client implementation
============================

For example, if you were making a client in Django that needed to authorize with Chahub, you could use [`social-app-django`](https://github.com/python-social-auth/social-app-django)

```bash
$ pip install social-auth-app-django
```


