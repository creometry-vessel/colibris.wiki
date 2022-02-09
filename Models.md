# this page is for defining DB models used for Colibris project

* customer 
   * id : String
   * providerID : String
   * name: String
   * email: String
   * locations: array of Address


* address:
   * phone1: String
   * phone2: String
   * city: String
   * street: String
   * governorate: String
   * zipCode: Number
   * lat: Number
   * lng: Number


* appointment:
   * id: String
   * userId: String
   * shift: String  // enum [morning, evening]
   * status: String // enum [pending, success, error]
   * address: Address
   * timestamp: Date

