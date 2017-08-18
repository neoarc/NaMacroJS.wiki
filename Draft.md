# Draft
It's just concept or prototype for new things for reference

## New interfaces
* fetch api
```
// prototype
// fetch(url[, optional_parameters]) : [Propmise object]

// simple
fetch("www.google.com");

// with parameters
fetch("192.168.1.2", {
    method: "POST"
});
```

* file & directory
```
// obtain Directory object
var dir = new Directory("c:\Windows\System32");
// get count of files in directory
var file_cnt = dir.files.length;
// get some file object
var file = dir.files["mspaint.exe"];
// get some file object list
var exe_files = dir.files["*.exe"];
```
