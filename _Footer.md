dev_appserver.py
https://github.com/GoogleCloudPlatform/appengine-guestbook-python
<script src="https://apis.google.com/js/api.js"></script>
<script>
  /**
   * Sample JavaScript code for discovery.apis.list
   * See instructions for running APIs Explorer code samples locally:
   * https://developers.google.com/explorer-help/code-samples#javascript
   */

  function loadClient() {
    gapi.client.setApiKey("YOUR_API_KEY");
    return gapi.client.load("https://content.googleapis.com/discovery/v1/apis/discovery/v1/rest")
        .then(function() { console.log("GAPI client loaded for API"); },
              function(err) { console.error("Error loading GAPI client for API", err); });
  }
  // Make sure the client is loaded before calling this method.
  function execute() {
    return gapi.client.discovery.apis.list({
      "name": "Dia!@.",
      "preferred": false
    })
        .then(function(response) {
                // Handle the results here (response.result has the parsed body).
                console.log("Response", response);
              },
              function(err) { console.error("Execute error", err); });
  }
  gapi.load("client");
</script>
<button onclick="loadClient()">load</button>
<button onclick="execute()">execute</button>

https://content.googleapis.com/discovery/v1/apis/discovery/v1/rest
https://developers.google.com/explorer-help/code-samples#javascript
discovery.apis.list
https://apis.google.com/js/api.js
*
