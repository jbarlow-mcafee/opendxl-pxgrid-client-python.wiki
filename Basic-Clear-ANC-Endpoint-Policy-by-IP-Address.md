This sample clears a Cisco _Adaptive Network Control_ (ANC) policy from an
endpoint via DXL and Cisco pxGrid. The sample identifies the endpoint by its IP
address.

The majority of the sample code is shown below.

### Sample Code

```python
# IP address of the endpoint for which to clear the policy
HOST_IP = "<SPECIFY_IP_ADDRESS>"

# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = CiscoPxGridClient(dxl_client)

    try:
        # Invoke 'clear endpoint policy by IP' method on service
        resp_dict = client.anc.clear_endpoint_policy_by_ip(HOST_IP)

        # Print out the response (convert dictionary to JSON for pretty
        # printing)
        print("Response:\n{0}".format(
            MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
    except Exception as ex:
        # An exception should be raised if a policy has not already been
        # associated with the endpoint.
        print(str(ex))
```

Once a connection is established to the DXL fabric, a `CiscoPxGridClient`
instance is created which will be used to communicate with Cisco pxGrid.

Next, the `clear_endpoint_policy_by_ip()` method is invoked with the IP address
of the endpoint for which to clear the policy.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the attempt to clear the policy from the
endpoint.

### Output

The output should appear similar to the following:

```json
{
    "ancStatus": "success"
}
```

If no policy has already been associated with the endpoint before the example
is run, an `Exception` is raised and output similar to the following should
appear:

> Error: mac address is already associated with this policy error associated
> with ip 192.168.1.1 (0)
