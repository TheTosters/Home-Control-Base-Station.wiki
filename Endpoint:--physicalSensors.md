# Endpoint for Physical Sensor management.

Main purpose of this endpoint is to scan, add and configure physical sensors. This endpoint accepts several commands (through "cmd" argument in http call). 

## Get sensors currently used by logic engine.

To obtain all configured physical sensors which are used by logic engine call endpoint without any cmd. As a result JSON array of Physical Sensors will be returned.

call[GET]: http://server/physicalSensors

Response in json:

    [
        {
            "address": "5C:F8:21:F9:80:BD",
            "fetchDelay": 0,
            "id": 20000,
            "meta": {
                "nodeSystemTime": 19984,
                "powerActivity": 1,
                "powerMode": 1,
                "powerPeroid": 0,
                "swVersion": " 0.6.6",
                "temperaturePeriod": 30,
                "temperatureResolution": 12
            },
            "name": "HCNode",
            "type": [
                1
            ]
        }
    ]

## Scan for sensors.

This command can be used to scan near area for compatible sensors. This process is async and can take a longer time. To check if scan is completed use this same endpoint with cmd=lastScan.

call[GET]: http://server/physicalSensors?cmd=scan

Response in json:

    {"status":"<value>"}

where value can be one of:
 * started - scan was executed with success, to check state of scan process use cmd=lastScan
 * inProgress - scan is in progress, request is ignored.
 * failed - for some reason scan procedure can't be performed.

## Get last scan status.

This command can be used to obtain list of found sensors or to check if scan is finished. If any sensors are found it can be seen in response. None of returned sensors are visible to logic engine, to change this situation please use cmd=addScanned.


call[GET]: http://server/physicalSensors?cmd=lastScan

Response in json:

    {"status":"<value>", sensors:[<list of Physical sensors>]}

where value can be one of:
 * done - scan has been finished, some sensors was found and are listed.
 * inProgress - scan is still ongoing, wait some time and check again.
 * empty - scan has been finished, but no sensors are found.

## Add physical sensor to logic engine.

If a set of sensors need to be add to engine without scan call to endpoint without cmd but with method POST can be done. Body of request must be a JSON with one Physical Sensor structure (refer to other commands to see structure). This data will be passed to logic engine. 

call[POST]: http://server/physicalSensors

Response has no content, following http codes can be returned:
 * 200 OK - action finished with success.
 * 409 CONFLICT - id given in post data is invalid, sensor with this id is already present in logic.

## Add scanned physical sensor to logic engine.

If new sensor is found through scan, it can be later added to logic engine. To do so command **addScanned** with two arguments should be executed. 

call[GET]: http://server/physicalSensors?cmd=addScanned&scanId=xxx&newId=yyy

arguments:
 * scanId - id of sensor visible in cmd=lastScan, this is temporary id for scanned sensors.
 * newId - id which should be assigned to sensor while adding to logic, this id will be persistent and must be unique in logic engine.

Response has no content, following http codes can be returned:
 * 200 OK - action finished with success.
 * 409 CONFLICT - id given by newId is invalid, sensor with this id is already present in logic.
 * 404 NOT FOUND - id given by scanId is invalid, sensor with this id is not present in last scan results.

## Remove sensor from logic engine.

To remove any sensor from logic engine call endpoint without any cmd but with method DELETE. Only one argument to this action is sensorId.

call[DELETE]: http://server/physicalSensors?sensorId=xxx

Response has no content, following http codes can be returned:
 * 200 OK - action finished with success.
 * 404 NOT FOUND - id given by sensorId is invalid, sensor with this id is not known.

Arguments:
 * sensorId - id of sensor to remove.


## Check latest measurement fetched from sensors.

To obtain latests measurements which was fetched from physical sensors cmd=measurements can be used. To perform more advanced query refer to endpoint /measurements.

call[GET]: http://server/physicalSensors?cmd=measurements&sensorId=xxx

Arguments:
 * sensorId - optional id of sensor to narrow response, if omitted all sensors values will be returned

response in JSON:

    [{"id":20000,"timestamp":1492587713,"type":1,"value":25.31}]

