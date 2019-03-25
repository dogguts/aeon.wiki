# Home 
Welcome to the Aeon wiki!
Aeon is a generic repository pattern implementation for Entity Framework Core specifically designed to be used with dependency injection.


## Getting started
Admittedly the use of the repository pattern in the following example is definitely overkill, but it serves only as a getting-started-tutorial.
### .NET Core CLI with SQLite
This example is based on [Getting Started with EF Core on ASP.NET Core with a New database](https://docs.microsoft.com/en-us/ef/core/get-started/aspnetcore/new-db?tabs=netcore-cli)
#### Prerequisites
install [.NET Core 2.1 SDK](https://www.microsoft.com/net/download/core)

#### Create a new <span>ASP</span>.NET Core project
	dotnet new mvc -o Example
	cd Example
#### Install Entity Framework Core
This example uses SQLite because it runs on all platforms that .NET Core supports.

	dotnet add package Microsoft.EntityFrameworkCore.Sqlite
#### Install Aeon Repository
	dotnet add package Aeon.Core.Repository
#### Create the model
Define a context class and entity classes that make up the model.
In the **Models** folder create **Model.cs** with the following code:
```csharp
using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;

namespace Example.Models {
    public class BloggingContext : DbContext {
        public BloggingContext(DbContextOptions<BloggingContext> options)
            : base(options) { }

        public DbSet<Blog> Blogs { get; set; }
        public DbSet<Post> Posts { get; set; }
    }

    public class Blog {
        public int BlogId { get; set; }
        public string Url { get; set; }

        public List<Post> Posts { get; set; }
    }

    public class Post {
        public int PostId { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }

        public int BlogId { get; set; }
        public Blog Blog { get; set; }
    }
}
```
#### Create a Unit Of Work Class
In the project folder, create the **Repository** folder
In this folder create **BloggingDbUnitOfWork.cs** with the following code:
```csharp
using Aeon.Core.Repository.Infrastructure;
using Example.Models;

namespace Example.Repository {
    public interface IBloggingDbUnitOfWork : IUnitOfWork {
    }
    public class BloggingDbUnitOfWork : IBloggingDbUnitOfWork {
        private BloggingContext _context;

        public BloggingDbUnitOfWork(BloggingContext context) {
            _context = context;
        }

        public void Commit() {
            _context.SaveChanges();
        }
    }
}
```
#### Register the context with dependency injection
* In **Startup.cs** add the following `using` statements:
	```csharp
	using Microsoft.EntityFrameworkCore;
	using Aeon.Core.Repository;
	using Aeon.Core.Repository.Infrastructure;
	using Example.Models;
	using Example.Repository;
	```

* Add the context, UnitOfWork and repositories to the `ConfigureServices` method:
	```csharp
	public void ConfigureServices(IServiceCollection services) {
		services.Configure<CookiePolicyOptions>(options => {
			 // This lambda determines whether user consent for non-essential cookies is needed for a given request.
			 options.CheckConsentNeeded = context => true;
			 options.MinimumSameSitePolicy = SameSiteMode.None;
		});
		
		services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
		
		// Register the context with dependency injection
		services.AddDbContext<BloggingContext>(options => options.UseSqlite("Data Source=blogging.db"));
		
		// Register BloggingDbUnitOfWork with dependency injection 
		services.AddScoped<IBloggingDbUnitOfWork, BloggingDbUnitOfWork>();
		
		// Register repositories
		services.AddScoped<IRepository<Blog>, Repository<Blog, BloggingContext>>();
		services.AddScoped<IRepository<Post>, Repository<Post, BloggingContext>>();
	}
	```
#### Create the database
The following steps use [migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/index) to create a database.
```
dotnet ef migrations add InitialCreate 
dotnet ef database update
```
#### Create a controller
Install the tooling that can scaffold controllers and views
```
dotnet tool install -g dotnet-aspnet-codegenerator
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet restore
```
<mark>TODO: Note on weird behavior on linux with aspnet-codegenerator & still(?) requiring DotNetCliToolReference to Microsoft.VisualStudio.Web.CodeGeneration.Tools
https://github.com/aspnet/Docs/issues/11666#issuecomment-476001255
</mark>
Scaffold:
``` 
dotnet aspnet-codegenerator controller -name BlogsController -m Blog -dc BloggingContext --relativeFolderPath Controllers --useDefaultLayout --referenceScriptLibraries
```
The scaffolding engine creates the following files:
-   A controller (_Controllers/BlogsController.cs_)
-   Razor views for Create, Delete, Details, Edit, and Index pages (_Views/Blogs/*.cshtml_)

#### Modify the controller to use our Repository and UnitOfWork
```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Example.Models;
using Example.Repository;
using Aeon.Core.Repository.Infrastructure;

namespace Example.Controllers {
    public class BlogsController : Controller {
        private readonly IBloggingDbUnitOfWork _unitOfWork;
        private readonly IRepository<Blog> _blogRepository;

        public BlogsController(IBloggingDbUnitOfWork unitOfWork, IRepository<Blog> blogRepository) {
            _unitOfWork = unitOfWork;
            _blogRepository = blogRepository;
        }

        // GET: Blogs
        public async Task<IActionResult> Index() {
            return View(await _blogRepository.AllAsync());
        }

        // GET: Blogs/Details/5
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

        // GET: Blogs/Create
        public IActionResult Create() {
            return View();
        }

        // POST: Blogs/Create
        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Create([Bind("BlogId,Url")] Blog blog) {
            if (ModelState.IsValid) {
                _blogRepository.Add(blog);
                _unitOfWork.Commit();
                return RedirectToAction(nameof(Index));
            }
            return View(blog);
        }

        // GET: Blogs/Edit/5
        public async Task<IActionResult> Edit(int? id) {
            if (id == null) {
                return NotFound();
            }

            var blog = await _blogRepository.GetAsync(id);
            if (blog == null) {
                return NotFound();
            }
            return View(blog);
        }

        // POST: Blogs/Edit/5
        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Edit(int id, [Bind("BlogId,Url")] Blog blog) {
            if (id != blog.BlogId) {
                return NotFound();
            }

            if (ModelState.IsValid) {
                try {
                    _blogRepository.Update(blog);
                    _unitOfWork.Commit();
                } catch (DbUpdateConcurrencyException) {
                    if (!BlogExists(blog.BlogId)) {
                        return NotFound();
                    } else {
                        throw;
                    }
                }
                return RedirectToAction(nameof(Index));
            }
            return View(blog);
        }

        // GET: Blogs/Delete/5
        public async Task<IActionResult> Delete(int? id) {
            if (id == null) {
                return NotFound();
            }

            var blog = await _blogRepository.GetAsync(id);

            if (blog == null) {
                return NotFound();
            }

            return View(blog);
        }

        // POST: Blogs/Delete/5
        [HttpPost, ActionName("Delete")]
        [ValidateAntiForgeryToken]
        public async Task<IActionResult> DeleteConfirmed(int id) {
            var blog = await _blogRepository.GetAsync(id);
            _blogRepository.Delete(blog);
            _unitOfWork.Commit();
            return RedirectToAction(nameof(Index));
        }

        private bool BlogExists(int id) {
            return _blogRepository.Get(id) != null;
        }
    }
}
```
#### Run the application
	dotnet run
-   Navigate to  `/Blogs`
    
-   Use the  **Create New**  link to create some blog entries.    
Test the **Details**, **Edit**, and **Delete** links.

---
---
---
<mark>TODO: introductions, beside the above example</mark>
Some characteristics of this implementation:
* DI !
* no save on repository: unit of work pattern instead (facilitates transactions over multiple repositories)
* does not expose iqueryable: specification pattern (https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)



https://deviq.com/repository-pattern/
https://programmingwithmosh.com/net/common-mistakes-with-the-repository-pattern/