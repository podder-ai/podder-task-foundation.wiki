## How to output your log

`Context` object provides `logger` property to use Python native logger which already set up for you.

```python
def execute(self, input_payload: Payload, output_payload: Payload, context: Context):
    context.logger.info("any log information")
```

Log messages will be printed on the standard output if you are using a command-line interface.

```bash
% poetry run python manage.py ibba_prepoc -i test1.pdf -o test1_output.yaml
[2020-10-21 15:55:55.012] INFO - test1.pdf
```

## Log levels
There are 5 levels and you can use different log levels for different purposes. You can refer [Logging HOWTO](https://docs.python.org/3/howto/logging.html) to understand the difference between each log level.

Use the Info log level to output information that is meaningful in the production environment, and use the debug log level if you want to output information that is only needed during development.

In a production environment, the logger usually only outputs logs at the info level and above, and ignores debug level logs. Therefore, it is not necessary to delete the debug logs after development is complete.

## How to add a custom logging handler

You can add you custom logging handler to logger

For example, we can add the Google Cloud logging handler to the logger instance like bellow example code
```
from google.cloud.logging.handlers import CloudLoggingHandler

client = google.cloud.logging.Client()
cloud_logging_handler = CloudLoggingHandler(client)
context.logger.addHandler(cloud_logging_handler)

```
For more information about Google Cloud Logging please check [here](https://googleapis.dev/python/logging/latest/stdlib-usage.html)

## You still want to use a print statement?  Ok, you can use it.
The Podder task foundation automatically redirects standard output and standard errors to the logger. Therefore, even if you use `print` statements for output, it will still appear on the screen via the logger system.

```python
def execute(self, input_payload: Payload, output_payload: Payload, context: Context):
    # the following 2 lines are same
    context.logger.info("any log information")
	  print("any log information")
```

The logger treats standard inputs as info level logs and standard errors as err level logs.

