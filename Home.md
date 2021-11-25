# Diary56x wiki

## Development setup

### Before you start

First of all, you need to install some tools:

- [Python](https://python.org/downloads/)
- [Poetry](https://python-poetry.org)
- [VSCode](https://code.visualstudio.com) (recommended editor)
- [Yarn](https://yarnpkg.com)

Then you can clone the repository and move on to next steps.

![alt](images/1.png)

### Recommended VSCode plugins

As long as we don't use IDE, we need some tools for
intellisence and syntax highlighting.

Backend:

- [Django](https://marketplace.visualstudio.com/items?itemName=batisteo.vscode-django)
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

Frontend:

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)

### Installing dependencies

Let's pretend you've just cloned the repo and are located in a root folder.

```bash
# Install python dependencies
poetry install

cd diary56x

# Django
poetry run python manage.py makemigrations
poetry run python manage.py migrate

# You'll be asked to provide some data
# like your email, name, etc.
# Use 0 for account_type.
poetry run python manage.py createsuperuser
```

![alt](images/2.png)
![alt](images/4.png)
![alt](images/5.png)

Then you need to install dependencies for frontend.

```bash
cd frontend

# Install NPM packages
yarn
```

![alt](images/3.png)

### Server setup

Start from the root folder:

```bash
cd diary56x

# Django server
poetry run python manage.py runserver
```

![alt](images/6.png)

Open up a new terminal, move to the root folder.

```bash
cd diary56x/frontend

# Vue server
yarn serve
```

### VSCode configuration

#### Frontend

If you work on frontend, it's recommended to open ``frontend`` folder in VSCode. If you open the root
folder of the project, Vetur extension doesn't work properly.

Recommended VSCode ``settings.json``:

```json
{
    "vetur.validation.interpolation": true,
    "vetur.experimental.templateInterpolationService": true
}
```

#### Backend

Recommended VSCode ``settings.json``:

```json
{
  "files.watcherExclude": {
    "**/.git/objects/**": true,
    "**/.git/subtree-cache/**": true,
    "**/node_modules/*/**": true,
    "**/.hg/store/**": true
  },
  "files.exclude": {
    "**/.git": true,
    "**/.svn": true,
    "**/.hg": true,
    "**/CVS": true,
    "**/.DS_Store": true,
    "**/Thumbs.db": true,
    ".venv": true,
    "**/__pycache__": true,
    ".idea": true
  },
  "python.pythonPath": ".venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.lintOnSave": true,
  "python.linting.flake8Enabled": true,
  "python.formatting.provider": "black",
  "python.sortImports.args": ["-rc", "--atomic"],
  "[python]": {
    "editor.codeActionsOnSave": {
      "source.organizeImports": true
    }
  },
  "files.associations": {
    "**/templates/*.html": "django-html"
  },
  "emmet.includeLanguages": {
    "django-html": "html"
  },
}
```
