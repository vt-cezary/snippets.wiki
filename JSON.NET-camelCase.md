    var jsonSettings = new JsonSerializerSettings 
    { 
        ContractResolver = new CamelCasePropertyNamesContractResolver() 
    };

    var json = JsonConvert.SerializeObject(obj, jsonSettings);


Serialization in Web API (in Startup.cs):

    config.Formatters.JsonFormatter.SerializerSettings.ContractResolver 
        = new CamelCasePropertyNamesContractResolver();