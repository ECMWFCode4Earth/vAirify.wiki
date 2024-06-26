This page details the architecture of the system and gives an overview of how the various parts of the solution fits together

```mermaid
C4Context
      title vAirify Context Diagram

      Person(User, "vAirify user")
      
      System(vAirify, "vAirify System", "Allows users to compare air pollutant forecasts against in-situ data")

      Boundary(b1, "External API's") {
        System_Ext(OpenAQ, "Open AQ API", "Provides feed of in-situ pollutant data from measurement stations")
        System_Ext(CAMs, "CAMs API", "Provides feed of pollutant forecasts")
      }

      Rel(User, vAirify, "Uses")
      Rel(vAirify, OpenAQ, "Retrieves data")
      Rel(vAirify, CAMs, "Retrieves data")
```