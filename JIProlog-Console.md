
JIProlog Console can be run as a Java application on any Java 1.5 platform such as Windows, Unix/Linux, MacOS, Android or can be run in a HTML page as an applet.

The following pictures shows a snapshot on windows:

 
![](../Attachments/JIProlog Console/jipconsole.png)
  



##  Installation

Download the latest version of the package `JIPConsole.zip` from the following web page:

http://www.jiprolog.com/download.aspx

## # Windows 

unzip it in a directory such as c:\JIProlog

## # Linux/Unix 

unzip it in a directory such as usr/JIProlog

## # Installation for Mac OS

unzip it in a directory such as JIProlog

## # Installation for other Java 1.5 platforms

unzip it in a directory such as usr/JIProlog

##  Usage

Here we assume that the reader has a minimal knowledge about Prolog language and knows how to run a query. For such a stuff refer to the book "Programming in Prolog".

## # Running JIPConsole

## ##  Windows

Double-click on `JIPConsole.js` or `JIPConsole.bat` file.

## ##  Unix/Linux

Run the `jipconsole.sh` shell script.

## ##  Mac OS

Run `jipconsole`.

## ##  NetWare 5

Run `jipconsole.ncf`.

## ##  Other Java 1.1 platforms
 
The JIProlog Console can be run on any Java 1.1 platform. Depending on the specific platform the right way to run JIProlog Console is to follow the usual way used by that platform to run a Java application.
Note that the packages needed  to run JIProlog Console are: `jiprolog.jar` and `jipgui.jar`.
The JIPConsole application is implemented in the class `com.ugos.JIProlog.gui.JIPConsole`.
For example to run JIProlog on a Windows platform the command is:

```bash
java -classpath JIProlog.jar;JIPgui.jar com.ugos.JIProlog.gui.JIPConsole
```

##  Editing and Consulting a Prolog file

To edit a new file select the menu: File/New or type CTRL+N

To edit an existing file select the menu: File/Open or type CTRL+O

An edit window appears empty or containing the file selected.
To consult your Prolog program in the edit window select the menu: File/Consult or type CTRL+T.

##  Tools

The Tools menu allows do the following things:

* Reset database resets interpreter database and clears all consulted clauses
* Stop execution forces the execution of a query to stop
* Colors allows to change background color of the console.

