BloodLineJS draws family trees based on json objects. It requires the following object structure. 

<
    {
        "ID": "String",
        "FullName": "String",
        "FirstName": "String",
        "LastName": "String",
        "BirthDate": "String",
        "Gender": "["M" | "F"]",
        "Relatives": [
      {
          "Type": "["CHILD" | "WIFE" | "HUSB"]",
          "ID": "String"
      }]
    }
>