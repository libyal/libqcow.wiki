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

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyqcow

file_object = open("image.qcow2", "rb")

qcow_file = pyqcow.file()

qcow_file.open_file_object(file_object)

qcow_file.close()
```

**Note that the explicit call to close is not required.**

## Combining pyqcow with pytsk3
```
import pyqcow
import pytsk3

class qcow_Img_Info(pytsk3.Img_Info):
  def __init__(self, qcow_file):
    self._qcow_file = qcow_file
    super(qcow_Img_Info, self).__init__(
        url='', type=pytsk3.TSK_IMG_TYPE_EXTERNAL)

  def close(self):
    self._qcow_file.close()

  def read(self, offset, size):
    self._qcow_file.seek(offset)
    return self._qcow_file.read(size)

  def get_size(self):
    return self._qcow_file.get_media_size()


qcow_file = pyqcow.file()

qcow_file.open("image.qcow2", "r")

img_info = qcow_Img_Info(qcow_file)

fs_info = pytsk3.FS_Info(img_info, offset=63 * 512)
```

## Also see
```
import pyqcow

help(pyqcow)
help(pyqcow.file)
```

