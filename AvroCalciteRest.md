# Apache Avro + Apache Calcite + JAX-RS a method for using SQL as a query language for your REST API

When developing data services (rest, etc) often you feel like you start implementing a SQL engine. (once you need decent filtering, projections, joins...) When you reach that point it is probably the time you start using one.

[In data processing it seems, all roads eventually lead back to SQL](https://blog.acolyer.org/2019/07/03/one-sql-to-rule-them-all/)

Let's start with an [example](https://github.com/zolyfarkas/jaxrs-spf4j-demo-schema/blob/master/src/main/avro/aql.avdl) model:

```avdl

    record Character {
      string characterId;
      string name = "";
      string homeWorldPlanet;
      string speciesName;
    }

    record Friendship {
      string characterId1;
      string characterId2;
    }

    record Planet {
      string name;
      string planetClass;
      long age;
      /** deprecated field example */
      string @deprecated("use something else instead") description;
    }

    record Species {
      string name;
      double averageLifeSpanYears;
      string originPlanet;
    }

```

 And implement REST endpoints for them ([characters](https://demo.spf4j.org/avql/characters), [friendships](https://demo.spf4j.org/avql/friendships), [planets](https://demo.spf4j.org/avql/planets), [species](https://demo.spf4j.org/avql/species)).

To maker anything like the above queryable all we need to do is add the [query resource](https://github.com/zolyfarkas/spf4j-jaxrs/tree/master/spf4j-jaxrs-avro-sql/src/main/java/org/spf4j/jaxrs/aql) and integrate anything you want to query by implementing the [AvroDataSetContract](https://github.com/zolyfarkas/spf4j-jaxrs/blob/master/spf4j-jaxrs-avro-sql/src/main/java/org/spf4j/aql/AvroDataSetContract.java).

You will be able to query all [available schemas](https://demo.spf4j.org/avql/query/schemas)([characters](https://demo.spf4j.org/avql/query/schemas/characters),[friendships](https://demo.spf4j.org/avql/query/schemas/friendships)...) like:

* Entire resource: [select * from characters](https://demo.spf4j.org/avql/query?query=select%20*%20from%20characters)
* Projection: [select name from characters](https://demo.spf4j.org/avql/query?query=select%20name%20from%20characters)
* Pagination (limit, offset) [select * from characters order by name,characterId limit 2 offset 2](https://demo.spf4j.org/avql/query?query=select%20*%20from%20characters%20order%20by%20name,characterId%20limit%202%20offset%202)
* Filtering: [select name from characters where speciesName='vulcan'](https://demo.spf4j.org/avql/query?query=select%20name%20from%20characters%20where%20speciesName=%27vulcan%27)
* Aggregations: [select originPlanet, count(\*) as nrSpecies, sum(averageLifeSpanYears)/count(\*) as avgLifeSpanYears from species group by originPlanet](https://demo.spf4j.org/avql/query?query=select%20originPlanet,count(*)%20as%20nrSpecies,sum(averageLifeSpanYears)/count(*)%20as%20avgLifeSpanYears%20from%20species%20group%20by%20originPlanet)
* Join: [select c.name  from characters c, species s where c.speciesName = s.name and s.originPlanet = 'earth'](https://demo.spf4j.org/avql/query?query=select%20c.name%20%20from%20characters%20c,%20species%20s%20where%20c.speciesName%20=%20s.name%20and%20s.originPlanet%20=%20%27earth%27)
* More Join: [select name, ARRAY(select c2.name from friendships f, characters c2 where f.characterId1 = c.characterId and f.characterId2 = c2.characterId) as friends from characters c](https://demo.spf4j.org/avql/query?query=select%20name,%20ARRAY(select%20c2.name%20from%20friendships%20f,%20characters%20c2%20where%20f.characterId1%20=%20c.characterId%20and%20f.characterId2%20=%20c2.characterId)%20as%20friends%20from%20characters%20c)

 as you can see with "More Join" example as on now (nov 9 2019) we are hitting [CALCITE-3488](https://issues.apache.org/jira/browse/CALCITE-3488)

 And since we are using a query engine you can take a look at the [execution plan](https://demo.spf4j.org/avql/query/plan?query=select%20name,%20ARRAY(select%20c2.name%20from%20friendships%20f,%20characters%20c2%20where%20f.characterId1%20=%20c.characterId%20and%20f.characterId2%20=%20c2.characterId)%20as%20friends%20from%20characters%20c) of a query. If this is not enough you can also check out the profiling information as described [at](https://github.com/zolyfarkas/jaxrs-spf4j-demo/wiki/ContinuousProfiling)

 You can also find out the [schema of the result-set](https://demo.spf4j.org/avql/query/schema?query=select%20name,%20ARRAY(select%20c2.name%20from%20friendships%20f,%20characters%20c2%20where%20f.characterId1%20=%20c.characterId%20and%20f.characterId2%20=%20c2.characterId)%20as%20friends%20from%20characters%20c).

The source code for this example is [at](https://github.com/zolyfarkas/jaxrs-spf4j-demo) and hosted on GKE.

Some observations:

* Apache calcite adds 5 Mb to your app. Not too bad for a decent query engine.
* SQL gives you the power to get exactly the data you need in one request, similar to Facebook's Graph QL. As such it might help in higher latency use cases.
* With Avro you have the option of [binary encoding](https://demo.spf4j.org/avql/query?query=select%20originPlanet,count(*)%20as%20nrSpecies,sum(averageLifeSpanYears)/count(*)%20as%20avgLifeSpanYears%20from%20species%20group%20by%20originPlanet&_Accept=application/avro) you can get superior wire efficiency compared json based solutions.
* Predicate and projection pushdown is supported and can improve your wire efficiency and performance.
* Compatible schema evolution is something you can enforce at compile time with [spf4j maven avro schema plugin](http://www.spf4j.org/spf4j-avro-components/maven-avro-schema-plugin/index.html) and bulding and publishing as demostrated [here](https://github.com/zolyfarkas/jaxrs-spf4j-demo-schema). Deprecations are comunicated to the client via HTTP Warning headers. ([see](https://demo.spf4j.org/avql/query?query=select%20name,description%20from%20planets%20c) response headers)
* The calcite plan interpreter has some gaps still, and the gaps are not trivial, so expect to encounter issues. ([see](https://issues.apache.org/jira/browse/CALCITE-3494), LAG, LEAD not supported yet). On the positive side, the apache calcite community seems to be responsive which is always a good sign, and you can fix whatever you need to for use case. Also there might out there plan interpreters that are more complete...

Things to further explore:

* mutations: insert, update, delete, merge.
* more statistics, optimizations as things get more complex.
* keys, referential integrity.

Any comments are welcome on: [![Gitter chat](https://badges.gitter.im/zolyfarkas/spf4j.png)](https://gitter.im/spf4j-avro/Lobby)
