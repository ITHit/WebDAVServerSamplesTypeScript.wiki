[ithit.webdav.server](Home) > [LogFlagsEnum](ITHit.WebDAV.Server.LogFlagsEnum)

# Enumeration: LogFlagsEnum


Logging options.

## Index

### Enumeration members

* [logGetResponseBody](ITHit.WebDAV.Server.LogFlagsEnum#loggetresponsebody)
* [logPutRequestBody](ITHit.WebDAV.Server.LogFlagsEnum#logputrequestbody)

---

## Enumeration members

<a id="loggetresponsebody"></a>

###  logGetResponseBody

**logGetResponseBody**:  = 1

*Defined in LogFlagsEnum.ts:14*


If this flag is set the GET response body will be logged.



 *__remarks__*: 

The body of the GET response may be very large and often not human readable.
 



 *__remarks__*: 

It make sense to enable GET body logging for CalDAV and CardDAV servers and disable in other cases.
 



___
<a id="logputrequestbody"></a>

###  logPutRequestBody

**logPutRequestBody**:  = 2

*Defined in LogFlagsEnum.ts:21*


If this flag is set the PUT request body will be logged.



 *__remarks__*: 

The body of the PUT request may be very large and often not human readable.
 



 *__remarks__*: 

It make sense to enable PUT body logging for CalDAV and CardDAV servers and disable in other cases.
 



___

