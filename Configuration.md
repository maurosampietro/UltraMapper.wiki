The `Configuration` class holds information about convention resolved mapping, user-defined mappings and options.   
Tipically, you configure UltraMapper directly while instantiating a mapper like this:

````c#
var mapper = new UltraMapper( cfg =>{...} );
````

### Sharing the same configuration
If you need to share the same configuration over multiple `UltraMapper` instances,  
create a new `Configuration` instance and then pass it to the mappers.

This way you will avoid the need to process, build and compile each mapping multiple times.

````c#
var configuration = new Configuration( cfg =>{...} );

var mapper1 = new UltraMapper( configuration );
var mapper2 = new UltraMapper( configuration );
````


### Configuration override mechanism

UltraMapper provides 3 layers of configuration:

* Global configuration
* Type-mapping level configuration
* Member-mapping level configuration

**Member-mapping** specific options have priority **over type-mapping** specific options, that in turn, have priority **over global options**.

Example - override an option:

````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.Option1 = true;

    cfg.MapType<SourceType,TargetType>( typeMappingConfig => typeConfig.Option1 = false )
       .MapMember( s => s.SourceMember, t => t.TargetMember, memberMappingConfig => memberMappingConfig.Option1 = true );
} );
````

In the above example an hypothetical `Option1` is enabled globally. This **affects any type-mapping and member-mapping**. 
 
`SourceType -> TargetType` type-mapping **overrides the global behavior** for all its members by setting `Option1` to `false`.   

`SourceMember -> TargetMember` member-mapping, **overrides its declaring type-mapping behavior** by setting `Option1` back to `true`.

## Options

`UltraMapper` provides just a few options:

### IgnoreMemberMappingResolvedByConvention:   

 This options is available globally and at type-mapping level.

* If set to `true` only **explicitly user-defined member-mapping**s are taken into account in the mapping process and **members-mappings resolved by convention are ignored**. (Convention are disabled)   

* if set to False, user-defined and convention resolved mappings are taken into account. (Convention are enabled)   

Example - globally ignore conventions:
````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.IgnoreMemberMappingResolvedByConvention = true;
} );
````

Example - ignore conventions on a specific type-mapping:
````c#
var mapper = new UltraMapper( cfg =>
{
    cfg.MapTypse<SourceType,TargetType>( typeMappingConfig =>
    {
       typeConfig.IgnoreMemberMappingResolvedByConvention = true;
    } );
} );
````

* **ReferenceMappingStrategy** (Available globally, type-mapping and member-mapping level):    

    - if set to `CREATE_NEW_INSTANCE`, each time a reference type is encountered, a new instance of that type 
      is created and mapped, even if the target instance is not null.     

    - If set to `USE_TARGET_INSTANCE_IF_NOT_NULL` a new instance of the type is created only if the reference is `NULL`.  

* **CollectionMappingStrategies** (Available globally, type-mapping and member-mapping level):    

    CollectionMappingStrategies are taken into account if `ReferenceMappingStrategy` is set to `USE_TARGET_INSTANCE_IF_NOT_NULL`.   
    In all the cases, we keep using the exactly the reference available on the target. 

    - if set to `MERGE`, each item of the source collection will be added to the target collection.

    - If set to `RESET`, the target collection is cleared before adding items.    

    - If set to `UPDATE`:    

        - each source item matching a target item is updated    

        - each source item non existing in the target collection is added   

        - each target item non existing in the source collection is removed.

* **Ignore** (Available at member-mapping level):    

    - If set to 'True' the mapping is not taken into account
    - If set to 'False' the mapping is taken into account

### Ignoring conventions on a specific type-mapping

Through the Configuration class you can turn on and off the convention resolvers for a specific type-mapping.  
If set to `true` only **explicitly user-defined member-mapping**s are taken into account in the mapping process and **members-mappings resolved by convention are ignored**.  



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

