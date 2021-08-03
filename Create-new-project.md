## Summary

Poddet task foundation provides a CLI tool named "[Podder Task Cli](https://github.com/podder-ai/podder-task-cli)".  This is a tool to create a new project on your local machine. You can create a new project template with this CLI.

## Preparation

Podder task foundation requires python 3.6.2 + and pyenv/virtualenv. So you need to install virtualenv and pyenv in advance.

You can install virtual env with pip command.

```
pip install virtualenv
```

Then you need to install pyenv. See the official repository to install: [https://github.com/pyenv/pyenv](https://github.com/pyenv/pyenv). Basically you may need to git clone pyenv repository and add path ( installment process depends on the environment you are using ).

```
git clone git://github.com/yyuu/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
echo 'eval "$(pyenv init --path)"' >> ~/.profile
```

Then, you may set your required python version to local.

```
pyenv install 3.9.6
pyenv local 3.9.6
```

And also, it uses [Poetry ](https://python-poetry.org/) for package management. So you also need to install poetry too.

```
pip install poetry
```

Next step is installing [Podder Task Cli](https://github.com/podder-ai/podder-task-cli).

```
pip install git+ssh://git@github.com/podder-ai/podder-task-cli.git
```

To check whether you could install Podder Task CLI  or not, you can run the `podder` command.

```
podder --version
```

Once you have the version number in place, you're ready to create a new project.

## Create your new process

You can create a new project with the following command.

```
podder new [name]
```

This command generates the following files and directories on the current directory.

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

`[name]`  will be replaced with the name you set on the `podder new [name]` command

## Directory Structure
###  `processes/[name]`

This is the place to put your code. The entry point is always `process.py`. You need to inherit  `podder_task_foundation.Process` and override the following 2 methods.

```python
def initialize(self, context: Context) -> None:
    # Initializing
    # System call this method only once when the initialization process

def execute(self, input_payload: Payload, output_payload: Payload, context: Context):
    # Actual process execution code
```

### `config/[name]`

This is the place to put configuration data for your code.

You can put JSON / YAML / TOML files which include any of configuration information such as parameters for the process, name of model/data files.

For instance, you can put `model.json`  include the following JSON data.

```json
{
    "name": "yourmodel.pth",
	  "parameters": {
        "paramA": 123,
		  "paramB": "test",
    }
}
```

Then you can access with `context` object which is passed as a parameter to `initialize` and `execute` methods.

```python
# You can get "yourmodel.pth"
model_name = context.config.get(“model.name”)
# You can get dict ( ["paramA":123, "paramB":"test"] )
parameters = context.config.get(“model.parameters”)
# You can get 123
parameters = context.config.get(“model.parameters.paramA”)
```

### `data/[name]`

This is the place to put all your data files ( model files, text data… ) which you want to use inside your module.

For instance, you use PyTorch and need to load `yourmodel.pth` to execute the module, you can write it as follows.

```python
self._model = TheModelClass()
model_path = context.file.get_data_file(context.config.get("model.name"))
self._model.load_state_dict(torch.load(model_path))
```

Don’t forget to load your model on the `initialize` method, ( and load to instance property such as `self._model`.  Do not load model on the `execute` method to load model only once at the initialization process.

