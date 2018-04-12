## FlaskApp Tutorial

This tutorial was developed with the support of the [PDX Code Guild](https://pdxcodeguild.com) as a seminar project within the Advanced Portfolio program, for the session which began January 2018. The class offers students an opportunity to design and implement programming projects that stretch their current abilities and add important skills to their resumes.  Students are encouraged to solve new problems with familiar technologies and/or to solve classic problems with new technologies. They're asked to research something new, and are guided in the implementation of a final portfolio piece that leverages that new ability.  In short, they're challenged to demonstrate their ability to organize their work and learn in a collaborative, technical setting.

Given the seminar format of the class, I felt it was important to follow the course format myself, along with the students.  Given the Code Guild's other courses, I also felt it was important to delve into Python.  I knew very little about Python at the beginning.  I've known there is a large ecosystem of Python-based development across multiple domains, but I didn't know which frameworks and libraries were most common or popular. Researching Pythonic solutions in the web domain led me more or less directly to [Flask](http://flask.pocoo.org).

Like Django, which is taught in the Code Guild's introductory course, Flask is a common framework for full-stack web development.  Unlike Django, however, Flask is a micro-framework.  As demonstrated in the tutorial, a minimal Flask application can be launched with minimal dependencies very quickly.  Dependencies are introduced only as needed, for instance when importing [Flask Extensions](http://flask.pocoo.org/extensions/).  This is ideal for developing lean applications, and ideal for learning the details of required components.

The initial project requirements then were fairly simple.  First, create a robust, containerized, web accessible, Flask development environment. Second, manage a minimum of two modular, related data objects with CRUD operations for all fields.  [MySQL](https://dev.mysql.com/doc/refman/5.7/en/) was selected for the storage layer, and [Boostrap](https://getbootstrap.com/docs/3.3/) with [JQuery](http://jquery.com) was selected for the presentation layer.  As a challenge while following the tutorial, you could substitute [PostgreSQL](https://www.postgresql.org) or [Mongo](https://docs.mongodb.com/manual/) for the database, or drop Bootstrap for a different materialized CSS framework.

To begin, you will need to install [Docker](https://docs.docker.com/install/).  Then, in a new folder, create the four files described in [Commit-v0.1](/PdxCodeGuild/20180406-FlaskApp/wiki/Commit-v0.1).  Finally, from the root of your new project issue the following shell command:

```
docker-compose up --build
```

Tutorial sections are listed at the right for quick access.  Sections and branches are also listed with brief descriptions in the [Table of Contents](/PdxCodeGuild/20180406-FlaskApp/wiki/TOC).