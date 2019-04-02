<table>
 <tbody>
  <tr>
   <td valign="top">

[GetWithFilter(IRepositoryFilter&lt;TEntity&gt;, IRepositorySort&lt;TEntity&gt;, (int Page, int PageSize)?)](&num;getwithfilterirepositoryfiltertentity-irepositorysorttentity-int-page-int-pagesize)
   

   </td>
   <td valign="top">Get Entities by filter</td>
  </tr>
  <tr>
   <td valign="top">

[GetWithFilter((IRepositoryFilter&lt;TEntity&gt; filter, IRepositorySort&lt;TEntity&gt; sorts), (int Page, int PageSize)?)](&num;getwithfilterirepositoryfiltertentity-filter-irepositorysorttentity-sorts-int-page-int-pagesize)
   

   </td>
   <td valign="top">Obsolete! Get Entities by filter</td>
  </tr>
 </tbody>
</table>

# GetWithFilter(IRepositoryFilter&lt;TEntity&gt;, IRepositorySort&lt;TEntity&gt;, (int Page, int PageSize)?)

Get Entities by filter

```csharp
(IEnumerable<TEntity> Data, int Total) GetWithFilter(IRepositoryFilter<TEntity> filter, IRepositorySort<TEntity> sorts = null, (int Page, int PageSize)? paging = null)
```

## Parameters
### filter IRepositoryFilter&lt;TEntity&gt;

Filter specification

### sorts IRepositorySort&lt;TEntity&gt;

Optional sort specification

### paging (int Page, int PageSize)?

Optional The current Page and pageSize for paging

## Returns

### (IEnumerable&lt;TEntity&gt; Data, int Total)

Data: results matching the filter and sorted by sorts, paged by paging.<br/> Total: total matches the filter produced (regardless of paging)

# GetWithFilter((IRepositoryFilter&lt;TEntity&gt; filter, IRepositorySort&lt;TEntity&gt; sorts), (int Page, int PageSize)?)

Obsolete! Get Entities by filter

```csharp
(IEnumerable<TEntity> Data, int Total) GetWithFilter((IRepositoryFilter<TEntity> filter, IRepositorySort<TEntity> sorts) specification, (int Page, int PageSize)? paging = null)
```

## Parameters
### specification (IRepositoryFilter&lt;TEntity&gt; filter, IRepositorySort&lt;TEntity&gt; sorts)

Filter and Sort specification

### paging (int Page, int PageSize)?

Optional The current Page and pageSize for paging

## Returns

### (IEnumerable&lt;TEntity&gt; Data, int Total)

Data: results matching the filter and sorted by sorts, paged by paging.<br/> Total: total matches the filter produced (regardless of paging)



