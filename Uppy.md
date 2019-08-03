The Uppy component is a Servoy wrapper of the [Uppy](https://uppy.io/) file uploader.

## Table of contents
* [Uppy properties](#uppy-properties)
* [Custom types](#custom-types)
  * [UppyLocale type](#uppy-locale-type)
  * [uppyRestriction type](#uppy-restriction-type)
  * [metaField type](#meta-field-type)
  * [uppyFile type](#uppy-file-type)
* [Uppy events](#uppy-events)
* [Uppy API](#uppy-api)
* [Custom styling](#custom-styling)

# Uppy properties
# Custom types
## uppyRestriction type

Optionally, provide rules and conditions to limit the type and/or number of files that can be selected. It is used on the restrictions property of the component and has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| maxFileSize | Number | null | maximum file size in bytes for each individual file |
| maxNumberOfFiles | Number | null | total number of files that can be selected |
| minNumberOfFiles | Number | null | minimum number of files that must be selected before the upload |
| allowedFileTypes | String | null | array of wildcards image/*, exact mime types image/jpeg, or file extensions .jpg: ['image/*', '.jpg', '.jpeg', '.png', '.gif'] |

maxNumberOfFiles also affects the number of files a user is able to select via the system file dialog in UI plugins like DragDrop, FileInput and Dashboard: when set to 1, they will only be able to select a single file. When null or another number is provided, they will be able to select multiple files.

## metaField type

An array of UI field objects that will be shown when a user clicks the “edit” button on that file. Configuring this enables the “edit” button on file cards. Each object requires: id, the name of the meta field. Note: this will also be used in CSS/HTML as part of the id attribute, so it’s better to avoid using characters like periods, semicolons, etc.
name, the label shown in the interface.
placeholder, the text shown when no value is set in the field.

## uppyFile type
# Uppy events
# Uppy API