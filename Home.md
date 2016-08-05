# SomeThings Server wiki!
Open source IoT network and framework...


## About ST Server 
The 'ST Server' is the part of the 'ST system' where 'ST Nodes' are connected.

Use 'ST Network' for provide control messages to 'ST Nodes'.

Could be managed by HTTP/REST-JSON service.

> [SomeThings Engines](https://github.com/unlevel-team/ST.Engines) [(wiki)](https://github.com/unlevel-team/ST.Engines/wiki)
> 
> [SomeThings Network](https://github.com/unlevel-team/ST.Network) [(wiki)](https://github.com/unlevel-team/ST.Network/wiki)
>
> [SomeThings Node](https://github.com/unlevel-team/ST.Node) [(wiki)](https://github.com/unlevel-team/ST.Node/wiki)
>
> [SomeThings for Browsers](https://github.com/unlevel-team/st-forbrowser) [(wiki)](https://github.com/unlevel-team/st-forbrowser/wiki)
>
> [SomeThings Console application](https://github.com/unlevel-team/st-console-app) [(wiki)](https://github.com/unlevel-team/st-console-app/wiki)


## How to

1. Install required NodeJS modules 
 `npm install`

 `npm install --production` for production environments... 

2. Only sometimes... update required NodeJS modules 
 `npm update`

 `npm update --production` for production environments... 

3. Update configuration (or not)
at `conf/serverconfig.json`

4. `npm start`
CLI (ctrl+C to exit)

<pre>
program arguments (with --)...

- configfile
  Configuration file for server
  (ex: npm start --configfile conf/serverconfig-2.json)
</pre>

* help: for Help
* nodeslist: for view the list of Nodes
* sensorslist: for view the list of Sensors
* actuatorslist: for view the list of Actuators


### How to dev...

1. `npm run startdev` for run the ES6 code at `/lib`

2. `npm run toES5` for transpile to ES5 at `/lib_es5`

3. `npm run start` for run the ES5 code at `/lib_es5`

4. `npm run jsDocs` for generate code documentation into `/jsdoc_out`



## Documents
* [SomeThings documents (bitbucket.org)](https://bitbucket.org/unlevel/st-documents)

### Logic diagrams

[ST Server components diagram (Layers 1 & 2)](https://drive.google.com/file/d/0B1HZESdjmulKZl9UaTJGN2xhd2c/view?usp=sharing)

[ST Server class diagram](https://drive.google.com/open?id=0B1HZESdjmulKUVFCSTFWRzVueEU)


### COM messages 
Definition of protocol messages.

[Node Control sequence diagram](https://drive.google.com/open?id=0B1HZESdjmulKX3ZfUHo3aUZnenc)

[Sensor Control sequence diagram](https://drive.google.com/open?id=0B1HZESdjmulKWlZKVF8xb21CSms)

[Actuator Control sequence diagram](https://drive.google.com/open?id=0B1HZESdjmulKb2FoZ0lrZ2dzVXM)


### HTTP/REST Service: (JSON Responses)
{serviceSocket = 127.0.0.1:5675}
* GET http://serviceSocket/**Nodes/**
* GET http://serviceSocket/**Nodes/List/**
* GET http://serviceSocket/**Nodes/`{nodeID}`/shutdown**
* GET http://serviceSocket/**ngn/Sensors/**
* GET http://serviceSocket/**ngn/Sensors/List/**
* GET http://serviceSocket/**ngn/Sensors/`{nodeID.sensorID}`/options**
* POST http://serviceSocket/**ngn/Sensors/`{nodeID.sensorID}`/options**
  
 `Content-Type: application/json`

  {
   "options": {
      "loopTime": `{loopTime}`,
      "engineOptions": `{engineOptions}`
    }
  }

* GET http://serviceSocket/**ngn/Sensors/`{nodeID.sensorID}`/start**
* GET http://serviceSocket/**ngn/Sensors/`{nodeID.sensorID}`/stop**
* GET http://serviceSocket/**ngn/Sensors/`{nodeID}`/turnOffSensors**
* GET http://serviceSocket/**ngn/Actuators/**
* GET http://serviceSocket/**ngn/Actuators/List/**
* GET http://serviceSocket/**ngn/Actuators/`{nodeID.actuatorID}`/options**
* POST http://serviceSocket/**ngn/Actuators/`{nodeID.actuatorID}`/options**
  
 `Content-Type: application/json`

  {
   "options": {
      "loopTime": `{loopTime}`,
      "engineOptions": `{engineOptions}`
    }
  }

* GET http://serviceSocket/**ngn/Actuators/`{nodeID.actuatorID}`/start**
* GET http://serviceSocket/**ngn/Actuators/`{nodeID.actuatorID}`/stop**
* GET http://serviceSocket/**ngn/Actuators/`{nodeID}`/turnOffActuators**
* GET http://serviceSocket/**Net/Nodes/list**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/list**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/create/`{channelID}`/`{mode}`**

  GET.params.mode: `'in'`, `'out'` 

* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/delete/`{channelID}`**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/options/`{channelID}`**
* POST http://serviceSocket/**Net/Nodes/`{nodeID}`/options/`{channelID}`**
  
 `Content-Type: application/json`

  {
    "options": {
      "netLocation": "`{netLocation}`",
      "socketPort": `{socketPort}`,
      "loopTime": `{loopTime}`
    }
  }
  
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/control/`{channelID}`/init**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/control/`{channelID}`/close**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/control/`{channelID}`/start**
* GET http://serviceSocket/**Net/Nodes/`{nodeID}`/control/`{channelID}`/stop**


### Examples:

* http://127.0.0.1:5675/ngn/Sensors/list/

* http://127.0.0.1:5675/ngn/Sensors/Node01.dummy01/options/

* POST /ngn/Sensors/Node01.dummy01/options HTTP/1.1
<pre>
  Host: 127.0.0.1:5675

  Content-Type: application/json

  {
    "options": {
      "loopTime": 300,
      "engineOptions": {
        "ticks": 3,
        "showTime": false,
        "showDeltaTime": true
      }
    }
  }
</pre>

* http://127.0.0.1:5675/ngn/Sensors/Node01.dummy01/start/

* http://127.0.0.1:5675/ngn/Sensors/Node01.dummy01/stop/

* http://127.0.0.1:5675/ngn/Sensors/Node01/turnOffSensors

* http://127.0.0.1:5675/ngn/Actuators/list/

* http://127.0.0.1:5675/ngn/Actuators/Node01.dummy01/options/

* POST /ngn/Actuators/Node01.dummy01/options HTTP/1.1
<pre>
  Host: 127.0.0.1:5675

  Content-Type: application/json

  {
    "options": {
      "loopTime": 150,
      "engineOptions": {
        "ticks": 2,
        "showTime": false,
        "showDeltaTime": true
      }
    }
  }
</pre>

* http://127.0.0.1:5675/ngn/Actuators/Node01.dummy01/start/

* http://127.0.0.1:5675/ngn/Actuators/Node01.dummy01/stop/

* http://127.0.0.1:5675/ngn/Actuators/Node01/turnOffActuators

* http://127.0.0.1:5675/Nodes/Node01/shutdown

* http://127.0.0.1:5675/Net/Nodes/

* http://127.0.0.1:5675/Net/Nodes/list

* http://127.0.0.1:5675/Net/Nodes/Node01/create/dummy01/in

* http://127.0.0.1:5675/Net/Nodes/Node01/create/dummy02/out

* http://127.0.0.1:5675/Net/Nodes/Node01/list

* http://127.0.0.1:5675/Net/Nodes/Node01/options/dummy01

* POST /Net/Nodes/Node01/options/dummy01 HTTP/1.1
<pre>
  Host: 127.0.0.1:5675

  Content-Type: application/json

  {
    "options": {
      "netLocation": "127.0.0.1",
      "socketPort": 5679,
      "loopTime": 123
    }
  }
</pre>

* http://127.0.0.1:5675/Net/Nodes/Node01/options/dummy02

* http://127.0.0.1:5675/Net/Nodes/Node01/control/dummy01/init

* http://127.0.0.1:5675/Net/Nodes/Node01/control/dummy01/start

* http://127.0.0.1:5675/Net/Nodes/Node01/control/dummy01/stop

* http://127.0.0.1:5675/Net/Nodes/Node01/control/dummy01/close

* http://127.0.0.1:5675/Net/Nodes/Node01/delete/dummy01

* http://127.0.0.1:5675/Net/Nodes/Node01/delete/dummy02



## References

* [On Using JSON-LD to Create Evolvable RESTful Services (www.markus-lanthaler.com)](http://www.markus-lanthaler.com/research/on-using-json-ld-to-create-evolvable-restful-services.pdf)

* [Semantic Web (wikipedia)](https://en.wikipedia.org/wiki/Semantic_Web)

* [Semantic Sensor Web (wikipedia)](https://en.wikipedia.org/wiki/Semantic_Sensor_Web)

* [Open connectivity group (openconnectivity.org)](http://openconnectivity.org/)

* [IoTivity is an open source software framework to address the emerging needs of the Internet of Things. (iotivity.org)](https://www.iotivity.org/)


## Related projects

* [Web of Things Framework for NodeJS (github.com)](https://github.com/w3c/web-of-things-framework)

* [Framework for building smart home solutions (www.eclipse.org)](https://www.eclipse.org/smarthome/)

* [Framework for IoT gateways (www.eclipse.org)](https://www.eclipse.org/kura/)

* [IoT Eclipse.org - Open Source for IoT (iot.eclipse.org)](http://iot.eclipse.org/)

* [macchina.io is a toolkit for building IoT applications in JavaScript and C++ (github.com)](https://github.com/macchina-io/macchina.io)

* [Kaa open-source middleware platform for building, managing, and integrating connected products with the Internet of Everything. (github.com)](https://github.com/kaaproject/kaa)

* [Netbeast is an open source platform that allows to connect IoT devices regardless of anything. (github.com)](https://github.com/netbeast)