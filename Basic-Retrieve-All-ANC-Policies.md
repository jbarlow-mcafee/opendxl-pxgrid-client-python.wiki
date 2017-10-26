This sample retrieves information for all Cisco _Adaptive Network Control_
(ANC) policies via DXL and Cisco pxGrid.

The majority of the sample code is shown below.

### Sample Code

```python
# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = CiscoPxGridClient(dxl_client)

    # Invoke 'retrieve all policies' method on service
    resp_dict = client.anc.retrieve_all_policies()

    # Print out the response (convert dictionary to JSON for pretty
    # printing)
    print("Response:\n{0}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `CiscoPxGridClient`
instance is created which will be used to communicate with Cisco pxGrid.

Next, the `retrieve_all_policies()` method is invoked.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the attempt to retrieve policy information.

### Output

The output should appear similar to the following:

```json
{
    "ancStatus": "success",
    "ancpolicy": [
        {
            "action": [
                "ShutDown"
            ],
            "name": "shutdown_policy"
        },
        {
            "action": [
                "Quarantine"
            ],
            "name": "quarantine_policy"
        }
    ]
}
```
