# Python development

## Get version
```
import pyqcow

pyqcow.get_version()
```

## Open file
```
import pyqcow

qcow_file = pyqcow.file()

qcow_file.open("image.qcow2")

qcow_file.close()
```

Note that the explicit call to close is not required.

## Open file-like object
```
import pyqcow

file_object = open("image.qcow2", "rb")

qcow_file = pyqcow.file()

qcow_file.open_file_object(file_object)

qcow_file.close()
```

Note that the explicit call to close is not required.

## Combining pyqcow with pytsk3
```
import pyqcow
import pytsk3

class Qcow_Img_Info(pytsk3.Img_Info):
  def __init__(self, filename):
    self.qcow_file = pyqcow.file()
    self.qcow_file.open(filename)
    super(Qcow_Img_Info, self).__init__()

  def read(self, offset, size):
    self.qcow_file.seek(offset)
    return self.qcow_file.read(size)

  def get_size(self):
    return self.qcow_file.get_media_size()


img = Qcow_Img_Info("image.qcow2")

fsi = pytsk3.FS_Info(img, offset=63*512)
```

## Also see
```
import pyqcow

help(pyqcow)
help(pyqcow.file)
```