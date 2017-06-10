## Description ##

## Properties ##

### info ###
  * type: container
### info:name ###
  * type: container
 
#### info:name:first ####
  * type: string
  * perms: Read, Write, Edit
  * generate: user
  * validate: string (a-z,A-Z), one word, no numbers
  * transform: Uppercase 
  
#### info:name:middle ####
  * type: string
  * perms: Read, Write, Edit
  * generate: user
  * validate: string (a-z,A-Z), one word, no numbers 
  * transform: Uppercase 

#### info:name:last ####
  * type: string
  * perms: Read, Write, Edit
  * generate: user
  * validate: string (a-z,A-Z), one word,  no numbers
  * transform: Uppercase 

#### info:name:full ####
  * type: string
  * perms: Read, Write, Edit
  * generate: compute | user
  * validate: string (a-z,A-Z), no numbers
  * transform: uppercase 
  * trigger: info:name:first (change), info:name:middle (change), info:name:last (change)

#### info:name:suffix ####
#### info:name:salutation ####
#### info:name:nickname ####
  * type: string
  * perms: Read, Write, Edit
  * generate: user
  * validate: string (a-z,A-Z,0-9), one word, no symbols


## JSON ##

      "Person": {
        "relations": ["Employee", "Manager", "Brother", "Mother"],
        "_ID#-Person-0": {
          "info": {
            "name": {
              "full": "Bob Jones",
              "first": "Robert",
              "middle": "S",
              "last": "Jones",
              "suffix": "Jr.",
              "salutation": "Mr.",
              "nickname": "Billy Bob",
            },
            "email": { // This is the Primary email with data from Person/contact/{ID}.type:email
              "address": "billy_bob@limeaid.com", 
              "note": "Only call during the day.",
              "name": "Bob's Private Email",
              "id": "@_ID#-Person-0-contact-1"
            },
            "phone": { // This is the primary phone number with data from Person/contact/{ID}.type:phone
              "number": "4805559999x343", 
              "note": "Only call during the day.",
              "name": "Bob's Office",
              "id": "@_ID#-Person-0-contact-2"
            },
            "address": { // This is the primary address/location number with data from Person/location/{ID}
              "name": "LimeWear Clothing Main Shop",
              "street": "113 W. Hoover Ave",
              "suite": "102",
              "city": "Mesa",
              "state": "Arizona",
              "zip": "85210",
              "country": "United States",
              "lat": "32.2948",
              "long": "102.3848",
              "note": "Located near Golf Land Sun Splash on the 60.",
              "type": "Home", 
              "id": "@_ID#-Person-0-location-0"
            }
          },
          "location": {
            "_ID#-Person-0-location-0": {
              "name": "LimeWear Clothing Main Shop",
              "street": "113 W. Hoover Ave",
              "suite": "102",
              "city": "Mesa",
              "state": "Arizona",
              "zip": "85210",
              "country": "United States",
              "lat": "32.2948",
              "long": "102.3848",
              "note": "Located near Golf Land Sun Splash on the 60.",
              "type": "Home"
            }
          },
          "contact": {
            "_ID#-Person-0-contact-0": {
              "type": "phone", // Options: {?}/contactTypes
              "value": "4805551234", 
              "note": "Only call if needed.",
              "name": "Bob's House",
              "txt": "sms"
            },
            "_ID#-Person-0-contact-1": {
              "type": "email", // Options: {?}/contactTypes
              "value": "billy_bob@limeaid.com", 
              "note": "Do not give out!",
              "name": "Bob's Private Email",
              "txt": "ios"
            },
            "_ID#-Person-0-contact-2": {
              "type": "phone", // Options: {?}/contactTypes
              "value": "4805559999x343", 
              "note": "Only call during the day.",
              "name": "Bob's Office"
            }
          },
          "associates": {
            "@_ID#-Person-0": {
              "relation": "Manager", // Options: Person/relations
              "name": "Bob Jones (Billy Bob)" // Value: Person/info/name/full (nickname)
            },
            "@_ID#-Person-1": {}
          },
          "Organizations": {
            "@_ID#-Organization-0": {},
            "@_ID#-Organization-1": {}
          },
          "Opportunities": {
            "@_ID#-Opportunity-0": {},
            "@_ID#-Opportunity-1": {}
          },
          "Quotes": {
            "@_ID#-Quote-0": {},
            "@_ID#-Quote-1": {}
          },
          "Invoices": {
            "@_ID#-Invoice-0": {},
            "@_ID#-Invoice-1": {}
          },
          "Proofs": {
            "@_ID#-Proof-0": {},
            "@_ID#-Proof-1": {}
          },
          "WorkOrders": {
            "@_ID#-WorkOrder-0": {},
            "@_ID#-WorkOrder-1": {}
          },
          "Artworks": {
            "@_ID#-Artwork-0": {},
            "@_ID#-Artwork-1": {}
          },
          "Communications": {
            "@_ID#-Communication-0": {},
            "@_ID#-Communication-1": {}
          },
          "Notes": {
            "@_ID#-Note-0": {},
            "@_ID#-Note-1": {}
          },
          "Tasks": {
            "@_ID#-Task-0": {},
            "@_ID#-Task-1": {}
          },
          "Shipments": {
            "@_ID#-Shipment-0": {},
            "@_ID#-Shipment-1": {}
          } 
        },
        "_ID#-Person-1": {},
      },