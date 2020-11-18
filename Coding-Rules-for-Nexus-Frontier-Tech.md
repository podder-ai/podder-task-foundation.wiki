## Project Level Rules 

### Use `poetry` to manage the packages.

[Poetry](https://python-poetry.org/) is a package manager which you can use for managing python PyPI packages instead of `pip` command.

If you already using `PodderTaskFoundation`,  your project uses Poetry already.

When you want to add a package,  you should use the `poetry add` command instead of `pip install`.

```bash
poetry add opencv-python
```

### Use `isort` and `yapf` to clean up your code before you commit it to git repo.

`isort` and `yapf` are the tool for formatting your code.

```bash
poetry run yapf -i -r processes
poetry run isort -rc processes
```

### Use Config to make everything configurable

Podder Task Foundation provides for handling config files better. You should every parameter in your model configurable. Never use magic numbers in your code. And use meaningful names for config keys.

### Put `__init__.py` on every directory to make them as Python modules

When you put `__init__.py` in a directory, Python recognizes the directory as a package. Although you can execute the code in the directory without `__init__.py`, you must put the `__init__.py` in each directory to indicate explicitly that the directory is a package.

Also, `__init__.py` should list externally-referenced modules, and `__all__` should be able to refer to them collectively using *.

This allows developers to explicitly indicate which modules they want to reveal to externally and which they don’t. And it makes your package to have better maintenanceability.

```python
from .something import Something
from .awesome_model import AwesomeModel

__all__ = ['Something','AwesomeModel']
```


## Naming conventions

### Don’t use abbreviation for any names ( Class name, Function name, 

For example, you should not use `img`, use `image`. You also should not use `cnt`, use `count`. Never use any of abbreviation form even if you think it is enough common. You must use English words for all the name in the code. And use spell checker to avoid mis-spelling.

### Use underscore prefix for private properties and methods

If your class has private properties and methods, you need to use underscore prefix to indicate it is “private”.

```python
class YourClass(object):
	def __init__(self):
		self._your_private_property = 0

  def _your_private_method(self)
```

### Never shadow built-in name

You should not shadow any of built-in names such as `object` or `str`. When you want to use the name, you should use underscore prefix .

```python
object = YourObject()  # Don't
_object = YourObject()
```

### Use snake case for all the names except for Class name

File name, package name, variable name, function name, etc. must be a snake_case. For class names, you need to use TitleCase.

```
snake_case_name = YourClass(your_argument="test")
```


## Coding rules
### Use type hint for all arguments, return value and variables.

Use [Type Hint](https://docs.python.org/3.6/library/typing.html) for all function arguments, return values, and properties and variables.

```python
class TemporaryDirectory(object):
    def __init__(self, config: Config, base_path=Optional[Path]):
        self._config: Config = config
        self._base_path: Path = base_path or Path(
            self._config.get('file.temporary_directory', default=None))

        self._temporary_directory_object = tempfile.TemporaryDirectory(dir=self._base_path)
        self._temporary_directory = Path(self._temporary_directory_object.name)

    def get(self, name: str) -> Path:
        return self._base_path.joinpath(name)
```

It may help you because IDE can know the types of each variables and let you know if you try to use wrong type.

### Never use `print`, use logger instead.

Use `logging.Logger`.  `PodderTaskFoundation` provides `context.logger` 

### Use read only property if it is necessary to update from outside.

If you don't need to change the property externally, make the actual data a private property and define a read-only property, as shown below.

```python
class YourClass(object):
    def __init__(self, name: str):
		  self._name = name

    @property
    def name(self) -> str:
        return self._name
```


### Don’t define functions directory to the module, use Class

One file should include only one class which has title case version of the file name.

If filename is `file_manager.py`,  it must include only one class named `FileManager`

### Don’t use alias name for abbreviation

You don’t use module alias only for abbreviation such as `np` for `numpy`.

You should not do:
```python
import numpy as np
import pandas as pd
```

You should do:
```python
import numpy
import pandas

data = numpy.array([1, 2, 3])
```

### All files must be shorter than 200 lines

Ideally, it should be no more than 100 lines. If it is more than that, the file(class)  should be divided by responsibilities.

