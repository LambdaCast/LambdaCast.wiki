LambdaCast uses Twitter Bootstrap for its HTML and CSS. If you want LambdaCast to look like your corporate identity, you can just create a new css file (like bootstrap-mystyle.css) in LambdaCast/lambdaproject/static/bootstrap/css folder. 

If you want just a fresh new unbootstrappy look, you can download one of these at [http://bootswatch.com/](http://bootswatch.com/) and also put it in a new css file like said before.

Now you need to run the collectstatic command:

```bash
cd your/path/to/LambdaCast
source .venv/bin/activate
python manage.py collectstatic
```

Now you just need to edit the base.html file in LambdaCast/templates and change the css file in the <head> section.

**Debugging for sending mails**
If you are debugging comments and sending mails, then you should use the debugging mail server to check if emails got send.

```bash
python -m smtpd -n -c DebuggingServer localhost:1025
```