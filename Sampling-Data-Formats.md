This page describes the CARP data format for the data being sampled, i.e. the `carp` namespace.

In general, the CARP data format consists of two parts; a `carp_header` and a `carp_body`. For example, a `carp.activity` data object would look like:

````json
{  
  "carp_header":{  
     "study_id":"DF#4dD-2",
     "device_role_name":"unknown",
     "trigger_id":"unknown",
     "user_id":"user@cachet.dk",
     "start_time":"2019-01-21T19:59:40.437443Z",
     "data_format":{  
        "namepace":"carp",
        "name":"activity"
     }
  },
  "carp_body":{  
     "id":"16733360-0b50-11e9-d9ea-3b7d72eb49cf",
     "timestamp":"2019-01-21T19:59:40.437443Z",
     "confidence":100,
     "type":"STILL"
  }
}
````

## CARP Body Formats

### `carp.accelerometer`

### `carp.gyroscope`

### `carp.pedometer`

### `carp.light`

````json
````

### `carp.device`

````json
````

### `carp.battery`

````json
````

### `carp.screen`

````json
````

### `carp.memory`

````json
````

### `carp.location`

````json
````

### `carp.connectivity`

````json
````

### `carp.bluetooth`

````json
"carp_body":{  
   "id":"16984790-0b50-11e9-9b86-27fd69181bda",
   "timestamp":"2019-01-21T19:59:40.680530Z",
   "bluetooth_device_id":"65:F2:23:6C:4E:2A",
   "bluetooth_device_name":"",
   "bluetooth_device_type":"unknown",
   "connectable":true,
   "rssi":-40
}
````


## `carp.apps`

## `carp.app_usage`

## `carp.audio`

## `carp.noise`

## `carp.activity`

## `carp.phone_log`

## `carp.telephony`

## `carp.text_message_log`

## `carp.text_message`


