# Packages

Package is file (__.fpack__) which contais:

* FunL source files (__.fnl__)
* directories
* other package files (__.fpack__)

Package contains FunL modules to be imported. Package may also contain main module.
Package file is technically TAR file.

With packages it can be more clear which modules are used (and which versions).

## Usages

There following ways to use packages:

* main module and all modules are in package
* main module is separate but all imports are done from package
* package is part of import path


### Example of creating package

There are following content in directory:

```
ls -R

.:
modules  pack_example.fnl

./modules:
splitter.fnl  wordcounter.fnl
```

**pack_example.fnl**:

```
ns main

main = proc(sentence)
	import splitter
	import wordcounter

	wordlist = call(splitter.words sentence)
	call(wordcounter.count wordlist)
end

endns
```

**modules/splitter.fnl**:

```
ns splitter

words = func(sentence)
	split(sentence)
end

endns
```

**modules/wordcounter.fnl**:

```
ns wordcounter

count = func(wordlist)
	import stdfu

	m = call(stdfu.group-by wordlist func(item) list(item 1) end)
	pairs = keyvals(m)
	count-pairs = call(
		stdfu.apply
		pairs
		func(pair) k v = pair: list(k len(v)) end
	)
	call(stdfu.pairs-to-map count-pairs)
end

endns
```

Creating package file:

```
tar -cvf pack_example.fpack ./*

./modules/
./modules/splitter.fnl
./modules/wordcounter.fnl
./pack_example.fnl
```

Package file **pack_example.fpack** is created.


### Use case: Main module and all modules are in package

With **-package** option interpreter searches for main module in
given package file (.fpack) and executes it.
All imports are done from the given package file.
No files are looked from FUNLPATH or from current working directory.

Package file name (without extension) needs to be same as that of
source file name of main module.

Example:

```
./funla -package -args "'to be or not to be'" pack_example.fpack
map('to' : 2, 'not' : 1, 'or' : 1, 'be' : 2)
```


### Use case: Main module is separate but all imports are done from package

With **-import** option interpreter uses package file as source
for importing modules.
Main module is given separately (not as part of package).
No files are looked from FUNLPATH or from current working directory.

Example:

```
./funla -import pack_example.fpack -eval "call(proc() import splitter call(splitter.words 'Hi there') end)"
list('Hi', 'there')
```

### Use case: Package is part of import path

By default packages are also used when modules are searched from FUNLPATH or current
working directory. If file with extension **.fpack** is found in search path then
module is searched also from inside of that package.

Example:

```
./funla -eval "call(proc() import splitter call(splitter.words 'Hi there') end)"
list('Hi', 'there')
```

## Note

External modules (.so) cannot currently be imported from package.

## Go API

There are several **Go** functions to run FunL interpreter with
given package given as byte slice (TAR file format):

* **FunlMainWithPackImportContent** => run with **-import** option
* **FunlMainWithPackageContent** => run with **-package** option

These enable getting TAR file data from somewhere else than from 
file system (over network, from database etc.).

