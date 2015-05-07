# DiMe server API

All API calls are HTTP GET or POST requests to a given DiMe server endpoint:

    http://<SERVER_HOST>/api/<ENDPOINT_HERE>

Where `<SERVER_HOST>` is replaced with the hostname and port number where the DiMe server is running, typically `localhost:8080` when developing in your local machine.

The payload (if any) is always a JSON formatted object.

## Authentication

At the moment we use simple HTTP username and password. In the future we will likely use OAuth 2.0. Some general API calls may not need authentication. Any calls accessing or uploading data for a given person need authentication.

## Ping

A way to "ping" the dime-server to see if it's running, and there is network access.

**Endpoint:** `/ping`

**Method:** GET or POST

**Authentication:** not needed

**Returns:** A dummy JSON object: `{"message":"pong"}`

Python example (using the [requests library](http://docs.python-requests.org/en/latest/)):

    r = requests.post(server_url + '/ping',
                      timeout=10)         # e.g. in case of network problems
    ok = r.status_code == requests.codes.ok

## Upload data item

To upload a data item from a logger to be stored in the DiMe server for the authenticated user.

**Endpoint:** `/data/<DATA_TYPE>`

**Method:** POST

**Authentication:** required

**Returns:** the uploaded JSON object as it was inserted (possibly some fields may be modified or added in the server)

The `<DATA_TYPE>` in the endpoint gives the data type of the JSON object being uploaded.

Python example:

    payload = {
        # specify payload here as Python dictionary
    }
    requests.post(server_url + '/data/desktopevent',
                             data=json.dumps(payload),
                             headers={'content-type': 'application/json'},
                             auth=(username, password),
                             timeout=10)
