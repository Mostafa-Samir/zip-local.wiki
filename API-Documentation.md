# API Documentation

## Index

* [ZipLocal](#ZipLocal)
	* [ZipLocal.zip(path, callback)](#ZipLocal.zip)
	* [ZipLocal.unzip(path, callback)](#ZipLocal.unzip)
	* [ZipLocal.sync.zip(path)](#ZipLocal.sync.zip)
	* [ZipLocal.sync.unzip(path)](#ZipLocal.sync.unzip)
* [ZipExport](#ZipExport)
	* [ZipExport#compress()](#ZipExport.compress)
	* [ZipExport#memory()](#ZipExport.memory)
	* [ZipExport#save(path, callback)](#ZipExport.save)
* [ZippedFS](#ZippedFS)
	* [ZippedFS#contents()](#ZippedFS.contents)
	* [ZippedFS#read(path, type)](#ZippedFS.read)	     	

<h2 id="ZipLocal">ZipLocal</h2>

This is the main object in the library and it's the object that you import in the require statment. 

<h3 id = "ziplocal.zip">ZipLocal.zip(path, callback)</h3>
zips a given file/directory asynchronously.

**parameter** path `String` : the path to the file/directory to be zipped.

**parameter** callback `Function`: the function to be called when the zipping is done. it takes one argument, which is a [ZipExport](#Zip-Export) object.

***

<h3 id="ZipLocal.unzip">ZipLocal.unzip(path, callback)</h3>
unzips a given zip file asynchronously

**parameter** path `String` : the path to the zip file to be unzipped.

**parameter** callback `Function`: the function to be called when the unzipping is done. It takes one argument, which is a [ZipExport](#Zip-Export) object.

***

<h3 id="ZipLocal.sync.zip">ZipLocal.sync.zip(path)</h3>
zips a given file/directory synchronously

**parameter** path `String` : the path to the file/directory to be zipped.

**returns** `Object`: an instance of [ZipExport](#ZipExport) object.

***

<h3 id="ZipLocal.sync.unzip">ZipLocal.sync.unzip(path)</h3>
unzips a given zip file synchronously

**parameter** path `String` : the path to the zip file to be unzipped.

**returns** `Object`: an instance of [ZipExport](#ZipExport) object.


<h2 id="ZipExport">ZipExport</h2>

This object handles exporting the zipped/unzipped files. It is passed to callbacks of the asynchrnous `ZipLocal.zip` and `ZipLocal.unzip` or returned from thier synchrnous versions.

<h3 id="ZipExport.compress">ZipExport#compress()</h3>
sets the object so that the exported format will be compressed (only in context of zipping).

**returns** `Object`: this instance of `ZipExport`.

***

<h3 id="ZipExport.memory">ZipExport#memory()</h3>
exports in memory by returning the zipped/unzipped file representation in memory.

**returns** `Object`:
* instance of **Buffer** in zipping context.
* instnace of [ZippedFS](#ZippedFS) in unzipping context.

***

<h3 id="ZipExport.save">ZipExport#save(path, callback)</h3>
writes the zipped/unzipped file to disk

**parameter** path `String`: the path to the save location. If this parameter was passed no argument or passed `null` in the context of unzipping, the file will be extracted in the process's current working directory.

**parameter** callback `Function`: the function to be called when saving is done (only in asynchronous context).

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









