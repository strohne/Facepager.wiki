
*This page needs to be updated*

# Uploading files to an API

In the Generic Module, file content can be uploaded by using a placeholder in the payload of POST requests.

A special kind of [extraction key](https://github.com/strohne/Facepager/wiki/Extraction-Keys) 
is used for working with file contents: `<Object ID|file>`. 
By using the pipe operator `|` in conjunction with the file modifier the value of the placeholder is interpreted as a file name. 
You can use other keys instead of `Object ID`. The placeholder is then replaced by the contents of the file. 

The filename is relative to the upload folder selected in the query settings (below the payload field).
To upload a file, you place it in the upload folder and insert the placeholder into the payload field.

If you need to upload files with base64-encoding, add the base64-modifier : `<Object ID|file|base64>`.
To load files as text (and not bytes) use the txt-option of the file-modifier: `<Object ID|file:txt>`.

You can refer to fixed filenames (instead of keys to extract data) by quoting. 
For example, the placeholder `<"rules.json"|file:txt>` can be used to insert the content 
of a text file named "rules.json" into the payload field. 

See the presets coming with Facepager for an example or read the [Getting Started with Google Cloud Platform](https://github.com/strohne/Facepager/wiki/Getting-Started-with-Google-Cloud-Platform).

