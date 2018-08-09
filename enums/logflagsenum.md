[ithit.webdav.server](../wiki) > [LogFlagsEnum](logflagsenum)

# Enumeration: LogFlagsEnum

Logging options.

## Index

### Enumeration members

* [LogGetResponseBody](logflagsenum#loggetresponsebody)
* [LogPutRequestBody](logflagsenum#logputrequestbody)

---

## Enumeration members

<a id="loggetresponsebody"></a>

###  LogGetResponseBody

**LogGetResponseBody**:  = 1

*Defined in [LogFlagsEnum.ts:14](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/LogFlagsEnum.ts#L14)*

If this flag is set the GET response body will be logged.
*__remarks__*: The body of the GET response may be very large and often not human readable.

*__remarks__*: It make sense to enable GET body logging for CalDAV and CardDAV servers and disable in other cases.

___
<a id="logputrequestbody"></a>

###  LogPutRequestBody

**LogPutRequestBody**:  = 2

*Defined in [LogFlagsEnum.ts:21](https://github.com/ITHit/WebDAVServerTypeScript/blob/b83168d/LogFlagsEnum.ts#L21)*

If this flag is set the PUT request body will be logged.
*__remarks__*: The body of the PUT request may be very large and often not human readable.

*__remarks__*: It make sense to enable PUT body logging for CalDAV and CardDAV servers and disable in other cases.

___

