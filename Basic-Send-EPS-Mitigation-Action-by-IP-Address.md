This sample sends a Cisco _Endpoint Protection Service_ (EPS) mitigation action
for an endpoint via DXL and Cisco pxGrid. The sample identifies the endpoint by
its IP address.

The majority of the sample code is shown below.

### Prerequisites

* The Python client has been authorized to perform `DXL Cisco pxGrid Queries`.
  * [https://opendxl.github.io/opendxl-pxgrid-python-client/pydoc/pxgridauth.html](https://opendxl.github.io/opendxl-pxgrid-python-client/pydoc/pxgridauth.html)
* A session has been established with the Cisco _Identity Services Engine_ (ISE)
  server for an endpoint. The endpoint's IP address will be used when running
  this example. For an example on creating a simulated session for testing, see
  the Cisco _RADIUS Simulator_ command examples in the
  [Session Notification](Basic-Identity-Session-Notification) example.

### Configuration

Update the following line in the sample:

```python
HOST_IP = "<SPECIFY_IP_ADDRESS>"
```
    
To specify the IP address of an endpoint for which to send the mitigation
action. For example:

```python
HOST_IP = "192.168.1.1"
```

### Sample Code

```python
# IP address of the endpoint for which to send the mitigation action
HOST_IP = "<SPECIFY_IP_ADDRESS>"

# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = CiscoPxGridClient(dxl_client)

    try:
        # Invoke 'send mitigation action by IP' method on service
        resp_dict = client.eps.send_mitigation_action_by_ip(
            HOST_IP,
            EpsAction.QUARANTINE)

        # Print out the response (convert dictionary to JSON for pretty
        # printing)
        print("Response:\n{0}".format(
            MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
    except Exception as ex:
        # An exception should be raised if no session exists for the endpoint.
        print(str(ex))
```

Once a connection is established to the DXL fabric, a `CiscoPxGridClient`
instance is created which will be used to invoke remote commands via Cisco
pxGrid.

Next, the `send_mitigation_action_by_ip()` method is invoked with the IP
address of the endpoint and a mitigation action, `EpsAction.QUARANTINE`.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the attempt to send the mitigation action.

### Output

The output should appear similar to the following:

```json
{
    "gid": "150",
    "macInterface": "00:11:22:33:44:55",
    "mitigationStatus": "complete"
}
```

The received results are displayed.

If no session has been established for an endpoint which corresponds to the IP
address, an `Exception` should be raised and output similar to the following
should appear:

> Error: Session lookup failure (0)
