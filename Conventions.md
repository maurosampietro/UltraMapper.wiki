Conventions:

In order to automatically associate properties between the source and the target object, UltraMapper relies on conventions.
A convention is essentially composed of a set of rules that are evaluated in order to find out if two properties should be considered a mapping.

The example above works by the means of the built-in default convention which defines a matching rule that automatically associates properties having the same name. By default ExactNameMatching is not case-sensitive but you can turn case sensitivity on like this:

````c#
var config = new Configuration( cfg =>
{
    cfg.Conventions.GetOrAdd<DefaultConvention>( conventionConfig =>
    {
        conventionConfig.MatchingRules.GetOrAdd<ExactNameMatching>( ruleConfig =>
        {
            ruleConfig.IgnoreCase = false;
        } );
    } );
} );

var mapper = new Mapper( config );
mapper.Map( source, target );

````

You can extend this convention by adding other matching rules or built your own convention from the ground up.

UltraMapper provides the following built-in matching rules: ExactNameMatching, PrefixMatching, SuffixMatching, TypeMatching, MethodMatching. Of course, you can define your own matching rules.

Suppose you have the following to objects and you wanted to resolve mappings having specific prefixes or suffixes like 'DTO' you can do the following:

````c#
public class Person
{
    public DateTime Birthday { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string EmailAddress { get; set; }
}

````c#
public class PersonDto
{
    public DateTime birthday { get; set; }
    public string FirstNameDTO { get; set; }
    public string DTOLastName { get; set; }
    public string EmailAddress { get; set; }
}

````c#
var config = new Configuration( cfg =>
{
    cfg.Conventions.GetOrAdd<DefaultConvention>( conventionConfig =>
    {
        conventionConfig.MatchingRules
            .GetOrAdd<PrefixMatching>( ruleConfig => ruleConfig.IgnoreCase = true );
            .GetOrAdd<SuffixMatching>( ruleConfig => ruleConfig.IgnoreCase = true );
    } );
} );

var mapper = new Mapper( config );
mapper.Map( source, target );

````

To be considered a match, at least one rule must match.