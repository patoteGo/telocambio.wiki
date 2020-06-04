Asumiendo que ya instalaron python

Instalar pipenv

`easy_install -U pipenv`

Instalar flask y sql alchemy

`pipenv install sqlalchemy flask-sqlalchemy`

para activar el virtual enviroment

`pipenv shell`

hay que instalar esto para que funcione las migraciones
pipenv install Flask-Migrate

hay que decirle cual es el archivo que va a usar flask
`
 export FLASK_APP=src/app.py
`

para inicializar la base de datos

`
flask db init
`


