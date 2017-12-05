Table: Telescope Data
* telescope id
* telescope name
* other info (json format)

Table Acquisition Id
* acquisition id  

Table: Image Data
* image id
* telescope id
* acquisition id
* sky location
* image information (json format: rgb/gray scale etc)
* stored location (e.g., s3, filesystem etc)

Table: Fingerprint Type
* fingerprint type id
* type of finger print
* fingerprint type description

Table: Fingerprints
* fingerprint id
* image data id
* sub-region (json format)
* fingerprint type id
* fingerprint
