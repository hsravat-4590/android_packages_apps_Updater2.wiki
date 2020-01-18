WIP

# Update Server Instructions
The app uses a similar implementation to the Lineage OS Updater to allow for backwards compatibility with the updates but the JSON file(s) can contain additional parameters

```
{
  "response": [
    {
      "datetime": 1230764400,
      "filename": "ota-package.zip",
      "id": "5eb63bbbe01eeed093cb22bb8f5acdc3",
      "romtype": "nightly",
      "size": 314572800,
      "url": "https://example.com/ota-package.zip",
      "version": "15.1",
      "installpriority" : 1,
      "otatype": "os",
      "installtype": "fullota"
    }
  ]
}
```
The ```datetime``` attribute is the build date expressed as UNIX timestamp.
The ```filename``` attribute is the name of the file to be downloaded.
The ```id``` attribute is a string that uniquely identifies the update (should be an MD5 Checksum).
The ```romtype``` attribute is the string to be compared with the ```ro.lineage.releasetype``` property.
The ```size``` attribute is the size of the update expressed in bytes.
The ```url``` attribute is the URL of the file to be downloaded.
The ```version attribute is the string to be compared with the ```ro.lineage.build.version``` property.
The ```installpriority``` attribute is an int value which corresponds with the install priority (See install Priority)
The ```otatype```attribute is a string which will define the package (see supported OTATypes)
The ```installtype``` attribute is a string which determines if the ota file is an incremental or full update
Additional attributes are ignored.