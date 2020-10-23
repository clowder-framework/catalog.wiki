# Register Transformation

POST to the /transformations endpoint with form data. You must be logged in unless anonymous submission is allowed.

The following fields need to be provided:
* radioOption - Expects "extractor" for Clowder, though "converter" is another appropriate option used by BrownDog to convert from one file type to another
* create - "json" tells the endpoint that you are sending the extractor_info.json, and it will parse the rest from that
* info_json - This is the field holding the extractor_info.json. This can be as a single line without spacing, or a pretty printed version of the extractor_info

Following a successful registration the endpoint returns the details of the extractor.
