## Execute your project

The following command executes  your code from the command line interface.

```
poetry run python manage.py [yourtaskname] --input=inputfile.png --output=outputfile.jsom
```

Use `poetry run` to use the virtual environment. 

## Get input data from Payload
You can get input data from `input_payload` ( `Payload` object ) .

If it is image file ( png, jpeg, gif, and tiff ), you can use `get_image` method to get Pillow object.

```
def execute(self, input_payload: Payload, output_payload: Payload,
            context: Context):
    image = input_payload.get_image()
```

If it is PDF file, you can use `get` method to get payload object and access file path ( `pathlib.Path` object)  as `data` property.

```
def execute(self, input_payload: Payload, output_payload: Payload,
            context: Context):
    pdf_object = input_payload.get(object_type="pdf")
	  pdf_path = pdf_object.data
```
