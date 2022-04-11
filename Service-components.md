The application backend is composed of the following APIs:

* `/user` manages users and addresses 
* `/schedule` manages pick-up requests (a.k.a. appointment) and sorts them by **editing the waypoint rank**
* `/eligibility' access to Colibris' zoning and week schedule
* '/rating' create and list ratings **per user** and **per pick-up request**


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


    Coverage:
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