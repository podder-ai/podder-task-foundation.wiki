If you want to load pre-trained model files, you should load them in `initialize` method. Should not load in `execute` method. Because, System call `initialize` method when the system is launched. On the other hand, `execute` method will be called every time when you execute the process.

Loading a model file takes a lot of time normally, and also the model data which is loaded on the memory can be reused multiple times. So that it is quite reasonable to lead them on the initialize phase of the system and it may make your code much faster.

```
class Process(ProcessBase):
    def initialize(self, context: Context) -> None:
        self._craft = CRAFT()
        self._model_file_path = Path(
            context.file.get_data_file(context.config.get("model.name")))
        self._craft.load_state_dict(
            self.copy_state_dict(torch.load(str(self._model_file_path), map_location='cpu')))
        self._craft.eval()
```

