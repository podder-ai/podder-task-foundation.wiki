## Execute your project

The following command executes your code from the command line interface.

```bash
poetry run python manage.py [yourtaskname] --input inputfile.png --output outputfile.json
```

Use `poetry run` to use the virtual environment. 

## Get input data from Payload
You can get input data from `input_payload` ( `Payload` object ) .

If it is an image file ( png, jpeg, gif, and tiff ), you can use the `get_image` method to get a Pillow object.

```python
def execute(self, input_payload: Payload, output_payload: Payload,
            context: Context):
    image = input_payload.get_image()
```

If it is a PDF file, you can use the `get` method to get a payload object and access the file path ( `pathlib.Path` object)  as `data` property.

```python
def execute(self, input_payload: Payload, output_payload: Payload,
            context: Context):
    pdf_object = input_payload.get(object_type="pdf")
	  pdf_path = pdf_object.data
```

## How to pass your result to output  ( Single file )
You can pass all your output to `output_payload` 

If you need to output one single data, you can just put it to output_payload. If it is dict data, you can do as follows.

```python
output_payload.add_directory(your_result)
```

Then, this file will be stored to the file which you specified with `—output` params on the command-line interface. 

```bash
poetry run python manage.py [yourtaskname] --input inputfile.png --output outputfile.json
```

Data will be saved in the format which you specified with the extension. If you use `output.json`, data will be stored in JSON format. You can also use `.yaml` to store in YAML format.

| data type  |  supported file types |
| :--  | :-- |
| dictionary | .json, .yaml                    |
| array      | .json, .yaml            |
| csv      | .csv            |
| pdf      | .pdf            |

You don’t have to return any values as a method return value.

`Payload` object has some methods for adding a particular type of data.

```python
output_payload.add_array(your_result)
output_payload.add_dictionary(your_result)
```

If you want to return other formats,  you can once store it to a temporary file and add it to `output_payload`  with the `add_file` method.

```python
file_path = context.file.get_temporary_path("output.pdf")
#
# save your pdf to file_path
#
output_payload.add_file(file_path)
```

## How to pass your result to output  ( multiple files )
If you want to return multiple files,  you can pass the directory name with `—output`  and also, add data with their name.

```python
output_payload.add_array(your_result, name="result.json")
output_payload.add_image(your_result, name="result.png")
```

## How to pass 	named input from CLI interface

If you want to pass named input to process from CLI, you can just use `name=path` on the `input`  parameter.

```bash
poetry run python manage.py [yourtaskname] --input target=inputfile_1.pdf names=inputfile_2.json --output outputfile.json
```

So you can get `inputfile_1.png` as `target` and `inputfile_2.json` as `names`.

```python
pdf = input_payload.get_pdf(name="target")
json = input_payload.get_data(name="names")
```

## How to save multiple output data to files in CLI interface 

You can mapping the output name with the output file by using `name=path`  on `—output` parameter.

```bash
poetry run python manage.py [yourtaskname] --input image:inputfile.png --output pdf=output.pdf data=output.json
```

