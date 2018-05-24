Protocol Documentation    body { width: 60em; margin: 1em auto; color: #222; font-family: "Ubuntu", sans-serif; padding-bottom: 4em; } h1 { font-weight: normal; border-bottom: 1px solid #aaa; padding-bottom: 0.5ex; } h2 { border-bottom: 1px solid #aaa; padding-bottom: 0.5ex; margin: 1.5em 0; } h3 { font-weight: normal; border-bottom: 1px solid #aaa; padding-bottom: 0.5ex; } a { text-decoration: none; color: #567e25; } table { width: 100%; font-size: 80%; border-collapse: collapse; } thead { font-weight: 700; background-color: #dcdcdc; } tbody tr:nth-child(even) { background-color: #fbfbfb; } td { border: 1px solid #ccc; padding: 0.5ex 2ex; } td p { text-indent: 1em; margin: 0; } td p:nth-child(1) { text-indent: 0; } .field-table td:nth-child(1) { width: 10em; } .field-table td:nth-child(2) { width: 10em; } .field-table td:nth-child(3) { width: 6em; } .field-table td:nth-child(4) { width: auto; } .extension-table td:nth-child(1) { width: 10em; } .extension-table td:nth-child(2) { width: 10em; } .extension-table td:nth-child(3) { width: 10em; } .extension-table td:nth-child(4) { width: 5em; } .extension-table td:nth-child(5) { width: auto; } .enum-table td:nth-child(1) { width: 10em; } .enum-table td:nth-child(2) { width: 10em; } .enum-table td:nth-child(3) { width: auto; } .scalar-value-types-table tr { height: 3em; } #toc-container ul { list-style-type: none; padding-left: 1em; line-height: 180%; margin: 0; } #toc > li > a { font-weight: bold; } .file-heading { width: 100%; display: table; border-bottom: 1px solid #aaa; margin: 4em 0 1.5em 0; } .file-heading h2 { border: none; display: table-cell; } .file-heading a { text-align: right; display: table-cell; } .badge { width: 1.6em; height: 1.6em; display: inline-block; line-height: 1.6em; text-align: center; font-weight: bold; font-size: 60%; color: #89ba48; background-color: #dff0c8; margin: 0.5ex 1em 0.5ex -1em; border: 1px solid #fbfbfb; border-radius: 1ex; }  

Protocol Documentation
======================

Table of Contents
-----------------

*   [core.proto](#core.proto)
    *   [Maccount_blocks](#nano.api.account_blocks)
    *   [Mquery](#nano.api.query)
    *   [Mquery\_account\_pending](#nano.api.query_account_pending)
    *   [Mquery\_session\_connect](#nano.api.query_session_connect)
    *   [Mquery\_session\_disconnect](#nano.api.query_session_disconnect)
    *   [Mres\_account\_pending](#nano.api.res_account_pending)
    *   [Mresponse](#nano.api.response)
    *   [EQueryType](#nano.api.QueryType)
    *   [EResult](#nano.api.Result)
*   [Scalar Value Types](#scalar-value-types)

core.proto
----------

[Top](#title)

### account_blocks

Blocks per account

Field

Type

Label

Description

account

[string](#string)

block

[string](#string)

repeated

### query

This is serialized before the actual query to tell the node

what message to expect next. Other query meta data may be added in the future.

Field

Type

Label

Description

type

[QueryType](#nano.api.QueryType)

Query type

flags

[uint32](#uint32)

Reserved flags

### query\_account\_pending

Field

Type

Label

Description

accounts

[string](#string)

repeated

count

[uint64](#uint64)

threshold

[google.protobuf.StringValue](#google.protobuf.StringValue)

Optional threshold. Returns a list of pending block hashes with amount more or equal to the threshold.

### query\_session\_connect

The first query sent from a client, to establish a session

Field

Type

Label

Description

client_version

[uint32](#uint32)

client_id

[string](#string)

### query\_session\_disconnect

Disconnect client, allowing the server to free resources

Field

Type

Label

Description

client_version

[uint32](#uint32)

client_id

[string](#string)

### res\_account\_pending

List of accounts, each with a list of pending blocks

Field

Type

Label

Description

block

[account_blocks](#nano.api.account_blocks)

repeated

### response

This is serialized before the actual response.

Field

Type

Label

Description

result

[Result](#nano.api.Result)

Result#OK on success

type

[QueryType](#nano.api.QueryType)

For which query is this a response? This flag allows future support for clients issuing multiple concurrent queries, the result of which is sent as the node completes them.

### QueryType

Name

Number

Description

UNKOWN

0

ACCOUNT_BALANCE

1

ACCOUNT\_BLOCK\_COUNT

2

ACCOUNT_PENDING

3

### Result

Name

Number

Description

OK

0

INVALID_INPUT

1

Scalar Value Types
------------------

.proto Type

Notes

C++ Type

Java Type

Python Type

double

double

double

float

float

float

float

float

int32

Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead.

int32

int

int

int64

Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead.

int64

long

int/long

uint32

Uses variable-length encoding.

uint32

int

int/long

uint64

Uses variable-length encoding.

uint64

long

int/long

sint32

Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s.

int32

int

int

sint64

Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s.

int64

long

int/long

fixed32

Always four bytes. More efficient than uint32 if values are often greater than 2^28.

uint32

int

int

fixed64

Always eight bytes. More efficient than uint64 if values are often greater than 2^56.

uint64

long

int/long

sfixed32

Always four bytes.

int32

int

int

sfixed64

Always eight bytes.

int64

long

int/long

bool

bool

boolean

boolean

string

A string must always contain UTF-8 encoded or 7-bit ASCII text.

string

String

str/unicode

bytes

May contain any arbitrary sequence of bytes.

string

ByteString

str