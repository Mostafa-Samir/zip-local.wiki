# API Documentation

## Index

* [ZipLocal](#ziplocal)
	* [ZipLocal.zip(path | buffer | unzippedfs, callback | name,  [shiftedCallback])](#ziplocalzippath--buffer--unzippedfs-callback--name--shiftedcallback)
	* [ZipLocal.unzip(path | buffer, callback)](#ziplocalunzippath--buffer-callback)
	* [ZipLocal.sync.zip(path | buffer | unzippedfs, [name])](#ziplocalsynczippath--buffer-unzippedfs-name)
	* [ZipLocal.sync.unzip(path | buffer)](#ziplocalsyncunzippath--buffer)
* [ZipExport](#zipexport)
    * [ZipExport#lowLevel()](#zipexportlowlevel)
	* [ZipExport#compress()](#zipexportcompress)
	* [ZipExport#memory()](#zipexportmemory)
	* [ZipExport#save(path, callback)](#zipexportsavepath-callback)
* [ZippedFS](#zippedfs)
	* [ZippedFS#contents()](#zippedfscontents)
	* [ZippedFS#read(path, type)](#zippedfsreadpath-callback)	     	

<h2 id="ZipLocal">ZipLocal</h2>

This is the main object in the library and it's the object that you import in the require statment. 

<h3 id = "ziplocal.zip">ZipLocal.zip(path | buffer | unzippedfs, callback | name,  [shiftedCallback])</h3>
zips a given file/directory asynchronously.

**parameter** path | buffer | unzippedfs `String | Buffer | ZippedFS` : the path to the file/directory to be zipped, the buffer containing the file to be zipped or a ZippedFS form a previously unzipped file.

**parameter** callback | name `Function | String`: the function to be called when the zipping is done or the name of the file in case a buffer is passed in the first argument.

**parameter** shiftedCallback `Function`: the function to be called when the zipping is done in case a buffer is passed in the first argument.

The callback takes two arguments: a possible error and a [ZipExport](#zipexport) object.

***

<h3 id="ZipLocal.unzip">ZipLocal.unzip(path | buffer, callback)</h3>
unzips a given zip file asynchronously

**parameter** path | buffer `String | Buffer` : the path to the zip file to be unzipped or the buffer containing it.

**parameter** callback `Function`: the function to be called when the unzipping is done. It takes two arguments: a possible error and a [ZipExport](#zipexport) object.

***

<h3 id="ZipLocal.sync.zip">ZipLocal.sync.zip(path | buffer| unzippedfs, [name])</h3>
zips a given file/directory synchronously

**parameter** path | buffer | unzippedfs `String | Buffer | ZippedFS`: the path to the file/directory to be zipped, the buffer containing the file to be zipped  or a ZippedFS form a previously unzipped file.

**parameter** name `String`: the name of the file in case a buffer is passed in the first argument.

**returns** `Object`: an instance of [ZipExport](#zipexport) object.

***

<h3 id="ZipLocal.sync.unzip">ZipLocal.sync.unzip(path | buffer)</h3>
unzips a given zip file synchronously

**parameter** path | buffer `String | Buffer` : the path to the zip file to be unzipped or the buffer containing it.

**returns** `Object`: an instance of [ZipExport](#zipexport) object.


<h2 id="ZipExport">ZipExport</h2>

This object handles exporting the zipped/unzipped files. It is passed to callbacks of the asynchronous `ZipLocal.zip` and `ZipLocal.unzip` or returned from their synchronous versions.

<h3 id = "ZipExport.lowLevel">ZipExport#lowLevel()</h3>
returns the underlying `JSZip` object that contains the low level operations that could be done on the zipped/unzipped data.

**returns** `Object`: instance of `JSZip` object.

Review the [JSZip API Documentation](http://stuk.github.io/jszip/documentation/api_jszip.html) to know the provided low level operations.

***

<h3 id="ZipExport.compress">ZipExport#compress()</h3>
sets the object so that the exported format will be compressed (only in context of zipping).

**returns** `Object`: this instance of `ZipExport`.

***

<h3 id="ZipExport.memory">ZipExport#memory()</h3>
exports in memory by returning the zipped/unzipped file representation in memory.

**returns** `Object`:
* instance of **Buffer** in zipping context.
* instnace of [ZippedFS](#zippedfs) in unzipping context.

***

<h3 id="ZipExport.save">ZipExport#save(path, callback)</h3>
writes the zipped/unzipped file to disk

**parameter** path `String`: the path to the save location. If this parameter was passed no argument or passed `null` in the context of unzipping, the file will be extracted in the process's current working directory.

**parameter** callback `Function`: the function to be called when saving is done (only in asynchronous context). The function is passed a possible error.

<h2 id="ZippedFS">ZippedFS</h2>
This object provides a mini-filesystem to work with unzipped files in memory. It's returned from `ZipExport#memory` in context of unzipping.

<h3 id="ZippedFS.contents">ZippedFS#contents()</h3>
returns the list of the files' paths in the unzipped file.

**returns** `Array`: an array of the paths of files inside the unzipped file.

***

<h3 id="ZippedFS.read">ZippedFS#read(path, type)</h3>
reads a file in the unzipped file by its path

**parameter** path `String`: the path of the file to be read inside the unzipped file.

**parameter** type `String`: the return type of the file, either 'text' or 'buffer'.

**returns** `String || Buffer`: the contents of the file as either a string or buffer, depending on the passed type.









