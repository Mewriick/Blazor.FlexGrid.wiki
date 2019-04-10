# Filtering

To the server side are sended **FilterDefinitions**. For proper receiving **FilterDefinitions** you have to create enum which use **Blazor.FlexGrid**.

```
[Flags]
public enum FilterOperation
{
	None = 0,
	Equal = 1,
	LessThan = 2,
	LessThanOrEqual = 4,
	GreaterThan = 8,
	GreaterThanOrEqual = 16,
	NotEqual = 32,
	Contains = 64,
	StartsWith = 128,
	EndsWith = 256
}
```

Next you need create **FilterDefinition** object

```
public class FilterDefinition
{
  public string ColumnName { get; set; }
  public object Value { get; set; }
  public FilterOperation FilterOperation { get; set; }
}
```
And last thing you must create proper action methond in controller in server. Because **LazyTableDataSet** use for paging and sorting params GET method, you must use POST method for paging and sorting params with **FilterDefinitions** param
```
[HttpPost("[action]")]
public IActionResult WeatherForecasts(
	[FromQuery] int pageNumber,
	[FromQuery] int pageSize,
	[FromQuery] SortingParams sortingParams,
	[FromBody] IEnumerable<FilterDefinition> filters)
{
}
```

Both methods must have same name.