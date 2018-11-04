## Purpose

Implement CRUD Operation for PhoneBook.

Name of MySql Table is contactDetail and has following columns-

| Field | Type | Description|Constraints|
|-------|------|------------|-----------|
|Id|int|Primary Key|Auto Increment|
|Name|varchar(25)|Nameof person|
|Mobile|varchar(10)|mobile number of person|Unique|
|Email|varchar(30)|email of person|Unique|

## CRUD Apis

### 1. Add Contact Detail

**API** - api/contacts/

**Method** - Get

**Request Description**-
All fields are compulsory and passed as JSON object in body.

| Field | Type | Description|
|-------|------|------------|
|Name|string|name of person|
|Mobile|string|mobile number of person|
|Email|string|email of person|

**Example** - /api/contacts/

In Body - 

{
	"Name" : "fredy",
	"Mobile" : "8874256983",
	"Email" : "fredy@gmail.com"
}

**Response**
1. if error occurs Bad Request with error message.
2. if contact added successfully status code 200 - message "Contact Detail Added Successfully".
3. if contact not added status code 200 - message "Contact Detail cannot be added".

### 2.Delete Contact Detail

**API**- api/contacts/{name}

**Method** - Delete

**Request Description**-
Name of Person whose contact to delete.

**Example** - /api/Contacts/frank

**Response**
1. if contact deleted successfully status code 200 - message "Contact Detail Deleted Successfully".
2. if contact cannot be deleted status code 200 - message "Contact Detail cannot be Deleted".


### 3.Get All Contact Detail

**API**- api/contacts/

**QueryString** - page(optional)
if nothing is passed default value will be 1

**Method** - Get

**Example** - /api/contacts?page=1

**Response**
1. JSON object having following fields.

| Field | Type | Description|
|-------|------|------------|
|Id|int|key of field in Database|
|Name|string|name of person|
|Mobile|string|mobile number of person|
|Email|string|email of person|

2. At a time only 5 responses are return.This value can be changed by changing value of key PageSize in file phoneBook/web.config.

3. If no records are found status code 204 No content


### 4.Update Contact Detail

**API**- api/contacts/

**queryString** - name - name of person whose contact to update

**Method** - Put

**Request Description**-
Updated Details

All fields are compulsory and passed as JSON object in body.

| Field | Type | Description|
|-------|------|------------|
|Name|string|name of person|
|Mobile|string|mobile number of person|
|Email|string|email of person|


**Example** - /api/Contacts?name=fredy

in Body - 

{
	"Name" : "frank",
	"Mobile" : "9999399699",
	"Email" : "xyz@gmail.com"
}

**Response**
1. if error occurs Bad Request with error message.
2. if contact updated successfully status code 200 - message "Contact Detail Updated Successfully".
3. if contact not updated status code 200 - message "Contact Detail cannot be Updated".

### 5.Search Contact Detail

**API**- api/contacts/search/

return all records in which name or email contain passed string.

**queryString** - str- substring of name or email of person whose details to search

page(optional) - Page id of result. if not given default value is 1.

**Method** - Get

**Example** /api/Contacts/search?str=gmail&page=1

**Response**

1. JSON object having following fields.

| Field | Type | Description|
|-------|------|------------|
|Id|int|key of field in Database|
|Name|string|name of person|
|Mobile|string|mobile number of person|
|Email|string|email of person|

2. At a time only 5 responses are return.This value can be changed by changing value of key PageSize in file web.config(phoneBook/web.config).

3. If no records are found status code 200 with message "No Match found".





