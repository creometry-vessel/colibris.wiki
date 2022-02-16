
There will be 4 APIs with multiple paths (TBD):
`/user` manages users and address resources
`/schedule` manages pick-up request (a.k.a. appointment) resources
`/zone' access to Colibris' _zoning_ and _week schedule_
'/rating' create and list ratings _byUserId_ or _pick-up-request-Id_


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
          nullable: true
        name:
          type: string
        email:
          type: string
          format: email
          nullable: true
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
        address:
          type: object
          properties:
            longLat: 
              type: array
              items:
                type: number
                format: float64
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
            
    pick-up-request:
      type: object
      properties:
        id:
          type: string
          format: uuid
        creationTS:
          type: string
          format: date-time
        createdBy:
          type: string
          format: username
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
        waypointRank:
          nullable: true
          type: number
          format: int8
          minimum: 1
          maximum: 20 # threshold variable
        status:
          type: string
          enum: [pending, attempted, completed, canceled] 
        attempts:
          type: number
          format: int8
          nullable: true
        reason:
          type: string
          enum: [unavailable, address not found, more] 
          nullable: true

    rating:
      type: object
      properties:
        pick-up-requestId:
          type: string
          format: uuid
        userId:
          type: string
          format: uuid
          nullable: true
        quality:
          type: number
          format: int8
          minimum: 1
          maximum: 5
        quantity:
          type: number
          format: int8
          minimum: 1
          maximum: 5
        treatment:
          type: number
          format: int8
          minimum: 1
          maximum: 5


    zone:
      type: object
      properties:
        day:
          type: int8
          minimum: 0
          maximum: 6
        coverage:
          type: array
          items:
            type: string
```