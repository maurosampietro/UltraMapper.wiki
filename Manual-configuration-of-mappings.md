The `Configuration` class holds all the information needed to perform a mapping.  
The user can override default settings and convention-resolved mappings and can define new mappings.

Tipically, you configure UltraMapper directly while instantiating a mapper like this:

````c#
var mapper = new UltraMapper( cfg =>{...} );
````

Each time you create a new `UltraMapper` instance, a new configuration is created as well.  
If you need to share the same configuration over multiple `UltraMapper` instances, you can create a new `Configuration` instance and then pass it to the mappers. 

````c#
var configuration = new Configuration( cfg =>{...} );

var mapper1 = new UltraMapper( configuration );
var mapper2 = new UltraMapper( configuration );
````


You can configure mappings type-by-type and member-by-member in a strongly type way.  

Suppose no convention is capable of figuring out _SourceType -> TargetType_ mapping.   
We have to instruct UltraMapper like this:

````c#
public class SourceType
{
    public List<int> SourceList{ get; set; }
}

public class TargetType
{
    public List<int> TargetList{ get; set; }
}

var mapper = new UltraMapper( cfg =>
{
    cfg.MapTypes<TestType, TestType>()
       .MapMember( s => s.SourceList, t => TargetList )        
} );
````