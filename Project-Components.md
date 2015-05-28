## Directory Server
### Database
#### Entity Code Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
entity_code | tinyint(2) | Yes |  | 
description | text | Yes |  | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Document Format Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
format_name | varchar(18) | Yes |  | 
format_description | text | No | Null | 
format_inuse_count | tinyint(2) | Yes | 0 | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Delivery Methods Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
method | varchar(50) | Yes | | 

#### Organizations Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
directory_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
organization_id | varchar(35) | Yes |  | 
organization_id_type | varchar(10) | Yes | | 
organization_name | varchar(60) | Yes | | 
organization_subcode | varchar(50) | No | Null | 
entity_id | int(11) unsigned | Yes | 1 | Foreign Key to Entities Table
organization_ein | varchar(11) | Yes | | 
organization_site_url | varchar(255) | Yes | | 
description | text | No | Null | 
terms_of_use | text | Yes | | 
privacy_policy | text | Yes | | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Contacts Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
contact_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
contact_name | varchar(50) | Yes | | 
contact_title | varchar(50) | Yes | | 
contact_type | varchar(50) | Yes | | 
email | varchar(128) | Yes | | 
phone_1 | varchar(20) | Yes | | 
phone_2 | varchar(20) | No | Null | 
street_address_1 | varchar(100) | Yes | | 
street_address_2 | varchar(100) | Yes | | 
street_address_3 | varchar(100) | No | Null | 
street_address_4 | varchar(100) | No | Null | 
city | varchar(50) | Yes | | 
state | varchar(50) | Yes | | 
zip | carchar(20) | Yes | | 
county | varchar(50) | Yes | | 
directory_id | int(11) unsigned | Yes | | Foreign Key to Organizations table
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Delivery Options Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
member_id | int(11) unsigned | Yes | | Foreign Key to Organizations table 
format_id | int(11) unsigned | Yes | | Foreign Key to Document Formats table 
webservice_url | varchar(256) | No | Null | 
delivery_method_id | int(11) unsigned | Yes | | Foreign Key to Delivery Methods table 
delivery_confirm | bit(1) | No | Null | 
error | bit(1) | No | Null | 
operational_status | enum('INACTIVE','ACTIVE','OUTAGE') | Yes | | 

#### Credentials Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
authentication_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
username | varchar(128) | Yes | | 
password | varchar(128) | Yes | | 
enabled | tinyint(1) | Yes | | 
public_key | varchar(1024) | Yes | | 
digital_signature | varchar(1024) | Yes | | 
authentication_type | varchar(56) | Yes | | 
directory_id | int(11) unsigned | Yes | | Foreign Key to the Organizations table
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 


### Web Services
#### Delivery Options
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/deliveryOptions | GET | | JSON Array
/services/rest/deliveryOptions/search | GET,POST | [see delivery options payload list](#deloptPL) | JSON Array
/services/rest/deliveryOptions/{id} | GET | id (integer) | JSON Object 
/services/rest/deliveryOptions/save | POST | JSON Object | JSON Object
/services/rest/deliveryOptions/remove | POST | JSON Object | JSON Object 
#### <a name="deloptPL"></a>Delivery Options Payload Options
<dl>
<dt>id</dt><dd>Integer</dd>
<dt>memberId</dt><dd>Integer</dd>
<dt>formatId</dt><dd>Integer</dd>
<dt>webserviceUrl</dt><dd>String</dd>
<dt>deliveryMethodId</dt><dd>Integer</dd>
<dt>deliveryConfirm</dt><dd>Boolean</dd>
<dt>error</dt><dd>Boolean</dd>
<dt>operationalStatus</dt><dd>String</dd>
</dl>

#### Organizations
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/organizations | GET | | JSON Array
/services/rest/organizations/search | GET,POST | [see Organizations payload list](#orgPL) | JSON Array
/services/rest/organizations/{id} | GET | id (integer) | JSON Object 
/services/rest/organizations/save | POST | JSON Object | JSON Object
/services/rest/organizations/remove | POST | JSON Object | JSON Object 
#### <a name="orgPL"></a>Organizations Payload Options
<dl>
<dt>directoryId</dt><dd>Integer</dd>
<dt>organizationId</dt><dd>String</dd>
<dt>organizationIdType</dt><dd>String</dd>
<dt>organizationName</dt><dd>String</dd>
<dt>organizationSubcode</dt><dd>String</dd>
<dt>entityId</dt><dd>Integer</dd>
<dt>organizationEin</dt><dd>String</dd>
<dt>createdTime</dt><dd>Long</dd>
<dt>modifiedTime</dt><dd>Long</dd>
</dl>

#### Contacts
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/contacts | GET | | JSON Array
/services/rest/contacts/search | GET,POST | | JSON Array
/services/rest/contacts/{id} | GET | id (integer) | JSON Object 
/services/rest/contacts/save | POST | JSON Object | JSON Object
/services/rest/contacts/remove | POST | JSON Object | JSON Object 

#### Delivery Methods
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/deliveryMethods | GET | | JSON Array
/services/rest/deliveryMethods/search | GET,POST | | JSON Array
/services/rest/deliveryMethods/{id} | GET | id (integer) | JSON Object 
/services/rest/deliveryMethods/save | POST | JSON Object | JSON Object
/services/rest/deliveryMethods/remove | POST | JSON Object | JSON Object 

#### Document Formats
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/documentFormats | GET | | JSON Array
/services/rest/documentFormats/search | GET,POST | | JSON Array
/services/rest/documentFormats/{id} | GET | id (integer) | JSON Object 
/services/rest/documentFormats/save | POST | JSON Object | JSON Object
/services/rest/documentFormats/remove | POST | JSON Object | JSON Object 

#### Entity Codes
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/services/rest/entityCodes | GET | | JSON Array
/services/rest/entityCodes/search | GET,POST | | JSON Array
/services/rest/entityCodes/{id} | GET | id (integer) | JSON Object 
/services/rest/entityCodes/save | POST | JSON Object | JSON Object
/services/rest/entityCodes/remove | POST | JSON Object | JSON Object 
***

## Network Server
### Database
#### Transactions Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) | Yes |  | Primary Key, Auto Increment 
recipientId | int(11) | Yes | | 
networkServerId | int(11) | Yes | | 
senderId | int(11) | No | Null | 
fileFormat | varchar(18) | No | Null | 
fileSize | bigint(20) | Yes | 0 | 
direction | enum('SEND','RECEIVE') | No | Null | 
sent | timestamp | No | Null | 
received | timestamp | No | Null | 
error | text | No | Null | 
status | bit(1) | Yes | 0 | 

### Web Services
#### Transactions
Url | Request Method | Parameters/Payload | Returns 
--- | --- | --- | --- | 
/getTransactions | GET | senderId, status, from, to, fetchSize | JSON Array
/monitor/listFiles | GET |  | JSON Array
/sendFile | POST | recipientId, file, networkServerId, senderId, fileFormat, fileSize | 