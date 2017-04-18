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


