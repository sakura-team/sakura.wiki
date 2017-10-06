
This API allows the GUI to communicate with the back-end (hub and daemons).

This API is defined as the set of python methods in file [sakura/hub/web/api.py](../../blob/master/sakura/hub/web/api.py).

In order to perform API calls, on GUI side, one has to use `sakura.common.ws_request(...)` to perform the call:

```
sakura.common.ws_request(
    <method_name>,
    [<method_param>, ...],
    {<method_named_param> = <value>, ...},
    <callback_function>
);
```
The `<callback_function>` is called when the hub has completed the request and the result is returned. Therefore, it must have the following form:
```
function (result) {
   <process the result>
}
```
An example of such a call is [here](https://github.com/sakura-team/sakura/blob/2ffff1b5b030d1ccc085ac6a5f9c2a58d47bd4be/web_interface/js/datasets.js#L7).
