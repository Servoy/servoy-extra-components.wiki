The Uppy component is a Servoy wrapper of the [Uppy](https://uppy.io/) file uploader.

## Table of contents
* [Uppy properties](#uppy-properties)
* [Custom types](#custom-types)
  * [UppyLocale type](#uppy-locale-type)
  * [uppyRestriction type](#uppyrestriction-type)
  * [metaField type](#metafield-type)
  * [uppyFile type](#uppyfile-type)
  * [progress type](#progress-type)
* [Uppy events](#uppy-events)
* [Uppy API](#uppy-api)
* [Custom styling](#custom-styling)

# Uppy properties

The component offers these properties to control its behaviour:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| dataProviderID| dataProvider| null| When set, the component uploads directly to a dataprovider |
| autoProceed| Boolean | false | By default Uppy will wait for an upload button to be pressed in the UI, or an .upload() method to be called, before starting an upload. Setting this to autoProceed: true will start uploading automatically after the first file is selected. |
| allowMultipleUploads | Boolean| true | Whether to allow multiple upload batches. This means multiple calls to .upload(), or a user adding more files after already uploading some. An upload batch is made up of the files that were added since the previous .upload() call. <br><br>With this option set to true, users can upload some files, and then add more files and upload those as well. A model use case for this is uploading images to a gallery or adding attachments to an email. <br><br>With this option set to false, users can upload some files, and you can listen for the ‘complete’ event to continue to the next step in your app’s upload flow. A typical use case for this is uploading a new profile picture. |
| restrictions | [uppyRestriction[]](#uppy-restriction-type) | null| Optionally, provide rules and conditions to limit the type and/or number of files that can be selected. |
| language | String | English | One of the language packs shipped (currently English, Spanish, German, French, Durch and Italian)<br><br>If you need to provide your own translations, use the locale property. |
| showProgressDetails | Boolean | false | By default, progress in Status Bar is shown as a simple percentage. If you would like to also display remaining upload size and time, set this to true. |
| hideUploadButton | Boolean | false | Hide the upload button. Use this if you are providing a custom upload button somewhere, and using the uppy.upload() API. |
| hideRetryButton | Boolean | false | Hide the retry button. Use this if you are providing a custom retry button somewhere, and using the uppy.retryAll() or uppy.retryUpload(fileID) API. |
| hideCancelButton | Boolean | false | Hide the cancel button. Use this if you are providing a custom retry button somewhere, and using the uppy.cancelAll() API. |
| hideProgressAfterFinish | Boolean | false | Hide Status Bar after the upload has finished. |
| showSelectedFiles | Boolean | true | Show the list (grid) of selected files with preview and file name. In case you are showing selected files in your own app’s UI and want the Uppy Dashboard to just be a picker, the list can be hidden with this option. |
| note | String | null | Optionally, specify a string of text that explains something about the upload for the user. This is a place to explain any restrictions that are put in place. For example: 'Images and video only, 2–3 files, up to 1 MB'. |
| metaFields | [metaField[]](#meta-field-type) | null | An array of UI field objects that will be shown when a user clicks the “edit” button on that file. Configuring this enables the “edit” button on file cards. Each object requires:<br><br><ul><li>id, the name of the meta field. Note: this will also be used in CSS/HTML as part of the id attribute, so it’s better to avoid using characters like periods, semicolons, etc.</li><li>name, the label shown in the interface.</li><li>placeholder, the text shown when no value is set in the field.</li></ul><br><br>Note: these fields are currently not available in the onFileUploaded handler and can only be retrieved in the onUploadComplete handler or when the files are fetched via getFiles() or getFile() |
| closeModalOnClickOutside | Boolean | false | Set to true to automatically close the modal when the user clicks outside of it. | 
| closeAfterFinish | Boolean | false | Set to true to automatically close the modal when all current uploads are complete. You can use this together with the allowMultipleUploads: false option in Uppy Core to create a smooth experience when uploading a single (batch of) file(s).<br><br>With this option, the modal is only automatically closed when uploads are complete and successful. If some uploads failed, the modal stays open so the user can retry failed uploads or cancel the current batch and upload an entirely different set of files instead.<br><br>Setting allowMultipleUploads: false is strongly recommended when using this option. With multiple upload batches, the auto-closing behavior can be very confusing for users. | 
| disablePageScrollWhenModalOpen | Boolean | true | Page scrolling is disabled by default when the Dashboard modal is open, so when you scroll a list of files in Uppy, the website in the background stays still. Set to false to override this behaviour and leave page scrolling intact. |
| animateOpenClose | Boolean | true | Add light animations when the modal dialog is opened or closed, for a more satisfying user experience. | 
| proudlyDisplayPoweredByUppy | Boolean | true | Uppy is provided to the world for free by the team behind Transloadit. In return, we ask that you consider keeping a tiny Uppy logo at the bottom of the Dashboard, so that more people can discover and use Uppy.<br><br>This is, of course, entirely optional. Just set this option to false if you do not wish to display the Uppy logo. | 
| disableStatusBar | Boolean | false | Dashboard ships with the StatusBar plugin that shows upload progress and pause/resume/cancel buttons. If you want, you can disable the StatusBar to provide your own custom solution. | 
| disableInformer | Boolean | false | Dashboard ships with the Informer plugin that notifies when the browser is offline, or when it is time to say cheese if Webcam is taking a picture. If you want, you can disable the Informer and/or provide your own custom solution. | 
| hideCancelButton | Boolean | false | Hide the cancel button. Use this if you are providing a custom retry button somewhere, and using the uppy.cancelAll() API. |
| disableThumbnailGenerator | Boolean | false | Uppy ships with the ThumbnailGenerator plugin that adds small resized image thumbnails to images, for preview purposes only. If you want, you can disable the ThumbnailGenerator and/or provide your own custom solution. |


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

Meta fields can be added to the component and will be shown when a user clicks the “edit” button on a specific file. Adding meta fields enables the “edit” button on file cards.

Currently, meta fields cannot be provided to the onFileUploaded handler. Meta fields can only be taken from an uppyFile object that can be retrieved via getFiles(), getFile() or from any other event other than the onFileUploaded that receives and uppyFile parameter.

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| id | String | null | the name of the meta field. Note: this will also be used in CSS/HTML as part of the id attribute, so it’s better to avoid using characters like periods, semicolons, etc. |
| name | String | null | the label shown in the interface. |
| placeholder | String | null | the text shown when no value is set in the field. |

## uppyFile type

uppyFiles can be retrieved via the getFiles() or getFile(fileID) API calls or will be passed as parameter to some of the handlers of the component.

An uppy file has the following properties:

| Property   | Type          | Description
| :--------- | :--------------| :-------------------------------------------------------------------|
| id | String | the ID of the file used in the component. |
| name | String | the file's name. |
| extension | String | the file extension (e.g. '.jpg') |
| type | String | the file's mime type (e.g. 'image/jpeg'). |
| size | Integer | the file size in bytes. |
| metaFields | Object | a key/value map of all meta fields of the file. |
| progress | [progress](#progress-type) | the file's progress as a progress object. |

## progress type

An object detailing a file's transfer progress with the following properties:

| Property   | Type          | Description
| :--------- | :--------------| :-------------------------------------------------------------------|
| bytesTotal | Integer | the total number of bytes to be uploaded. |
| bytesUploaded | Integer | the number of bytes uploaded. |
| percentage | Integer | the percentage uploaded |
| uploadComplete | Boolean | whether the file has been successfully uploaded. |
| uploadStarted | Date | the date on which the upload has been started |

# Uppy events

| Event | Params | Return       | Description
| :--------- |:-------------------| :-----------------:| :-------------------------------------------------------------------|
| onFileUploaded | FileUploadData |  | Fired when a file is uploaded<br>Note: currently, this method receives a Java object with the methods `getName()`, `getBytes()`, `getContentType()` and `lastModified()`. Servoy will probably provide a JSUploadFile object that would make this nicer |
| onFileAdded | fileAdded:[uppyFile](#uppyfile-type), <br/>collapsibleIndex:Number | | Fired when a collapsible is collapsed (content is hidden) |
| onBeforeFileAdded | fileToAdd:[uppyFile](#uppyfile-type), <br/>files:[uppyFile[]](#uppyfile-type) | Boolean | Fired when a file is added to the list of files to upload. When `false` is returned, the file will not be added |
| onFileRemoved | fileRemoved:[uppyFile](#uppyfile-type) | | Fired when a file is removed from the list of files to upload |
| onUploadComplete | successfulFiles:[uppyFile[]](#uppyfile-type),<br>sfailedFiles:[uppyFile[]](#uppyfile-type) | | Fired when the upload of all files is complete |
| onModalOpened | | | Fired when the uppy modal is opened |
| onModalClosed | | | Fired when the uppy modal is closed |
| onRestrictionFailed | file:[uppyFile](#uppyfile-type), <br/>error:String | | Fired when a file violates certain [restrictions](#uppyrestriction-type) when added. This event is just providing another choice for those who want to customize the behavior of file upload restrictions. |
| onDataChangeMethodID | oldValue:Object, <br/>newValue:Object, <br/>event:JSEvent | | Fired when the upload goes directly to a dataprovider and that dataprovider has changed (because a different file has been uploaded) |

# Uppy API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [reset](#reset) | | [collapsible](#collapsible-type) | Creates and returns an new collapsible. |
| [initialize](#initialize) | | [card](#card-type) | Creates and returns an new card. |
| [openModal](#openModal) | | [card](#card-type) | Returns the card with the given cardId. |
| [closeModal](#closeModal) | | | Adds the given collapsible to the component. |
| [upload](#upload) | | | Sets all the collapsible of this component at once |
| [retryAll](#retryAll) | | | Toggles the state of the collapsible at the given index or the first (and maybe only one) if no index is given |
| [cancelAll](#cancelAll) | fileID:String | | Shows (expands) the collapsible at the given index or the first (and maybe only one) if no index is given |
| [retryUpload](#retryUpload) | [index:Number] | | Hides the state of the collapsible at the given index or the first (and maybe only one) if no index is given |
| [info](#info) | message:String|{message:String,details:String},<br>type:String<br>duration:Integer | | Hides the state of the collapsible at the given index or the first (and maybe only one) if no index is given |
| [getFiles](#getFiles) | | [uppyFile[]](#uppyfile) | Hides the state of the collapsible at the given index or the first (and maybe only one) if no index is given |
| [getFile](#getFile) | fileID:String | [uppyFile](#uppyfile) | Hides the state of the collapsible at the given index or the first (and maybe only one) if no index is given |
| [removeFile](#removeFile) | fileID:String | | Hides the state of the collapsible at the given index or the first (and maybe only one) if no index is given |