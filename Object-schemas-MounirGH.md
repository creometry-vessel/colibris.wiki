```
components:
  schemas:
    user:
      type: object
      properties:
        id:
          type: string
          format: uuid
        username:
          type: string
        name:
          type: string
        email:
          type: string
          format: email
        phone1:
          type: string
        phone2:
          type: string
          nullable: true
        role:
          type: string
          enum: [customer,collector,admin]
        avatar:
          type: string
          nullable: true
      required:
        - id
        - phone
        - name
    address:
      type: object
      properties:
        addressType:
          type: string
          nullable: true
          enum: [Appartment/Floor, compound/building, House]
        LocationType:
          type: string
          nullable: true
          enum: [professional, residential]
        streetNumber:
          type: number
          format: int16
          nullable: true
        streetName:
          type: string
          nullable: true
        state:
          type: string
          enum: [states]
        city: 
          type: string
          enum: [cities]
        zipCode:
          type: number
          format: int16     
    location:
      allOf:
        - $ref: '#/components/schemas/address'
        - type: object
          properties:
            id: 
              type: string
              format: uuid
            name:
              type: string
            managers:
              type: array
              minItems: 1
              maxItems: 2
              items: 
                $ref: '#/components/schemas/user'
            longLat: 
              type: array
              items:
                type: number
                format: float64       
    pick-up-request:
      type: object
      properties:
        id:
          type: string
          format: uuid
        creationTS:
          type: string
          format: date-time
        shift:
          type: string
          enum: [morning, afternoon]
        dueDate:
          type: string
          format: date
        location:
          type: object
          items:
            $ref: '#/components/schemas/location'
        contact:
          type: object
          nullable: true
          items:
            $ref: '#/components/schemas/user'
          
        rank:
          nullable: true
          type: number
          format: int8
          minimum: 1
          maximum: 20 # threshold variable
        status:
          type: string
          enum: [pending, attempted, completed, canceled] 
        count:
          type: number
          format: int8
          nullable: true
        reason:
          type: string
          enum: [unavailable, address not found, more] 
          nullable: true
```