This [[datasource|datasource]] is special, unlike the [[CSV-file|csv]] and [[MySQL database|mysql]] this datasource is not a pull service but a push service.

This means that your remote application needs to push the new data into the Webservice.

The webservice is based on Elgg's [REST API](http://learn.elgg.org/en/latest/guides/web-services.html)

**NOTE:** currently this feature is only supported in the Elgg 1.8 version of Profile Sync

## How to create a new datasource
In the admin section go to Administer -> Utilities -> Profile Sync. Under the datasources click the 'Add' button and select the 'REST / API' type.

### Required fields
**Title:**  
The datasource needs to have a name so you can easily manage multiple datasources

**List of available fields:**  
Here you need to enter the list of names your application is going to push to the service. This is needed for when you wish to create a [[sync configuration|sync config]].

## How to push data to the webservice
Please read the Elgg documentation on how to use the [REST API](http://learn.elgg.org/en/latest/guides/web-services.html).

### Basic information
- Path: /services/api/rest/[response format](https://github.com/ColdTrick/ws_pack/wiki/Response)/?method=profile_sync.sync_data
- Method: POST
- Requires API authentication: Yes
- Requires user authentication: No

In order to get an API token you can have a look at the [ws_pack](https://github.com/ColdTrick/ws_pack) plugin and specifically the [get_api_keys](https://github.com/ColdTrick/ws_pack/wiki/Get-api-keys) call.

### Parameters
#### sync_config_id
- Type: `int`
- Required: Yes

This is the GUID of the [[sync configuration|sync config]].

#### sync_secret
- Type: `string`
- Required: Yes

This secret hash prevents unauthorized users for abusing your configuration. The value for this can be found in the [[sync configuration|sync config]].

#### profile_data
- Type: `array`
- Required: Yes

This is an array of key => values which hold the information to synchronize. You can add more fields to this array than are being used in the [[sync configuration|sync config]], in that case the extra fields will simply be ignored.

## [Response codes](https://github.com/ColdTrick/ws_pack/wiki/Response-codes)

### Success result

```xml
<?xml version='1.0' encoding='UTF-8'?>
<elgg>
	<status type="integer">0</status>
	<result type="string">Profile sync completed</result>
</elgg>
```

### Error codes

Currently only the [default error codes](https://github.com/ColdTrick/ws_pack/wiki/Response-codes#default-error-codes) will be returned.
