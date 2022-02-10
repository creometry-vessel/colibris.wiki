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
    location:
      type: object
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
          maximum: 20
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