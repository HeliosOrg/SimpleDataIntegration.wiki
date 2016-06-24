## Using Simple Data Integration nodes in your UE4 project
Sending and retrieving data to and from an external server that you control is as easy as dragging out the appropriate getter or setter node into Blueprints.

Right-click within a Blueprints Event Graph and type in the name of whatever variable you wish to GET or SET. For example, if you had `DecalColor` as one of the variables in your `input.json` file, there are two types of nodes, `Get DecalColor` and `Set DecalColor`. Select the appropriate Blueprint nodes and use them to GET and SET your variables!
![nodes_right_click](http://i.imgur.com/yzeKPwr.png)

## An example of pulling from the server
Use `Event Tick` and `Delay` to poll for data changes from other Internet-connected devices.
![get_decal](http://i.imgur.com/oWyfee6.png)

## An example of posting to the server
Use keyboard events to set variables in the cloud that will persist between games!
![set_decal](http://i.imgur.com/k8AJAwc.png)