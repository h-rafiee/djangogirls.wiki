## Deployment on [PythonAnyWhere](https://www.pythonanywhere.com)
1. Create a repository on `github`,`gitlab`,`bitbucket` , ... as **public** repository.
2. Deploy your project to your repo address
3. you need a `requirements.txt` files for install packages you need as mine `Django==2.1.4`,`mysqlclient==1.3.14` you maybe use PostgreSQL package `psycopg2` or anythings you need in your project. 
4. Signup in [pythonanywhere](https://www.pythonanywhere.com/pricing/) **_Create a Beginner account_**

![pythonanywhere begginer account](https://tutorial.djangogirls.org/en/deploy/images/pythonanywhere_beginner_account_button.png)

5. Create a Token API from `account` ( top blue bar ) and goes to token tab and **Create new API token**

![](https://tutorial.djangogirls.org/en/deploy/images/pythonanywhere_create_api_token.png)

6. Go to Consoles Click on `Bash` on New Console Section

![](https://tutorial.djangogirls.org/en/deploy/images/pythonanywhere_bash_console.png)

7. on pythonanywhere bash please install this package with below code
```
pip3.7 install --user pythonanywhere
```
8. after installation deploy your project
```
pa_autoconfigure_django.py https://github.com/<your-github-username>/my-first-blog.git
```
9. **OK** close bash go to Database and create a Database

![](http://s8.picofile.com/file/8345512318/screen2.png)

10. Now go to Web and you see a vertualenv as console click on that and that will start console again as your project

![](http://s8.picofile.com/file/8345512892/screen3.png)

11. change your project/settings.py to connect with your databases connection , then use `python3.7 migrate.py migrate` , and you can create **superuser**
12. DONE
13. [Visit Here Mine Deployment](http://hrafiee91.pythonanywhere.com)
