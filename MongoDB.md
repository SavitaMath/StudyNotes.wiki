1. No Schema : no tables,rows,columns, no relations between tables
2. Single document write scope: lives in collection but updating one at a time. any locking will be simpler, will not extend to collections and there are no relationships to extend. locking will be much faster.
3. Eventually consistency
4. Capped Collection: have fixed size. automatically overrieds if full as it is fixed size, so does not have overhead of allocating spaces.
5. Fast

<b>Installation And StartUp</b>
Its an open source, written in c++, download from mongodb.org
>mongod --dbpath d:\data

It uses BSON similar to json to store documents.

### MongoDB with MVC:

**MongoClient :**
properties:settings (max no of connections,timeup,ssl)
methods:GetServer and have 3 overload methods.
connectionstring : mongodb://localhost;

**MongServer:** will be deprecated in future.
mongoserver settings are inherited from settings from mongoclient.
properties:settings
methods:DatabaseExists, DropDatabase, GetAllSErvers,GetDatabase(3 overaloads), GetDatabaseNames

**MongoDatabase:**
CollectionExists, CreateCollection, Drop,DropCollection,GetCollection<TDefaultDocument>, GetCollectionNames,GetGridFS,RenameCollection

BsonDocument is derived from BSON libarary which has BsonDocument having Bson data types.

<b>Exploring the Driver Connection Abstractions</b>
Let's look at the driver abstractions for connecting the Mongo servers. There are three primary levels of organization in Mongo. First, documents are stored in collections. The driver provides a MongoCollection type to interact with collections. Second, collections are grouped into a database. The driver provides a MongoDatabase type to interact with databases. And third, a server hosts a set of databases. Interacting with a server happens through two types at this point, MongoClient and MongoServer. 
MongoCollection returns either TdefaultDocument or BsonDocument

<b>WriteConcern</b>
inherited from MongoClient
Acknowledge write :for any modifications,wait for driver to acknowedge that operation is succeed.
Acknowledge journal commit. (Introduces further durability)

MongoClient was introduced to default the WriteConcern to acknowledged. This means, when we execute a modification operation, including insert, remove, save, and update, the driver will wait for an acknowledgement that the operation succeeded. Since Mongo uses memory mapped IO, there's still a chance that what was written to memory can be lost as the memory is only flushed to disk about once a minute. If you're using journaling server-side, the risk window drops to about 100 milliseconds or less as the journal is much more frequently flushed to disk. If you want to enhance the durability even further, you can tell the driver to wait for acknowledgement of not only the write, but a journal commit, which is triggered when the journal is flushed to disk.

new MongoClient("mongo://localhost/?journal=true")
var settings=MongoClientSettings.FromUrl(new MongoUrl(connectionString));
settings.WriteConcern.Journal(settings);

**Insert:** : returns WriteConcernResult or WriteConcertError. if writeconcern is not eanbled it will return null.

**Insert &_id :** id is required for insertion.
if not specified will generated _id generated.
if specified then it should be unique other wise it will throw exception.

**Updates can be done either by:**
1. Replace : Create whole new object. have more overhead operations compare individual modification/update
   The workflow for replacement typically involves loading a document, modifying it, and then saving it. During this time, 
   concurrency comes into play.
2. update : modify one or more fields of the object, good performance compare to replace,atomic updates 
         , schema migrations

context.Leaves.Save(Leave); save or inserts the document. returns WriteConcernResult
save method uses mongo update.
example: Leaves.Update(Query.EQ("_id",ObjectId.Parse(Leave.Id)),Update.Replace(Leave),UpdateFlags.Upsert); (UpdateFlags.Upsert : will and insert if object id is not present);

var update=Update.Set("Age",54);
var update=new UpdateBuilder().Set("age",56);

var update=Update<Person>.Set(p=>p.Age,54); //update uses builder behind the screens...shortcut to update.
var update=UpdateBuilder<Person>().Set(p=>p.Age,45);

var update=new UpdateDocument{
{ "$set",new BsonDocument{{"Age",54}}}
};

var udpate=new BsonDocument{
{ { "$set",new BsonDocument{{"Age",54}}}
}
var update=UpdateWrapper.Create(document);

Modification/update documents contain $ symbols
var modificationUpdate=Update<Rental>.Push(r=>r.Adjustments,adjustment).Set(r=>r.Price,adjustPrice.NewPrice);

generated code:
{
  "$push":{
     "Adjustments":{
         "OldPrice":"100",
          "NewPrice":"200",
           "Reason":"Chargem more !!!!"
        }
     },
   "$set":{ "Price":200.0}
}

Modify multiple documents:
documents.Insert(new BsonDocument{{"name","bob"}});
documents.Insert(new BsonDocument{{"name","jane"}});
documents.Insert(new BsonDocument{{"name","anne"}});
var query=Query.NE("name","anne");
var update=Update.Set("age",54);
documents.Update(query,update,UpdateFlags.Multi);

**Update Considerations**
1. documents are limited to 16 MB limit. try to liit
2. Avoid unbounded arrays.














