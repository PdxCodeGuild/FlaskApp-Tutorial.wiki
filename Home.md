## Getting Started

To begin the FlaskApp Tutorial you will need to install [Docker](https://www.docker.com/community-edition).  Then create a new project folder, and add the four files described in [Commit-v0.1](/PdxCodeGuild/FlaskApp-Tutorial/wiki/Commit-v0.1).  Finally, from the root of your new project issue the following shell command:

```
docker-compose up --build
```

When it's working, pointing your browser at [http://localhost:5000](http://localhost:5000) will return the message `Hello FlaskApp`.

You can browse the code files on [github.com](/PdxCodeGuild/FlaskApp-Tutorial), of course, but you can also download the source code, for instance to more easily compare your version of the application with the original.
```
git clone https://github.com/PdxCodeGuild/FlaskApp-Tutorial.git flaskapp_orig
cd flaskapp_orig
git checkout v0.1
cd ..
diff -rq flaskapp_new flaskapp_orig
```

Tutorial Sections and Branches are listed with brief descriptions in the [Table of Contents](/PdxCodeGuild/FlaskApp-Tutorial/wiki/TOC).  They are also listed at the right for quick access as you move between versions.


## References
* Books
    * [_Flask Web Development_](http://shop.oreilly.com/product/0636920031116.do) by Miguel Grinberg. O'Reilly Media, 2014. ISBN: 9781449372620
* Components 
    * [Flask](http://flask.pocoo.org/)
    * [Werkzeug](http://werkzeug.pocoo.org/)
    * [Jinja2](http://jinja.pocoo.org/)
    * [Flask Extensions](http://flask.pocoo.org/extensions/)
    * [Flask-Bootstrap](https://pythonhosted.org/Flask-Bootstrap/)
    * [Bootstrap](https://getbootstrap.com/docs/3.3/)
    * [Flask-HTTPAuth](https://flask-httpauth.readthedocs.io/)
    * [Flask-Login](https://flask-login.readthedocs.io/)
    * [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org/)
    * [SQLAlchemy](http://www.sqlalchemy.org/)
    * [Flask-WTForms](https://flask-wtf.readthedocs.io/)
    * [WTForms](https://wtforms.readthedocs.io/)
* General
    * [Docker](https://docs.docker.com/)
    * [Gunicorn](http://docs.gunicorn.org/)
    * [MySQL](https://dev.mysql.com/doc/refman/5.7/en/)
    * [MySQL Connector/Python Developer Guide](https://dev.mysql.com/doc/connector-python/en/)
    * [The Python Language Reference](https://docs.python.org/3.7/reference/index.html)
    * [Python Tips](http://book.pythontips.com/)

***
FlaskApp Tutorial | 
[Table of Contents](/PdxCodeGuild/FlaskApp-Tutorial/wiki/TOC)
