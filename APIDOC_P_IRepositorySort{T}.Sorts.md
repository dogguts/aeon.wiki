<!-- APIDOC: IRepositorySort{T}.Sorts -->

# Sorts

Sort specifications

```csharp
IList<(ListSortDirection Direction, Expression<Func<T, object>> KeySelector)> Sorts { get; set; }
```

## Property Value

### IList&lt;(ListSortDirection Direction, Expression&lt;Func&lt;T, object&gt;&gt; KeySelector)&gt;

The sort specification; a List of sort directions with their sort expression


