The MultiFile Upload component is a slick and powerful file uploader. It allows users to drag and drop (or select) a number of files and review them before upload. The component supports several languages, meta fields that allow users to enter additional information for each file, file restrictions and an extensive API and events to interact with the component.

![MultiFile Upload demo](https://github.com/transloadit/uppy/blob/master/assets/uppy-demo.gif)

## Table of contents
* [MultiFile Upload properties](#multifile-upload-properties)
* [Custom types](#custom-types)
  * [uploadRestriction type](#uploadrestriction-type)
  * [metaField type](#metafield-type)
  * [uploadFile type](#uploadfile-type)
  * [progress type](#progress-type)
* [MultiFile Upload events](#multifile-upload-events)
* [MultiFile Upload API](#multifile-upload-api)

# MultiFile Upload properties

The component offers these properties to control its behaviour:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| inline | Boolean | null| When `false`, the component does not show on the form, but in a modal that is shown when openModal() is called |
| autoProceed| Boolean | false | By default the component will wait for an upload button to be pressed in the UI, or the upload() method to be called, before starting an upload. Setting this to autoProceed: `true` will start uploading automatically after the first file is selected. |
| allowMultipleUploads | Boolean| true | Whether to allow multiple upload batches. This means multiple calls to .upload(), or a user adding more files after already uploading some. An upload batch is made up of the files that were added since the previous .upload() call. <br><br>With this option set to `true`, users can upload some files, and then add more files and upload those as well. A model use case for this is uploading images to a gallery or adding attachments to an email. <br><br>With this option set to `false`, users can upload some files, and you can listen for the ‘complete’ event to continue to the next step in your app’s upload flow. A typical use case for this is uploading a new profile picture. |
| restrictions | [uploadRestriction[]](#uploadrestriction-type) | null| Optionally, provide rules and conditions to limit the type and/or number of files that can be selected. |
| language | String | English | One of the language packs shipped (currently English, Spanish, German, French, Durch and Italian)<br><br>If you need to provide your own translations, use the locale property. |
| hideUploadButton | Boolean | false | Hide the upload button. Use this if you are providing a custom upload button somewhere, and using the upload() API. |
| note | String | null | Optionally, specify a string of text that explains something about the upload for the user. This is a place to explain any restrictions that are put in place. For example: 'Images and video only, 2–3 files, up to 1 MB'. |
| metaFields | [metaField[]](#meta-field-type) | null | An array of UI field objects that will be shown when a user clicks the “edit” button on that file. Configuring this enables the “edit” button on file cards. Each object requires:<br><br><ul><li>id, the name of the meta field. Note: this will also be used in CSS/HTML as part of the id attribute, so it’s better to avoid using characters like periods, semicolons, etc.</li><li>name, the label shown in the interface.</li><li>placeholder, the text shown when no value is set in the field.</li></ul><br><br>Note: these fields are currently not available in the onFileUploaded handler and can only be retrieved in the onUploadComplete handler or when the files are fetched via getFiles() or getFile() |
| closeAfterFinish | Boolean | false | Set to true to automatically close the modal when all current uploads are complete. You can use this together with the allowMultipleUploads: false option to create a smooth experience when uploading a single (batch of) file(s).<br><br>With this option, the modal is only automatically closed when uploads are complete and successful. If some uploads failed, the modal stays open so the user can retry failed uploads or cancel the current batch and upload an entirely different set of files instead.<br><br>Setting allowMultipleUploads: false is strongly recommended when using this option. With multiple upload batches, the auto-closing behavior can be very confusing for users. | 
| disableStatusBar | Boolean | false | Dashboard ships with the StatusBar plugin that shows upload progress and pause/resume/cancel buttons. If you want, you can disable the StatusBar to provide your own custom solution. | 


# Custom types
## uploadRestriction type

Optionally, provide rules and conditions to limit the type and/or number of files that can be selected. It is used on the restrictions property of the component and has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| maxFileSize | Number | null | maximum file size in bytes for each individual file |
| maxNumberOfFiles | Number | null | total number of files that can be selected |
| minNumberOfFiles | Number | null | minimum number of files that must be selected before the upload |
| allowedFileTypes | String | null | array of wildcards image/*, exact mime types image/jpeg, or file extensions .jpg: ['image/*', '.jpg', '.jpeg', '.png', '.gif'] |

maxNumberOfFiles also affects the number of files a user is able to select via the system file dialog in UI plugins like DragDrop, FileInput and Dashboard: when set to 1, they will only be able to select a single file. When null or another number is provided, they will be able to select multiple files.

## metaField type

Meta fields can be added to the component and will be shown when a user clicks the “edit” button on a specific file. Adding meta fields enables the “edit” button on file cards.

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| id | String | null | the name of the meta field. Note: this will also be used in CSS/HTML as part of the id attribute, so it’s better to avoid using characters like periods, semicolons, etc. |
| name | String | null | the label shown in the interface. |
| placeholder | String | null | the text shown when no value is set in the field. |

## uploadFile type

uploadFiles can be retrieved via the getFiles() or getFile(fileID) API calls or will be passed as parameter to some of the handlers of the component.

An uploadFile file has the following properties:

| Property   | Type          | Description
| :--------- | :--------------| :-------------------------------------------------------------------|
| id | String | the ID of the file used in the component. |
| name | String | the file's name. |
| extension | String | the file extension (e.g. '.jpg') |
| type | String | the file's mime type (e.g. 'image/jpeg'). |
| size | Integer | the file size in bytes. |
| metaFields | Object | a key/value map of all meta fields of the file. |
| progress | [progress](#progress-type) | the file's progress as a progress object. |
| error | String | possible error message. |

## progress type

An object detailing a file's transfer progress with the following properties:

| Property   | Type          | Description
| :--------- | :--------------| :-------------------------------------------------------------------|
| bytesTotal | Integer | the total number of bytes to be uploaded. |
| bytesUploaded | Integer | the number of bytes uploaded. |
| percentage | Integer | the percentage uploaded |
| uploadComplete | Boolean | whether the file has been successfully uploaded. |
| uploadStarted | Date | the date on which the upload has been started |

# MultiFile Upload events

| Event | Params | Return       | Description
| :--------- |:-------------------| :-----------------:| :-------------------------------------------------------------------|
| onFileUploaded | FileUploadData |  | Fired when a file is uploaded<br>Note: currently, this method receives a Java object with the methods `getName()`, `getBytes()`, `getContentType()` and `lastModified()`. Servoy will probably provide a JSUploadFile object that would make this nicer |
| onFileAdded | fileAdded:[uploadFile](#uploadfile-type), <br/>collapsibleIndex:Number | | Fired when a collapsible is collapsed (content is hidden) |
| onBeforeFileAdded | fileToAdd:[uploadFile](#uploadfile-type), <br/>files:[uploadFile[]](#uploadfile-type) | Boolean | Fired when a file is added to the list of files to upload. When `false` is returned, the file will not be added |
| onFileRemoved | fileRemoved:[uploadFile](#uploadfile-type) | | Fired when a file is removed from the list of files to upload |
| onUploadComplete | successfulFiles:[uploadFile[]](#uploadfile-type),<br>sfailedFiles:[uploadFile[]](#uploadfile-type) | | Fired when the upload of all files is complete |
| onModalOpened | | | Fired when the modal is opened |
| onModalClosed | | | Fired when the modal is closed |
| onRestrictionFailed | file:[uploadFile](#uploadfile-type), <br/>error:String | | Fired when a file violates certain [restrictions](#uploadRestriction-type) when added. This event is just providing another choice for those who want to customize the behavior of file upload restrictions. |
| onDataChangeMethodID | oldValue:Object, <br/>newValue:Object, <br/>event:JSEvent | | Fired when the upload goes directly to a dataprovider and that dataprovider has changed (because a different file has been uploaded) |

# MultiFile Upload API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [reset] | | | Stop all uploads in progress and clear file selection, set progress to 0. Basically, return things to the way they were before any user input. |
| [initialize] | | | Re-initializes the component. |
| [openModal] | | | Shows the modal window (only if `inline` property is set to false). |
| [closeModal] | | | Hides the modal window. |
| [upload] | | | Start uploading selected files. |
| [retryAll] | | | Retry all uploads (after an error, for example). |
| [cancelAll] | fileID:String | | Cancel all uploads, reset progress and remove all files. |
| [retryUpload] | fileID:String | | Retry an upload (after an error, for example). |
| [info] | message:String|{message:String,details:String},<br>type:String<br>duration:Integer | | Sets a message in state, with optional details. The types supported are info, warning, success or error. |
| [getFiles] | | [uploadFile[]](#uploadfile-type) | Get an array of all file objects in the component. |
| [getFile] | fileID:String | [uploadFile](#uploadfile-type) | Get a specific file object by its ID. |
| [removeFile] | fileID:String | | Remove a file from the component. |