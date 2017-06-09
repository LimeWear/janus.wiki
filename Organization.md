## Description ##

## Properties ##

## JSON ##

      "Organization": {
        "relations": ["Employee", "Manager", "Member"],
        "_ID#-Organization-0": {
          "info": {
            "name": "BlueTree",
            "email": { // This is the Primary email with data from Person/contact/{ID}.type:email
              "address": "contact@bluetree.com", 
              "note": "May need to call after sending email",
              "name": "BlueTree Main Email",
              "id": "@_ID#-Organization-0-contact-1"
            },
            "phone": { // This is the primary phone number with data from Organization/contact/{ID}.type:phone
              "number": "8885559999", 
              "note": "Only call during the day.",
              "name": "BlueTree Main Phone",
              "id": "@_ID#-Organization-0-contact-2"
            },
            "address": { // This is the primary address/location number with data from Organization/location/{ID}
              "name": "BlueTree Offices",
              "street": "113 W. Hoover Ave",
              "suite": "101",
              "city": "Mesa",
              "state": "Arizona",
              "zip": "85210",
              "country": "United States",
              "lat": "32.2948",
              "long": "102.3848",
              "note": "Located near Golf Land Sun Splash on the 60.",
              "type": "Business", 
              "id": "@_ID#-Organization-0-location-0"
            }
          },
          "data": {
            "numberOf": {
              "deals": 2, // Math: Count(Organization/Opportunities)
              "people": 2, // Math: Count(Organization/People)
              "notes": 2, // Math: Count(Organization/Notes)
              "artworks": 2 // Math: Count(Organization/Artworks)
            },
            "total": {
              "payments": 389282, // $3892.82 - Math: Sum(Organization/Invoices/payment) 
              "outstanding": 12000, // $120.00 - Math: Sum(Organization/Invoices/due) 
            }
          },
          "associates": {
            "@_ID#-Person-0": {
              "relation": "Manager", // Options: Organization/relations
              "name": "Bob Jones (Billy Bob)" // Value: Person/info/name/full (nickname)
            },
            "@_ID#-Person-1": {}
          },
          "location": {
            "_ID#-Organization-0-location-0": {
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
            "_ID#-Organization-0-contact-0": {
              "type": "email", // Options: {?}/contactTypes
              "value": "contact@bluetree.com", 
              "note": "May need to call after sending email",
              "name": "BlueTree Main Email"
            },
            "_ID#-Organization-0-contact-1": {
              "type": "phone", // Options: {?}/contactTypes
              "value": "8885559999", 
              "note": "Only call during the day.",
              "name": "BlueTree Main Phone"
            }
          },
          "Opportunities": {
            "@_ID#-Opportunity-0": {},
            "@_ID#-Opportunity-1": {}
          },
          "Invoices": {
            "@_ID#-Invoice-0": {},
            "@_ID#-Invoice-1": {}
          },
          "Notes": {
            "@_ID#-Note-0": {},
            "@_ID#-Note-1": {}
          },
          "Artworks": {
            "@_ID#-Artwork-0": {},
            "@_ID#-Artwork-1": {}
          }
        },
        "_ID#-Organization-1": {}
      },