This sample retrieves information for a named Cisco _Adaptive Network Control_
(ANC) policy via DXL and Cisco pxGrid.

The majority of the sample code is shown below.

### Prerequisites

* The Python client has been authorized to perform `DXL Cisco pxGrid Queries`.
  * [https://opendxl.github.io/opendxl-pxgrid-python-client/pydoc/pxgridauth.html](https://opendxl.github.io/opendxl-pxgrid-python-client/pydoc/pxgridauth.html)
* An ANC policy named `quarantine_policy` has been configured. The policy
  could be created by logging into the Cisco _Identity Services Engine_ (ISE)
  web interface and performing the following steps:

    * Navigate to **Operations** &rarr; **Adaptive Network Control** &rarr;
      **Policy List**.
    * On the **List** screen, click on the **Add** button.
    * On the **List** &rarr; **New** screen, enter `quarantine_policy` in the
      **name** field, select `QUARANTINE` in the **Action** field, and press
      the **Submit** button.

### Sample Code

```python
# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = CiscoPxGridClient(dxl_client)

    try:
        # Invoke 'retrieve policy by name' method on service
        resp_dict = client.anc.retrieve_policy_by_name("quarantine_policy")

        # Print out the response (convert dictionary to JSON for pretty
        # printing)
        print("Response:\n{0}".format(
            MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
    except Exception as ex:
        # An exception should be raised if the 'quarantine_policy' has not
        # already been created.
        print(str(ex))
```

Once a connection is established to the DXL fabric, a `CiscoPxGridClient`
instance is created which will be used to invoke remote commands via Cisco
pxGrid.

Next, the `retrieve_policy_by_name()` method is invoked with the name of the
policy for which to retrieve information, `quarantine_policy`.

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
                "Quarantine"
            ],
            "name": "quarantine_policy"
        }
    ]
}
```

The received results are displayed.

If the `quarantine_policy` has not been defined before the example is run, an
`Exception` should be raised and output similar to the following should appear:

> Error: Policy not configured (0)
