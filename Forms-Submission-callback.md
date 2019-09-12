# Form channel

The form data can be retrived from the initiation of the NanoRepWidgetListener:

```java

        @Override
        public void onSubmitSupportForm(String formData, ArrayList<String> fileUploadPaths) { ... }
```

Files upload handling:

When running on a device with Android version API 19 and above the SDK will upload the files to Nanorep.
If the Android version is  lower then  API 19,  the opened form will be a native form.
In that case, the files upload need to be handled by the hosting app, using the file pathas located in `ArrayList<String> fileUploadPaths`.
