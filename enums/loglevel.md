[ithit.webdav.server](../README.md) > [LogLevel](../enums/loglevel.md)

# Enumeration: LogLevel

Type of information being logged.
*__example__*: ```
FileLogger.LogFile = "C:\WebDAV\WebDAVServerLog.txt"; // C:\WebDAV\ must exist and the application must have enough permission to write and create files in this folder
FileLogger.Level = LogLevel.Warn;
FileLogger.WriteMessage("My error message", LogLevel.Error); // this message will be written to the log file
FileLogger.WriteMessage("My debug message", LogLevel.Debug); // this message will not be written to the log file
FileLogger.WriteMessage("My info message"); // this message will not be written to the log file
```

## Index

### Enumeration members

* [All](loglevel.md#all)
* [Debug](loglevel.md#debug)
* [Error](loglevel.md#error)
* [Fatal](loglevel.md#fatal)
* [Info](loglevel.md#info)
* [Off](loglevel.md#off)
* [Warn](loglevel.md#warn)

---

## Enumeration members

<a id="all"></a>

###  All

**All**: 

*Defined in Logger/LogLevel.ts:20*

All messages will be written to log.

___
<a id="debug"></a>

###  Debug

**Debug**: 

*Defined in Logger/LogLevel.ts:25*

Messages with LogLevel.Debug level will be written to log.

___
<a id="error"></a>

###  Error

**Error**: 

*Defined in Logger/LogLevel.ts:40*

Messages with LogLevel.Error level will be written to log.

___
<a id="fatal"></a>

###  Fatal

**Fatal**: 

*Defined in Logger/LogLevel.ts:45*

Messages with LogLevel.Fatal level will be written to log.

___
<a id="info"></a>

###  Info

**Info**: 

*Defined in Logger/LogLevel.ts:30*

Messages with LogLevel.Info level will be written to log.

___
<a id="off"></a>

###  Off

**Off**: 

*Defined in Logger/LogLevel.ts:50*

No messages will be written to log.

___
<a id="warn"></a>

###  Warn

**Warn**: 

*Defined in Logger/LogLevel.ts:35*

Messages with LogLevel.Warn level will be written to log.

___

