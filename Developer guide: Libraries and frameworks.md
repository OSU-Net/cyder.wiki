### Core
- [Django](https://www.djangoproject.com/) is a web framework with an ORM and a form generator.
- [Django REST framework](http://www.django-rest-framework.org/) is the library behind the Cyder REST API.

### Web

##### Serverside
- [Sass](http://sass-lang.com/) compiles Sass source files into CSS. Sass has some handy features that CSS doesn't.
- [Jinja2](http://jinja.pocoo.org/docs/dev/) compiles Jinja2 templates into HTML. Features of the Jinja2 template language include HTML escaping, macros, Python object attribute access, and an extensible collection of text filters.
- [Jingo](https://jingo.readthedocs.org/en/latest/) is a bridge between Django and Jinja2.
- [`jingo-minify`](https://github.com/jsocol/jingo-minify) primarily serves to minify CSS and JS. It also invokes Sass for us. A more informative description would be useful.

##### Clientside
- [jQuery](http://jquery.com/) is a JS library that simplifies common tasks and provides lots of polyfills.
- [EditableGrid](http://editablegrid.net/en) makes HTML tables editable.

### Database
- [South](http://south.aeracode.org/) is a database migration library. It can automatically generate bi-directional schema migration scripts and allows us to move forward and backward in Cyder's schema history. (Data migrations are also supported but we don't use them very much.)

### Development
- [`nose`](http://nose.readthedocs.org/en/latest/index.html) is a test framework for Python. It provides test discovery and a few other things. (As far as I know, we don't use any `nose` features that aren't supported by something in the CPython standard library.)
- [`django-nose`](https://github.com/django-nose/django-nose) provides Django integration for `nose`.