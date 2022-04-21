Code in GitHub here:  

The repo contains the following directories which must be built in the given order:

  1. inxpress-shipment-data
  2. inxpress-shipment-dao
  3. inxpress-shipment-integrations-accufrate
  4. inxpress-shipment-services
  5. inxpress-shipment-rest

Go into each directory and run the command mvn clean package (you will need both Java 18 and Maven 3 installed).

Once all are built and your current working directory is inxpress-shipment-rest, you can run the code by issuing the command java -jar target/rest-0.0.1-SNAPSHOT.jar. This will start an embedded Tomcat Web server with the code deployed into it.

The app is then available on localhost:8080 with the Get Quote endpoint on http://localhost:8080/api/v1/quote

You can send any request at the moment as there is no real AccufRATE behind it right now as we can’t get access to a working endpoint with them. But the following is a good example:

{
  "quoteType": "LTL",
  "originCity": "Mountain View",
  "originState": "CA",
  "originAddressCode": "91043",
  "destinationCity": "New York",
  "destinationState": "NY",
  "destinationAddressCode": "10036",
  "numberOfPallets": 1,
  "stackType": "SINGLE",
  "freightItems": [
    {
      "weight": 15.4,
      "measurementType": "IMPERIAL",
      "classCode": "NMFC_70"
    }
  ],
  "accessorials": ["CRITICAL_OR_APPOINTMENT"],
  "packageDimensions": [
    {
      "pieces": 10,
      "length": 5,
      "width": 5,
      "height": 2,
      "measurementType": "IMPERIAL"
    }
  ]
}

Send this with a Content-Type header application/json and you’ll get back a JSON response.

