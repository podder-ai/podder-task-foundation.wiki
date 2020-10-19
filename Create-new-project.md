## Preparation

Podder task foundation requires python 3.6+ and virtualenv. So you need to install virtualenv in advance.

You can install virtual env with pip command.

```
pip install virtualenv
```

And also, it uses [Poetry ](https://python-poetry.org/) for package management. So you should also install poetry too.

```
pip install poetry
```

Next step is installing [Podder Task Cli](https://github.com/podder-ai/podder-task-cli) . This is a tool to create new project on your local machine.

```
pip install git+ssh://git@github.com/podder-ai/podder-task-cli.git
```

To check whether you could install Podder Task CLI  or not, you can run `podder` command.

```
podder --version
```

Once you have the version number in place, you're ready to create a new project.

## Create your new process

You can create  new project with the following command.

```
podder new [name]
```

This command generate the following files and directories on the current directory.

```
[name]
├── README.md
├── config
│     └── [name]
│            └── model.json
├── data
│     └── [name]
│            └── dummy_model.pth
├── input
│     └──[name]
├── manage.py
├── output
│     └── [name]
├── poetry.lock
├── processes
│     ├── __init__.py
│     └── [name]
│              ├── __init__.py
│              └── process.py
├── pyproject.toml
└── tests
    ├── __init__.py
    └── [name]
           ├── __init__.py
           └── test_process.py
```

`[name]`  will be replaced with the name you set on `podder new [name]` command

## Directory Structure

