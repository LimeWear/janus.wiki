## Description ##

## Properties ##

## JSON ##

      "Opportunity": {        
        "_#ID-Opportunity-0": {
          "info": {
            "name": "Summer T-shirts",
          },
          "data": {
            "numberOf": {
              "people": 2, // Math: Count()
              "quotes": 2, // Math: Count()
              "tasks": 2, // Math: Count()
              "invoices": 2, // Math: Count()
              "communications": 2, // Math: Count()
              "notes": 2, // Math: Count()
              "items": 32, // Math: Count()
            },
            "total": {
              "payments": 389282, // $3892.82 - Math: Sum(Organization/Invoices/payment) 
              "outstanding": 12000, // $120.00 - Math: Sum(Organization/Invoices/due)
              "net": 123223, // Math: 
              "gross": 123223, // Math: 
              "cost": 123223 // Math: 
            }
          },
          "customers": {},
          "organizations": {},
          "quotes": {},
          "proofs": {},
          "invoices": {},
          "workOrders": {},
          "artworks": {},
          "communications": {},
          "notes": {},
          "shipments": {},
          "tasks": {}
        },
        "_#ID-Opportunity-1": {},
      },