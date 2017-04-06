The `Configuration` class holds all the information needed to generate mapping expressions and perform a mapping.  
The user can override default settings and convention-resolved mappings and can define new mappings.

Tipically, you configure UltraMapper directly while instantiating a mapper like this:

````c#
var mapper = new UltraMapper( cfg =>{...} );
````

### Configuration overriding mechanism

UltraMapper provides 3 layers of configuration:

* Global configuration
* Type configuration
* Member configuration

**Member-mapping** specific options have priority **over type-mapping** specific options, that in turn, have priority **over global options**.

### Sharing the same configuration
Each time you create a new `UltraMapper` instance, a new configuration is created as well.  

If you need to share the same configuration over multiple `UltraMapper` instances,  
create a new `Configuration` instance and then pass it to the mappers.

````c#
var configuration = new Configuration( cfg =>{...} );

var mapper1 = new UltraMapper( configuration );
var mapper2 = new UltraMapper( configuration );
````

### Globally ignoring conventions

Through the Configuration class you can turn on and off the convention resolvers globally.  
If set to `true` only **explicitly user-defined member-mapping**s are taken into account in the mapping process and **members-mappings resolved by convention are ignored**.

````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.IgnoreMemberMappingResolvedByConvention = true;
} );
````

### Ignoring conventions on a specific type-mapping

Through the Configuration class you can turn on and off the convention resolvers for a specific type-mapping.  
If set to `true` only **explicitly user-defined member-mapping**s are taken into account in the mapping process and **members-mappings resolved by convention are ignored**.  

````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.MapTypse<SourceType,TargetType>( typeMappingConfig =>
    {
       typeConfig.IgnoreMemberMappingResolvedByConvention = true;
    } );
} );
````

### Custom converters

If UltraMapper can't map between two types or if you want to provide a custom way to map between two types,
you can define a new converter.

For example mapping from `bool` to `string` will yield 'True' or 'False', by default;  
you can override this behavior to yield, for example, '1' or '0' by providing a custom converter like this:

````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.MapTypes<bool, string>( b => b ? "1" : "0" );       
} );
````



### Setting up a mapping manually

If no convention can figure out the relation between to members, you can instruct UltraMapper about an unconventional mapping like this:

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

### Ignoring members

