Gets an entity with the given primary key value(s). 
```csharp
T Get(params object[] keyValues);
```
```csharp
Task<T> GetAsync(params object[] keyValues);
```
**Parameters**
```csharp
params object[] keyValues
```
The values of the primary key for the entity to get.

**Returns**

The entity found, or null.

**Example**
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

