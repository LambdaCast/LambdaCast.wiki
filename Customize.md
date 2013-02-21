LambdaCast uses Twitter Bootstrap for its HTML and CSS. If you want LambdaCast to look like your corporate identity tells you, you should use [http://www.boottheme.com](BootTheme).
Just go to the generator, enter the URL of your (or another) LambdaCast installation and customize your look like you want it. After you are done click CSS on the upper right. Copy the CSS to a new file in your LambdaCast/lambdaproject/static/bootstrap/css folder. Maybe you should name it bootstrap-mystyle.css but Im not telling you to ;)
Now you need to run the collectstatic command:

```bash
cd your/path/to/LambdaCast
source .venv/bin/activate
python manage.py collectstatic
```

Now you just need to edit the base.html file in LambdaCast/templates and change the css file in the <head> section.