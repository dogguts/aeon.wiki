<table>
 <tbody>
  <tr>
   <td valign="top">

[Get(object[])](&num;getobject)
   

   </td>
   <td valign="top">Gets an entity with the given primary key values.</td>
  </tr>
  <tr>
   <td valign="top">

[Get(IRepositoryInclude&lt;TEntity&gt;, object[])](&num;getirepositoryincludetentity-object)
   

   </td>
   <td valign="top">Gets an entity with the given primary key values.  Also loads entity or entities referenced by navigation properties as defined in includes.</td>
  </tr>
 </tbody>
</table>

# Get(object[])

Gets an entity with the given primary key values.

```csharp
TEntity Get(params object[] keyValues)
```

## Parameters
### keyValues object[]

The values of the primary key for the entity to get.

## Returns

### TEntity

The entity found, or null.

# Get(IRepositoryInclude&lt;TEntity&gt;, object[])

Gets an entity with the given primary key values.  Also loads entity or entities referenced by navigation properties as defined in includes.

```csharp
TEntity Get(IRepositoryInclude<TEntity> includes, params object[] keyValues)
```

## Parameters
### includes IRepositoryInclude&lt;TEntity&gt;

Navigation properties to load

### keyValues object[]

The values of the primary key for the entity to get.

## Returns

### TEntity

The entity found, or null.





# Example
```csharp
public class BlogController : Controller {
    private readonly IRepository<Blog> _blogRepository;

    public BlogController(IRepository<Blog> blogRepository) {
        _blogRepository = blogRepository;
    }

    public async Task<IActionResult> Details(int? id) {
        if (id == null) {
            return NotFound();
        }
        var blog = await _blogRepository.GetAsync(id);

        if (blog == null) {
            return NotFound();
        }
        return View(blog);
    }
}
```

