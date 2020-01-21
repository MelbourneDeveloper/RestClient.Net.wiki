Clients achieve serialization and deserialization with implementations of [ISerializationAdapter](https://github.com/MelbourneDeveloper/RestClient.Net/blob/master/RestClient.Net.Abstractions/ISerializationAdapter.cs). It means that RestClient.Net does not depend on any external serialization libraries. RestClient.Net can use any serialization. The aim is to follow the dependency injection pattern and not force developers to download libraries that they don't need.

## JSON Serialization
It does not come with the most popular JSON library Newtonsoft.Json by default. Developers can add JSON support with Newtsonsoft by adding the Newtsonsoft NuGet package and copying the code for the adapter into the project.  

```cs
public class NewtonsoftSerializationAdapter : ISerializationAdapter
{
    #region Implementation
    public TResponseBody Deserialize<TResponseBody>(byte[] data, IHeadersCollection responseHeaders)
    {
        var markup = Encoding.UTF8.GetString(data);
        object markupAsObject = markup;

        if (typeof(TResponseBody) == typeof(string))
        {
            return (TResponseBody)markupAsObject;
        }

        return JsonConvert.DeserializeObject<TResponseBody>(markup);
    }

    public byte[] Serialize<TRequestBody>(TRequestBody value, IHeadersCollection requestHeaders)
    {
        var json = JsonConvert.SerializeObject(value);
        var binary = Encoding.UTF8.GetBytes(json);
        return binary;
    }
    #endregion
}
```